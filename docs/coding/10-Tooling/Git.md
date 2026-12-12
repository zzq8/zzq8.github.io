---
article: true
updated: 2026-04-22 00:10:21
icon: tabler:git-merge
---
# Git

## 一、基础学习

日常多用即可 ！！！ 要学好, 两个地址就够了:

- [⭐️ Git Game](https://learngitbranching.js.org/)

- [菜鸟教程](https://m.runoob.com/git/git-basic-operations.html)

<img src="https://www.runoob.com/wp-content/uploads/2015/02/git-command.jpg" alt="img" style="zoom:150%;" />

- workspace：工作区
- staging area：暂存区/缓存区
- local repository：版本库或本地仓库
- remote repository：远程仓库



## 二、日常使用

AI 场景下

git tree via: https://blog.miniasp.com/post/2023/10/29/git-worktree-manage-multiple-working-directories





idea 开发, 回滚

-q: revert vs drop

|                       | revert            | drop（rebase）                  |
| --------------------- | ----------------- | ------------------------------- |
| 原提交是否还在 log 里 | 还在              | 不在                            |
| 是否新增提交          | 是（Revert 提交） | 否（整条被删）                  |
| 是否改已有提交的 hash | 否                | 是                              |
| 已 push 的共享分支    | 首选              | 一般避免，除非协调好 force push |

怎么选：远程上、要保留完整审计轨迹 → revert；本地或私有分支、**想历史干净、像没提交过** → rebase drop（或配合 reset）。



-q: 如果要回滚能只回滚这单个 pr 吗? 如果这个 pr 后面还有很多提交呢

git revert -m 1 61f5c7f9b -n

* 只把反算出来的差异放进暂存区，不提交
* -m 是 mainline（主线） 的缩写：revert 一个合并提交时，git 需要知道“以哪个父提交为基准”去反算差异。



#### 配置 /SKILL 技能

[SKILL -> git-commit-helper](https://skillsmp.com/skills/davila7-claude-code-templates-cli-tool-components-skills-development-git-commit-helper-skill-md)

#### 偶尔用用

- git reset HEAD~
