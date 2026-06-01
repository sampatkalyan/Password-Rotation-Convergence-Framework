# State Store Providers

## Current Status

| Provider | Status | Locking | Notes |
|---|---|---|---|
| `mock` | ✅ Ready | None — single job only | Use for development and testing |
| `ss_current/field` | ✅ Implemented | TODO: SS checkout/checkin | Switch to this for production |
| `ss_current/history` | 🔲 Stub | SS checkout/checkin | Implement when history API confirmed |
| `ss_secondary/secret` | 🔲 Stub | SS checkout/checkin on staging secret | Implement for two-secrets approach |
| `vault/kv` | 🔲 Stub | Vault CAS (check-and-set) | Implement when Vault available |
| `redis/kv` | 🔲 Stub | Redis SETNX | Implement when Redis available |
| `gpg_file/kv` | 🔲 Stub | File lock (flock) | Air-gapped environments |

---

## Where Locking Belongs

**Lock 1 — Prevent parallel AWX jobs on the same secret**
Owner: State Store `write_staging.yml`
The state store acquires a lock before writing staging. If the lock is already
held (another job is rotating this secret), it halts with a clear message.
Each provider uses its backend's native mechanism:
- SS: checkout/checkin
- Vault: check-and-set (CAS) on write
- Redis: SETNX (set-if-not-exists)
- GPG file: flock on the file

**Lock 2 — Prevent token refresh race under parallel forks**
Owner: SS Connector `_ensure_token.yml`
Already implemented via `/tmp/.ss_token_refresh_lock`.
Container-local, safe in AWX.

---

## Switching from mock to production

1. Confirm `staging_password` custom field exists on SS secrets
2. Confirm SS checkout/checkin permissions for the service account
3. Change in `group_vars/all.yml`:
   ```yaml
   state_store:
     source:    ss_current
     mechanism: field
   ```
4. Test with a non-production group first
5. Implement checkout/checkin in `ss_current/field/write_staging.yml`
   and `ss_current/field/clear_staging.yml` (TODO comments already in place)
