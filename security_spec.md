# Security Specification — Lost & Found Management (`/lostItems/{itemId}`)

## 1. Data Invariants
1. Every `LostItem` document belongs to a verified authenticated user (`ownerId == request.auth.uid` and `request.auth.token.email_verified == true`).
2. Newly created items must start in `status == '보관중'` and carry server timestamps (`createdAt == request.time`, `updatedAt == request.time`).
3. Only `'보관중'` items may transition to `'반환완료'` (terminal state lock), modifying only `['status', 'updatedAt']`.
4. `ownerId` and `createdAt` are immutable after creation.
5. All string fields enforce explicit minimum and maximum lengths; document IDs match `^[a-zA-Z0-9_\-]+$` up to 128 chars.

## 2. Adversarial "Dirty Dozen" Payloads (Expected: PERMISSION_DENIED)
1. **Unauthenticated Create**: Create `/lostItems/item1` with `request.auth == null`.
2. **Unverified Email Create**: Create `/lostItems/item1` with `email_verified: false`.
3. **Identity Spoofing**: Create `/lostItems/item1` with `ownerId: "other-user-uid"`.
4. **Status Shortcutting on Create**: Create `/lostItems/item1` with `status: "반환완료"` directly.
5. **Shadow Field Injection on Create**: Create `/lostItems/item1` with extra field `isAdmin: true`.
6. **Client Timestamp Forgery**: Create `/lostItems/item1` with a custom past/future `createdAt` instead of `request.time`.
7. **Oversized String Poisoning**: Create `/lostItems/item1` with `itemName` > 100 chars or `foundLocation` > 120 chars.
8. **Invalid Document ID Poisoning**: Create `/lostItems/bad$id` or > 128 chars.
9. **Cross-User Read / List Scraping**: List `/lostItems` without `where('ownerId', '==', uid)` or `get` another user's `/lostItems/{itemId}`.
10. **Shadow Field Update**: Update `status: '반환완료'` along with `itemName: 'hacked'` or `extra: 1`.
11. **Terminal State Reversal**: Update an already `'반환완료'` item back to `'보관중'`.
12. **Immortal Field Mutation**: Update `ownerId` or `createdAt` on an existing document.
