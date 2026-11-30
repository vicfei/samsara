# Issue 稿 —— 凭据保险库删除残留（2026-11-25，用户已手动复现）

- 模板：`.github/ISSUE_TEMPLATE/bug_report.yml`（按其字段组织 body）
- 提交后此处回填 issue 编号：#____
- 自查：不含 zcode / generated with / 🤖

---

**Title**

```
[Bug]: 删除已保存的登录后，密码密文仍永久保留在数据库中
```

**Body**

```markdown
### Affected Component

Backend Service & API

### Bug Description

个人凭据保险库（v0.9.1 新增的 Settings → 凭据保险库功能）里删除一条已保存的登录后，数据库中该行并未真正删除，`secret_ciphertext`（AES-256-GCM 加密后的密码）仍完整保留。

`credential_vault_items` 表带有 `deleted_at` 列，删除操作只是写入 `deleted_at`（软删除）；而代码中没有任何任务清理软删除行，UI 上也看不到、无法恢复这条记录。结果是：用户以为已经删除的密码，其密文会一直留在库里。

### Steps to Reproduce

1. 打开 Settings → 凭据保险库，新建一条登录（任意站点，如 `sentinel-test.com`），填写用户名和密码并保存；
2. 在列表中删除这条登录，UI 上它消失了；
3. 在服务器上检查数据库：

```sql
SELECT id, site, username, length(secret_ciphertext) AS cipher_len,
       deleted_at IS NOT NULL AS deleted
FROM credential_vault_items;
```

再重复一次「新建 → 删除」（如 `baidu.com`），可以看到每一行都留在表里。

### Expected Behavior

删除已保存的登录后，该行（至少是 `secret_ciphertext`）应从数据库中移除：用户执行删除的意图是让这条密码不再留存。

### Actual Behavior

行仍保留在 `credential_vault_items` 中，`deleted_at` 已置位，`secret_ciphertext` 完整无缺。本机实测：

```text
                  id                  |       site        | cipher_len | deleted
--------------------------------------+-------------------+------------+---------
 ef1ef720-f8ac-4acb-be8a-15ea67984d54 | sentinel-test.com |        227 | t
 8494da5d-23e1-4873-8f71-43ad0f20361c | baidu.com         |        219 | t
```

两条都是「已在 UI 上删除」的登录，密文长度与保存时一致。删除后没有任何读取路径能再触达该行，也没有清理任务，密文将无限期留存。

### WeKnora Version

App Version: v0.9.1, UI Version: v0.9.1

### Deployment Method

Docker Compose

### Operating System

Ubuntu 22.04（Docker 宿主机）

### Relevant Logs

无报错日志——这是一个静默的数据留存问题，通过直接查询数据库发现。

### Confirmation

- [x] I have searched existing issues and confirmed this is a new one
```
