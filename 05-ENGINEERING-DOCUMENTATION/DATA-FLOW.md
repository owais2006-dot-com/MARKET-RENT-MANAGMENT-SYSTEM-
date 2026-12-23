# Data Flow

1. Browser sends authenticated JSON request with `x-requested-with: mrms`.
2. Express validates JWT, owner permission, and Zod payload.
3. Service executes transactional MySQL query using `BigInt` paisa math.
4. Audit service appends SHA-256 hash-chained log entry.
