---
name: dev-git-commit-style
description: 当用户要求提交代码、创建 commit、整理暂存并提交，且希望遵循固定提交格式、暂存规范和提交流程时，使用这个 skill。
---

# Git 提交规范

这个 skill 用于执行代码提交，目标是让提交过程稳定、可复用、符合固定格式。

## 触发场景

当用户表达以下意图时使用：

- 提交代码
- 帮我提交
- commit 一下
- 按规范提交
- 用固定格式提交

## 默认流程

1. 查看仓库的提交约定、`git status --short`、`git diff --staged` 和 `git diff`，确认本次意图和已有暂存内容。涉及版本号或发版说明时，按下方 Release 规则判断。
2. 每次提交聚焦一个目的，只暂存相关改动。提交前用 `git diff --staged` 核对实际内容，据此拟定提交信息。
3. 执行 `git commit`，用 `git log -1 --oneline` 和 `git status --short` 确认提交结果和剩余改动。

## 提交信息规则

普通提交默认写成 `<type>(<scope>): <中文摘要>`。没有明确范围时写成 `<type>: <中文摘要>`。

- 优先遵循用户明确指定的内容和仓库的提交约定。可用 `git log -10 --oneline` 参考已有模块名和术语。默认不添加 AI 署名或装饰后缀，即使历史提交中有也不沿用。
- 软件项目按功能模块选范围，如 `camera`、`image`。学习笔记按专题选范围，如 `linux`、`frontend`。同一范围沿用统一名称，默认用小写英文。
- 根据改动的主要目的判断范围。顺带更新索引仍保留原专题，项目级改动或跨多个主题且没有明确主次时省略范围。
- 摘要用动词开头，写清具体变化，尽量控制在 30 个字以内。保留代码标识符原名，避免重复范围或逐个罗列文件。
- 简单改动只写标题。需要交代原因或影响时，空一行补充正文。

示例：

- `fix(camera): 修复切换镜头时画面闪烁的问题`
- `perf(image): 降低图片解码时的内存占用`
- `docs(linux): 补充 Docker 端口映射练习`
- `docs(frontend): 重组 Web3D 工程学习文档目录`
- `docs: 精简 AGENTS.md 维护规则`

## 类型选择规则

- `feat`：新增功能
- `fix`：修复缺陷
- `perf`：改进性能
- `docs`：文档、注释、README、AGENTS 等说明性改动
- `refactor`：重构或清理代码，不改变功能
- `style`：纯格式调整，不改逻辑
- `test`：测试相关变更
- `ci`：持续集成、自动部署流程
- `build`：构建系统或依赖变更
- `chore`：其他维护工作

## 提交约束

- 只有明确要求提交时才执行提交。仅讨论规范或拟定提交信息时不暂存、不提交。
- “提交代码”只授权提交流程，不顺手修复、格式化、更新依赖或重新生成文件。发现明显问题时简短提示，除非用户要求处理或暂停，否则按已确认范围继续。
- 保留用户已有的暂存状态。无关改动已暂存时，确保能单独提交本次内容，无法安全分离时先确认。
- 不提交 `node_modules/`、IDE 配置、缓存文件或其他本地产物，除非用户明确要求。
- 默认不推送，也不改写提交历史。

## Release 提交流程

当用户表达以下意图时，也使用本 skill：

- 发新版本
- 提交版本号
- bump version
- release commit
- 打 tag
- 生成版本更新说明

默认采用稳定发版方案：`release commit + annotated tag`。

自动判断规则：

- 当用户只说“提交代码”时，如果工作区只包含版本号、构建号、App Store/TestFlight 更新说明、CHANGELOG、Release Notes 等发版元数据变更，则按 release 提交流程处理。
- 如果工作区同时包含业务代码、UI、资源、配置逻辑、测试等普通开发变更，则按普通提交流程处理，不自动打 tag。
- 如果 diff 同时包含版本号变更和业务代码变更，先提示用户拆分；默认只提交普通开发变更，不把它们混成 release commit。
- 如果无法确定版本号变更是否属于发版，先用一句话说明不确定点，并按普通提交流程继续，除非用户明确说这是新版本。

推荐流程：

1. 先检查 `git status --short`，确认工作区是否只有版本号、构建号、发布说明等发版相关变更。
2. 查看最近提交和 tag：`git log --oneline --decorate -n 10`、`git tag --sort=-creatordate | head`，确认上一个版本和本次版本关系。
3. 如果用户要求“发版”但还没有改版本号，可以按项目现有位置修改版本号/构建号；如果不确定版本文件位置，先搜索并确认。
4. release commit 的默认提交信息使用：`💎新版本——<version>`，保持本仓库历史风格。
5. release tag 的默认格式使用：`v-<version>`，例如 `v-1.1.4`，保持本仓库现有 tag 风格。
6. release tag 必须使用 annotated tag：`git tag -a v-<version> -m "v-<version>"`；不要使用 `git tag v-<version>` 创建 lightweight tag。
7. tag 应打在 release commit 上；如果本次没有 release commit，必须先向用户说明并确认是否直接给当前 HEAD 打 tag。
8. 完成后返回 release commit hash、tag 名称，以及本次版本包含的主要变更摘要。

约束：

- 不把普通功能改动混入 release commit；release commit 只包含版本号、构建号、发布说明等发版元数据。
- 不自动 push，除非用户明确要求推送 main 或 tags。
- 默认不执行 push；push 由用户手动在 GitHub Desktop 中完成。
- 发版完成后必须提醒用户在 GitHub Desktop 中点击 `Push origin`，并确认 tag 标签旁没有“未推送”上箭头；如果仍有上箭头，说明 tag 还没有到 GitHub 远端。
- 如果用户明确要求由 Codex 代为推送发版结果，才显式推送当前分支和当前版本 tag，例如：`git push origin main v-<version>`；不要依赖普通 `git push` 或 `git push --follow-tags`。
- 不使用 `git push --tags` 作为默认发版推送方式，避免把本地历史遗留 tag 一次性全部推到远端；只有用户明确要求同步所有 tag 时才使用。
- 不自动上传 App Store / TestFlight，除非用户明确要求。
- 如果本次版本号低于或等于最近 tag，先停止并提示风险。


## 输出方式

提交完成后，简洁返回：

- 实际提交信息
- commit hash

不要展开冗长总结，除非用户要求。
