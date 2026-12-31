---
name: git-workflow-mastery
description: >-
  Git 分支协作、变基冲突化解、精准暂存、Conventional Commits 中文提交与 .gitignore 治理规范。当任务涉及任何 Git 操作时自动激活。
---

# Git 全场景日常操作与提交治理规范 (Git Workflow Mastery Skill)

本技能定义了进行分支治理、变基同步、代码暂存、Conventional Commits 原子提交与安全推送时的工程标准与渐进式手册索引。

---

## 1. 核心铁律与绝对红线 (Core Redlines)

1. 🚨 **单枝复用与受保护/环境分支隔离 (Branch Reuse & Env Isolation Gate)**：
   - **禁止小需求连环起分支**：若当前位于受保护主干或环境分支，先基于干净基线创建 **1 个**工作分支；**一旦已处于当前开发分支，后续关联小需求、优化或修复必须继续复用当前分支**，严禁“一轮会话 10 个小需求起 10 个分支”导致漏提交与来回合并（仅跨独立大模块且用户要求隔离，或上一分支已合入收口时才新建）；
   - **主干/环境分支隔离与禁静默回合并**：尽量不直接操作 `main`/`master` 及 `dev`/`dev-test`/`test`/`stage` 等分支；**严禁以 `test`/`dev-test` 等测试分支作为切新分支基线，严禁将其静默合并（`merge`/`rebase`/`cherry-pick`）回 `dev` 或 `main`/`master`**（防废案与未验收代码污染上线），任何跨分支合并前必须获用户明确确认。
2. 🚨 **完成即提交与微调合并 (Done Means Commit & Amend Gate)**：
   - 任务完成且测试/编译通过后主动执行提交；同一需求多轮连续微调优先 `git commit --amend` 收敛至未推送 Commit，防碎片化历史。
3. 🚨 **精准显式暂存 (Precise Staging)**：
   - **严禁 `git add .`**；仅显式 `git add <file1> <file2>` 当前修改文件，**严禁触碰存量 Dirty 文件**。
4. 🚨 **Conventional Commits 与防破坏性强推**：
   - 提交统一 `<type>(<scope>): <中文动宾描述>`；**严禁裸 `git push -f`**（改用 `--force-with-lease`），未经授权严禁 `git reset --hard` 或 `git clean -fd`。

---

## 2. 标准开发工作流 (Standard Workflow)

1. **基线核验**：`git branch --show-current` 确认所在分支与远端基线（`git pull --rebase`）；
2. **分支分流**：在主干/环境分支时基于干净基线起 1 个工作分支（禁用 `test`/`dev-test` 作基线）；已处于开发分支则原地复用推进；
3. **差异自检**：`git diff` 与 `git status -s` 核对真实变更并隔离存量未追踪文件；
4. **精准暂存与原子交付**：显式暂存代码与同频更新的文档，执行首次 Commit 或同任务 `--amend`，输出 Short Commit Hash；跨分支合并须显式征询确认。

---

## 3. 渐进式专业参考手册 (Progressive Disclosure References)

| 场景模块 | 参考子文档 | 核心涵盖规范 |
| :--- | :--- | :--- |
| **分支策略、防污染与暂存** | [01_branching_and_stash.md](references/01_branching_and_stash.md) | • 四级分支边界、单会话复用与禁 `test`/`dev-test` 静默回合并<br>• `git stash push -m` 备注暂存与安全恢复 |
| **变基与冲突化解** | [02_rebase_and_conflict_resolution.md](references/02_rebase_and_conflict_resolution.md) | • 线性历史变基同步主干流程与冲突 4 步化解、`rebase --abort` 逃生门 |
| **原子提交与精准暂存**| [03_conventional_commits_and_staging.md](references/03_conventional_commits_and_staging.md) | • Conventional Commits 字典、显式精准暂存与 `--amend` 收敛 |
| **.gitignore 四大分类** | [04_gitignore_four_tier_template.md](references/04_gitignore_four_tier_template.md) | • 凭证、构建产物、依赖包与临时日志四大分块与动态模板维护 |
| **安全红线与 Reflog** | [05_safety_guardrails_and_reflog.md](references/05_safety_guardrails_and_reflog.md) | • `--force-with-lease` 租约推送与 `git reflog` 误操作自愈急救 |
