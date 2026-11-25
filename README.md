# my-first-repo

Kornicyou 的第一个 GitHub 仓库，用于验证本地 Git 与 GitHub 的连通性，并作为后续个人项目的模板。

## 环境

- 客户端：GitHub Desktop 3.6.11（Windows 10 22H2）
- Git：2.56.1.windows.1（GitHub Desktop 自带，路径 `%LOCALAPPDATA%\GitHubDesktop\app-3.6.11\resources\app\git\cmd\git.exe`）
- 本地仓库位置：`D:\GitHub\my-first-repo`（**唯一工作副本**）
- 远程地址：`git@github.com:Kornicyou/my-first-repo.git`（SSH）
- 账号：Kornicyou（github.com/Kornicyou）

## 用途

1. 验证提交（commit）与推送（push）链路是否正常
2. 后续作为个人项目模板使用

## 初始提交

创建于 2026-11-17。

## 常用命令速查

| 目的 | 命令 |
| --- | --- |
| 查看当前状态 | `git status` |
| 查看远程地址 | `git remote -v` |
| 查看提交历史 | `git log --oneline -10` |
| 暂存全部改动 | `git add -A` |
| 提交并写说明 | `git commit -m "说明"` |
| 拉取远程更新 | `git pull` |
| 推送到 GitHub | `git push` |
| 撤销未暂存的改动 | `git restore .` |
| 新建并切换分支 | `git switch -c 分支名` |
| 克隆别人的开源库 | `git clone --depth 1 仓库地址` |
| 查看某文件改动 | `git diff 文件名` |

> 提示：`--depth 1` 只拉取最新一次提交，克隆大仓库时速度快、占空间小；需要完整历史时去掉该参数。

## 后续计划

- [ ] 补齐目录结构：`docs/`（笔记）、`src/`（代码）、`assets/`（图片素材）
- [ ] 添加 `.gitignore`（排除临时文件、日志、编译产物）
- [ ] 完成第一个真实小项目：用 Python 自动生成 Excel 报表
- [ ] 练习分支与 PR 流程：`feature/xxx` 分支 → 提交 → 合并
- [ ] 每月检查一次仓库体积，避免误提交大文件

## 维护约定

1. **只保留一个工作副本**（`D:\GitHub\my-first-repo`），避免多处修改导致分叉。
2. 推送前先在本地 `git status` 确认，避免把临时文件一起提交。
3. 涉及密钥、账号、客户数据的文件一律不提交，用 `.gitignore` 排除。
