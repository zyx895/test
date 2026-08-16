# GitHub Token 获取教程（最简版）

> 只需 5 步即可获取一个 GitHub 个人访问令牌（Personal Access Token，简称 Token）。
> 获取后粘贴到本站的「个人 GitHub Token」弹窗中，即可以你自己的 GitHub 身份调用 API、提升搜索速率。
> **Token 只显示一次，请妥善保存。**

---

## 5 步获取 Token

### 1️⃣ 打开 Token 设置页

访问：<https://github.com/settings/tokens>

（需先登录 GitHub）

### 2️⃣ 点击生成按钮

点击 **Generate new token** → 选择 **Generate new token (classic)**

### 3️⃣ 填写基本信息

- **Note（名称）**：随便起个名字，例如 `github-helper`
- **Expiration（过期时间）**：建议 `90 days`（或按需选择）

### 4️⃣ 勾选权限

- **仅用于本站搜索加速**：可以**不勾选任何权限**（无 Scope 的 Token 仍可提升 GitHub API 速率上限）。
- **如需通过本站访问你的私有仓库**：勾选 **`repo`**（会自动选中其下所有子项）。
- 其它权限（如 `workflow`、`gist`、`delete_repo`）一般无需勾选。

### 5️⃣ 生成并复制

1. 滚动到页面底部，点击绿色 **Generate token** 按钮；
2. **立即复制**显示出来的 Token（形如 `ghp_xxxxxxxxxxxx...` 或 `github_pat_xxx`）；
3. 保存到记事本或密码管理器。

⚠️ **Token 只显示一次，关闭页面后无法再查看！**

---

## 安全提醒

- Token 等同于密码，请勿提交到代码仓库，也不要在公开场合分享；
- 如怀疑泄露，前往 <https://github.com/settings/tokens> 撤销并重新生成。
