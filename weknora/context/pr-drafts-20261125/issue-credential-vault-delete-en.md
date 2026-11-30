### Affected Component

Backend Service & API

### Bug Description

In the per-user credential vault (Settings → Credential Vault, shipped in v0.9.1), deleting a saved login does not remove it from the database: the row stays in `credential_vault_items` with its `secret_ciphertext` (the AES-256-GCM-encrypted password) fully intact.

The table carries a `deleted_at` column and the delete only stamps that column (a soft delete). No job ever purges soft-deleted rows, and the UI can no longer see or restore the entry afterwards. The net effect: a password the user believes they deleted is retained in the database indefinitely.

### Steps to Reproduce

1. Open Settings → Credential Vault, create a login for any site (e.g. `sentinel-test.com`) with a username and password, and save it;
2. Delete the entry from the list — it disappears from the UI;
3. Inspect the database on the server:

```sql
SELECT id, site, username, length(secret_ciphertext) AS cipher_len,
       deleted_at IS NOT NULL AS deleted
FROM credential_vault_items;
```

Repeat the create → delete cycle once more (e.g. `baidu.com`): every deleted entry is still sitting in the table.

### Expected Behavior

Deleting a saved login should remove the row — or at least purge its `secret_ciphertext`. The user's intent when deleting is that the password is no longer retained.

### Actual Behavior

The row remains in `credential_vault_items` with `deleted_at` set and the ciphertext untouched. Observed on our instance:

```text
                  id                  |       site        | cipher_len | deleted
--------------------------------------+-------------------+------------+---------
 ef1ef720-f8ac-4acb-be8a-15ea67984d54 | sentinel-test.com |        227 | t
 8494da5d-23e1-4873-8f71-43ad0f20361c | baidu.com         |        219 | t
```

Both entries were deleted through the UI; the ciphertext lengths match what was saved. After deletion no read path can reach the row and nothing purges it, so the ciphertext is retained indefinitely.

### WeKnora Version

App Version: v0.9.1, UI Version: v0.9.1

### Deployment Method

Docker Compose

### Operating System

Ubuntu 22.04 (Docker host)

### Relevant Logs

None — this is a silent data-retention issue, found by querying the database directly.

### Confirmation

- [x] I have searched existing issues and confirmed this is a new one
