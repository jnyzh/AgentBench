# 仓库协作指南

## 项目结构与关键目录索引

- `project-prd-v3.md`：产品需求基线。涉及功能设计、页面流程或数据模型调整前，先阅读该文档。
- `agent-eval-dataset-spec-v1.md`：评测数据集规范基线。数据集定义、字段语义、导入导出格式必须遵循该文档。
- `system-architecture.md`：系统架构基线。系统分层、服务边界、模块职责和实现决策必须遵循该文档。

关键目录索引：

- `Design/bistu-agent-bench-main/`：前端主工程目录，基于 React + TypeScript。
- `Design/bistu-agent-bench-main/src/`：前端源码主目录。
- `Design/bistu-agent-bench-main/src/components/`：通用组件目录。
- `Design/bistu-agent-bench-main/src/components/ui/`：共享 UI 组件目录。
- `Design/bistu-agent-bench-main/src/pages/`：页面级路由与视图目录。
- `Design/bistu-agent-bench-main/src/test/`：前端测试相关代码与测试配置目录。
- `Design/bistu-agent-bench-main/public/`：前端静态资源目录。
- `Design/Pics&Description/`：界面原型图片与界面说明材料目录，用于对照页面原型和交互预期。
- `Docs/`：智能体评测相关文档总目录，存放评测过程、验收材料、结果说明与阶段记录。
- `Docs/dev-records/`：阶段开发记录目录，按阶段保存目标、改动、命令、测试结果和后续计划。
- `Docs/Text2SQL/`：Text2SQL 方向的评测与验收文档。
- `Docs/工具调用/`：工具调用方向的评测与验收文档。
- `Docs/意图识别/`：意图识别方向的评测与验收文档。
- `Docs/实体提取/`：实体提取方向的评测与验收文档。
- `Docs/端到端/`：端到端方向的评测与验收文档。
- `Scripts/`：智能体评测脚本总目录，存放各方向的实现代码以及生成产物。
- `Scripts/Text2SQL/`：Text2SQL 评测脚本与产物目录。
- `Scripts/工具调用/`：工具调用评测脚本与产物目录。
- `Scripts/意图识别/`：意图识别评测脚本与产物目录。
- `Scripts/实体提取/`：实体提取评测脚本与产物目录。
- `Scripts/端到端/`：端到端评测脚本与产物目录。
- `Backend/`：后端相关实现目录；如涉及接口、服务或后端逻辑，请先确认其现状再修改。

补充约束：

- `Docs/` 下文件与 `Scripts/` 下生成产物默认视为项目资料，只有在变更明确且已记录的情况下才允许修改或替换。
- `Scripts/` 中应将可复用脚本与生成出的 `.jsonl`、`.csv`、`.png`、`.xlsx` 等产物分开管理，避免混放。

## 约束性文档

- 开发过程中，所有数据集定义、字段语义、导入导出规范必须遵循 `./agent-eval-dataset-spec-v1.md`。
- 开发过程中，系统分层、服务边界和实现决策必须遵循 `./system-architecture.md`。
- 如果当前开发需求、实现细节、数据结构或流程与上述任一文档冲突，必须先停止开发并与用户确认，之后才能继续。

## 构建、测试与开发命令

前端相关命令在 `Design/bistu-agent-bench-main/` 目录下执行：

- `npm install`：安装 Vite / React 前端依赖。
- `npm run dev`：启动本地开发环境。
- `npm run build`：构建生产版本。
- `npm run preview`：本地预览构建产物。
- `npm run lint`：运行 ESLint 检查前端代码。
- `npm run test`：运行一次 Vitest 测试。
- `npm run test:watch`：以监听模式运行 Vitest。

Python 脚本可在仓库根目录或具体任务目录下执行，例如：

- `python Scripts/意图识别/意图识别计算.py`
- `python Scripts/端到端/combination.py --help`

## 编码风格与命名规范

- TypeScript / React 代码使用 2 空格缩进。
- 前端组件优先使用函数式组件。
- 页面和组件文件使用 PascalCase 命名，例如 `DatasetDetail.tsx`。
- Hooks 放在 `src/hooks/` 下，并使用 `useXxx` 命名模式。
- Python 脚本使用 4 空格缩进，并采用 snake_case 文件名，例如 `analyze_query_intent.py`。
- 前端代码风格统一交由 ESLint 约束；保持导入显式，避免保留无用的 mock 数据。

## 测试要求

- 前端单元测试使用 Vitest；测试文件放在 `src/test/` 附近或与功能文件同目录，命名为 `*.test.ts` 或 `*.test.tsx`。
- 仓库中已有 Playwright 配置；涉及主要路由或关键流程变更时，应补充 E2E 测试。
- 当前快照未定义全局覆盖率门槛，因此每次修改页面、工具函数或解析脚本时，都应补充有针对性的测试。
- 每个开发阶段结束前都必须完成测试。至少运行与本次变更相关的检查，例如 `npm run lint`、`npm run test`、`npm run build`，或对应 Python 脚本命令。

## 提交与 Pull Request 规范

- 当前 GitHub 仓库地址为 `https://github.com/jnyzh/AgentBench.git`。
- 当前工作区快照不包含 `.git` 历史，因此无法核实现有提交规范；从现在开始统一使用 Conventional Commits，例如 `feat:`、`fix:`、`docs:`、`refactor:`、`test:`。
- 本仓库提交时应使用以下 Git 身份：
  - `user.name = zhihao_yuan`
  - `user.email = 1162258241@qq.com`
- 如果本地 Git 身份缺失，提交前先执行：
  - `git config user.name "zhihao_yuan"`
  - `git config user.email "1162258241@qq.com"`
- 每次提交应保持聚焦，按阶段或模块拆分，例如 `feat(design): add dataset review filters`。
- 仅在当前阶段所需测试全部通过后再提交。
- PR 说明至少应包含：变更目的、涉及路径、人工验证步骤、关联任务或问题链接，以及 UI 变更截图。

## 阶段交付流程

- 每个阶段严格遵循以下顺序：开发 -> 测试 -> 提交 -> 编写阶段记录 -> 开始下一阶段。
- 阶段记录统一存放在 `Docs/dev-records/` 中。
- 文件命名可使用 `stage-01.md`、`stage-02.md` 或 `2026-04-stage-01.md` 这类格式。
- 每份阶段记录至少包含：阶段目标、变更文件、执行命令、测试结果、已知问题、下一阶段计划。
- 在当前阶段测试通过且阶段记录已完成之前，不得开始下一阶段。

## 安全与配置提示

- 不要提交 API Key、内部接口地址或导出的客户数据。
- Python 脚本所需凭据应放入环境变量，不要硬编码在代码或文档中。
- `Docs/` 下的资料文件和 `Scripts/` 下的生成产物默认视为源材料；任何编辑、替换或删除都应是有意行为，并且要留下记录。
