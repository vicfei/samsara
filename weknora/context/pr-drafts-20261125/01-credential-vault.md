# PR 稿 1 —— 凭据保险库：删除后密文残留（单缺陷版）

- 分支：`fix/credential-vault-delete`（worktree `/home/ubuntu/weknora-vault`，基线 upstream/main `71c32af92`）
- 2026-11-25 22:47 订正：#5966 标题+正文已改英文重发（用户令：对外文本一律英文），英文稿见 issue-credential-vault-delete-en.md
- 本地提交：`db10974ac`；3 个文件（repository 修复 + 仓库层测试 + 服务层测试断言）
- 配对 issue：提交后回填 #____（issue 稿见 `issue-credential-vault-delete.md`）
- 状态：test / vet / lint / fmt / 红绿 / 内部包编译全绿；**未 push、未开 PR**
- 边界说明（2026-11-25 用户要求）：原分支 `fix/credential-vault-hardening` 上的第二个修复
  「尾随 JSON 拒收」（`3d696735e`）**不在本 PR**，留作后续单独 issue+PR；两缺陷不混。

---

**Title**

```
fix(credential): delete saved logins outright so the ciphertext goes with them
```

**Body**

```markdown
## Description

Fixes #____

Deleting a saved login in the per-user credential vault (Settings → Credential Vault, shipped in v0.9.1) does not remove it: `CredentialVaultItem` carries `gorm.DeletedAt`, so `Delete` only stamped `deleted_at`. The row stayed in `credential_vault_items` with its `secret_ciphertext` (the AES-256-GCM-encrypted password), nothing ever purges soft-deleted rows, and the owner can neither see nor restore the entry from the UI. On a v0.9.1 instance, save a login, delete it, and the row is still there with the ciphertext intact — the user asked the secret to be gone, and it is not.

`Delete` is now a physical delete (`Unscoped()`), scoped to live rows (`deleted_at IS NULL`) so that:

- a repeated delete still answers "saved credential not found" (404), as before;
- rows soft-deleted before this change stay hidden — they are left alone rather than purged by a migration, because the vault first shipped in v0.9.1 and silently rewriting old rows is not this PR's call;
- no schema change: the `deleted_at` column and the partial unique index `WHERE deleted_at IS NULL` keep their current shape, and a deleted login's site/username slot is immediately reusable.

## Type of Change

- [x] 🐛 Bug fix
- [ ] ✨ New feature
- [ ] 💥 Breaking change
- [ ] 📚 Documentation update
- [ ] 🎨 Refactor
- [ ] ⚡ Performance improvement
- [ ] 🧪 Test
- [ ] 🔧 Configuration / Build / CI

## Related Issue

Fixes #____

## Testing

- [x] `go test -race -tags sqlite_fts5 ./internal/application/service/credential/` passes
- [x] `go test -tags sqlite_fts5 ./internal/application/repository/ ./internal/handler/` passes; new assertions cover: physical removal verified against the database (`Unscoped()` count reaches 0), a repeated delete still answers not found, rows soft-deleted earlier stay out of reach, and a deleted login frees its site/username slot
- [x] The new assertions fail on `main` (red-green verified by reverting the repository change)
- [x] `go vet -tags sqlite_fts5` clean on touched packages
- [x] `golangci-lint run --new-from-merge-base=upstream/main` reports 0 issues; `gofmt`/`gofumpt` clean

## Checklist

- [x] I have read the [Contributing Guide](../blob/main/CONTRIBUTING.md) (if applicable)
- [x] I have added tests that prove my fix is effective or my feature works
- [ ] I have added necessary documentation (if applicable)
- [x] I have confirmed this change does not contain unrelated modifications

## Screenshots

N/A — database-level fix; reproduction steps and before/after SQL are in #____.
```
