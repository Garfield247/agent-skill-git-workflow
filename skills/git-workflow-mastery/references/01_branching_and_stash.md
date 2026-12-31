# 分支治理策略、环境隔离与工作区暂存 (Branching & Stash)

## 1. 四级分支边界与单枝复用铁律

| 分支类别 | 代表分支 | 操作边界与流向红线 |
| :--- | :--- | :--- |
| **受保护主干** | `main` / `master` | 线上基线；尽量不直接修改提交（业务仓严禁直改），仅合入经验证的开发/发布分支 |
| **环境与测试分支** | `dev` / `dev-test` / `test` / `stage` | 环境集成专用；**不直接裸写开发、严禁基于 `test`/`dev-test` 切新开发分支、严禁将 `test`/`dev-test` 静默合并回 `dev` 或 `main`/`master`**（防止测试废案与临时联调污染开发与上线） |
| **日常开发分支** | `feature/*` / `fix/*` / `refactor/*` | **单枝复用原则**：基于干净基线（`main` 或干净 `dev`）切出；**同会话及后续连续小需求/优化继续在本分支推进提交**，严禁“小需求连环开新分支”导致漏提交与合并混乱 |
| **线上紧急热修** | `hotfix/{id}-{desc}` | 严格基于 `main` / `master` 切出，修复验证后经确认合入主干并打 Tag |

> **合并前置门禁**：任何把代码合入 `dev`、`test` 或 `main`/`master` 的操作（`merge` / `rebase` / `cherry-pick`），**执行前必须核对源分支与目标分支名称并征得用户明确确认**，严禁静默跨分支合并。

---

## 2. 分支命名格式

- **功能特性 / 优化需求**：`feature/{issue_id}-{brief_desc}`（例如 `feature/102-user-auth`）；
- **Bug 修复分支**：`bugfix/{issue_id}-{bug_desc}` 或 `fix/{brief_desc}`；
- **线上热修**：`hotfix/{issue_id}-{bug_desc}`。

---

## 3. 工作区临时暂存 (`git stash`)

需要临时切换分支处理紧急 Bug 或拉取最新代码时：

```bash
# 1. 显式添加备注进行暂存 (严禁无备注裸跑 git stash)
git stash push -m "wip: 正在调试订单支付逻辑，临时暂存"

# 2. 查看暂存列表
git stash list

# 3. 恢复最近一次暂存并保留 stash 栈记录 (安全推荐)
git stash apply stash@{0}

# 4. 弹出并彻底移除最近一次暂存
git stash pop
```
