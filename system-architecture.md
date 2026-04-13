# 系统架构设计方案

状态：Draft v2  
更新时间：2026-04-09  
依据文档：`project-prd-v3.md`、`agent-eval-dataset-spec-v1.md`

## 1. 文档目标

本文档定义“Agent 评测数据集管理工具”在当前 PRD v3 下的目标系统架构。

本版架构的核心目标不是“复杂版本控制”，而是：

- 围绕六层数据状态组织系统
- 保证各阶段数据集和记录之间可追溯
- 在指定评测任务后按任务完全分离
- 封装现有 `Docs/` 和 `Scripts/` 中已沉淀的评测能力
- 支持端到端任务从 Langfuse 直接读取 trace 和 score

## 2. 架构结论

当前项目最合适的系统架构是：

- 以 `dataset_set` + `dataset_record` 作为主数据模型
- 以 `dataset_relation` + `record_relation` 作为主追溯模型
- 以 `task_binding` 作为任务分叉点
- 以 `process_job` + `operation_log` + `metric_result` 作为过程审计与结果沉淀模型

系统不再以 `dataset_version`、`sample_revision` 这类重版本对象作为主中心，而是以“原始数据 -> 规范化数据 -> 待规范评测集 -> 规范化评测集 -> 标准评测集 -> 完备评测集”的业务流为中心。

## 3. 设计原则

### 3.1 以业务状态为中心

系统中的核心状态统一为：

- 原始数据
- 规范化数据
- 待规范评测集
- 规范化评测集
- 标准评测集
- 完备评测集

系统要管理的是这些状态之间的转换，而不是文件级快照。

### 3.2 以可追溯替代重版本控制

系统必须回答以下问题：

- 某份规范化数据来自哪份原始数据
- 某份待规范评测集来自哪份规范化数据
- 某份标准评测集来自哪份规范化评测集
- 某份完备评测集来自哪份标准评测集，或来自哪份规范化评测集
- 某条记录由哪条上游记录生成、审查或补充得到

### 3.3 两个核心人工审查节点

当前系统有两个明确的人工处理节点：

- 原始数据清洗
- 待规范评测集人工审查

这两个节点的主要操作统一为：

- 删除
- 撤销删除
- 修改字段内容

### 3.4 指定任务后按任务完全分离

规范化评测集之前走公共链路。  
从“指定评测任务”开始，后续标准答案导入、运行结果导入、指标计算、坏例复核都必须按任务完全分离。

### 3.5 优先复用现有脚本和资料

当前系统不应重写所有评测逻辑，而应优先封装：

- `Docs/` 中的验收报告和 SOP
- `Scripts/` 中已可执行的评测脚本

### 3.6 Langfuse 是集成目标，不是主库

Langfuse 在当前架构中的角色是：

- 端到端任务的 trace 和 score 来源
- 外部评测系统集成点

系统主数据仍以 PostgreSQL 为准，不依赖 Langfuse 作为主数据源。

## 4. 架构边界

系统负责：

- 源文件导入与字段映射
- 原始数据与规范化数据治理
- 规范化数据生成待规范评测集
- 待规范评测集人工审查并发布为规范化评测集
- 规范化评测集打标签、筛选、指定任务
- 各任务标准评测集、完备评测集和指标结果管理
- 端到端任务从 Langfuse 读取 trace 和 score
- 坏例复核、结果导出和归档

系统不直接负责：

- 在线运行 Agent 并生成预测结果
- 通用标注平台能力
- 通用对象存储服务
- 模型训练、微调或推理服务编排

说明：

- 当前系统更像“评测数据集管理与结果治理平台”
- 外部脚本、Agent、Langfuse 仍然是输入来源或计算能力来源

## 5. 总体架构

```text
User / CLI / Future API & UI
          |
          v
Application Service Layer
  - ImportMappingService
  - DataGovernanceService
  - DraftEvalGenerationService
  - EvalReviewPublishService
  - TaggingFilteringService
  - TaskBindingService
  - TaskBranchService
  - MetricResultService
          |
          v
Domain & Mapper Layer
  - import_job
  - field_mapping
  - dataset_set
  - dataset_record
  - dataset_relation
  - record_relation
  - task_binding
  - process_job
  - operation_log
  - metric_result
          |
   +------+------------------+
   |                         |
   v                         v
PostgreSQL               Runner & Adapter Layer
System of Record         - ScriptRunner
                          - LangfuseAdapter
                          - FileParser
                          - ArtifactWriter
```

## 6. 分层说明

### 6.1 接入层

当前建议支持两类入口：

- CLI
- Future Web API / 管理后台 UI

职责：

- 参数接收
- 权限校验
- 文件上传入口
- 任务触发入口
- 结果查询入口

### 6.2 应用服务层

按当前 PRD 模块边界拆分为以下服务：

- `ImportMappingService`
  - 导入 CSV、XLSX、JSONL、trace 文件
  - 读取列结构
  - 保存字段映射结果
  - 生成原始数据

- `DataGovernanceService`
  - 原始数据人工删除、撤销删除、字段修改
  - 生成规范化数据

- `DraftEvalGenerationService`
  - 基于规范化数据生成待规范评测集
  - 复用 Dify Agent 或脚本能力

- `EvalReviewPublishService`
  - 待规范评测集人工审查
  - 发布为规范化评测集

- `TaggingFilteringService`
  - 规范化评测集打标签
  - 按标签筛选和导出问题池

- `TaskBindingService`
  - 将某份规范化评测集绑定到某个任务
  - 从这里触发后续任务分支

- `TaskBranchService`
  - 管理意图识别、实体提取、Text2SQL、端到端、工具调用各任务链路
  - 生成标准评测集或完备评测集
  - 调用对应脚本或外部集成

- `MetricResultService`
  - 计算指标
  - 聚合坏例
  - 输出图表、报告、下载产物

### 6.3 领域与持久化层

该层负责：

- 统一数据模型落库
- 查询和筛选
- 数据集追溯关系维护
- 记录级关系维护
- 人工操作审计

建议的 Mapper 粒度：

- `ImportJobMapper`
- `FieldMappingMapper`
- `DatasetSetMapper`
- `DatasetRecordMapper`
- `DatasetRelationMapper`
- `RecordRelationMapper`
- `TaskBindingMapper`
- `ProcessJobMapper`
- `OperationLogMapper`
- `MetricResultMapper`

### 6.4 Runner 与适配层

该层负责对接外部脚本和外部平台：

- `ScriptRunner`
  - 执行 `Scripts/` 下已有脚本
  - 负责参数拼装、运行状态记录、错误捕获

- `LangfuseAdapter`
  - 读取端到端任务所需的 trace 和 score
  - 负责 Langfuse 字段到系统字段的映射

- `FileParser`
  - 统一解析 CSV、XLSX、JSONL、trace、score、combine 文件

- `ArtifactWriter`
  - 统一输出 bad case、图表、报告和导出文件

## 7. 数据架构

### 7.1 六层数据状态

系统中的 `dataset_set.stage_type` 应统一为：

- `raw_data`
- `normalized_data`
- `draft_eval_set`
- `normalized_eval_set`
- `standard_eval_set`
- `complete_eval_set`

### 7.2 主数据对象

当前主数据模型以 [agent-eval-dataset-spec-v1.md](D:/Codex_Project/AgentBench/agent-eval-dataset-spec-v1.md#L114) 为准，核心对象为：

- `import_job`
- `field_mapping`
- `dataset_set`
- `dataset_record`
- `dataset_relation`
- `record_relation`
- `task_binding`
- `process_job`
- `operation_log`
- `metric_result`

### 7.3 数据集实例模型

`dataset_set` 表示一个具体的数据集实例，例如：

- 一次导入产生的一份原始数据
- 一次清洗后的一份规范化数据
- 一次发布后的规范化评测集
- 某任务的一份标准评测集
- 某任务的一份完备评测集

`dataset_record` 表示该实例中的具体记录。

### 7.4 可追溯关系模型

系统需要维护两层关系：

- `dataset_relation`
  - 回答“这份数据集是从哪份数据集来的”

- `record_relation`
  - 回答“这条记录是由哪条上游记录生成或修改而来的”

### 7.5 任务分叉模型

`task_binding` 是架构中的关键分叉点。

绑定前：

- 数据按公共链路处理

绑定后：

- 按任务完全分离
- 每个任务拥有自己的标准评测集、完备评测集、指标结果和坏例

## 8. 核心流程设计

### 8.1 源文件导入与字段映射流程

```text
source file
-> import_job
-> field_mapping
-> raw dataset_set
-> raw dataset_record
```

说明：

- 用户在 UI 或 CLI 中完成列拖拽映射
- 映射结果写入 `field_mapping`
- 导入完成后生成一份原始数据集实例

### 8.2 原始数据治理流程

```text
raw dataset_set
-> manual delete / restore / edit
-> operation_log
-> normalized dataset_set
-> record_relation(cleaned_from)
```

说明：

- 原始数据和规范化数据之间不依赖复杂版本体系
- 通过操作日志和关系表实现追溯

### 8.3 待规范评测集生成与发布流程

```text
normalized dataset_set
-> draft generation job
-> draft_eval_set
-> manual review
-> publish
-> normalized_eval_set
```

说明：

- 待规范评测集先生成，再人工审查
- 通过“发布”动作进入规范化评测集

### 8.4 规范化评测集打标签与指定任务流程

```text
normalized_eval_set
-> tag / filter
-> task_binding
-> task branch
```

说明：

- 标签仍保存在规范化评测集记录中
- 任务绑定之后才进入任务专属流程

### 8.5 一般任务链路流程

适用于：

- 意图识别
- 实体提取
- Text2SQL
- 工具调用

流程：

```text
normalized_eval_set
-> import expected_output
-> standard_eval_set
-> import output
-> complete_eval_set
-> metric calculation
-> metric_result
```

### 8.6 端到端链路流程

流程：

```text
normalized_eval_set
-> input trace_id
-> LangfuseAdapter
-> complete_eval_set
-> metric calculation
-> metric_result
```

说明：

- 用户只需要填写 `trace_id`
- 系统从 Langfuse 读取 trace 和 score
- 系统按 `Scripts/端到端/验收/combine/combine_验收50.csv` 的列结构入库

### 8.7 结果复核与导出流程

```text
complete_eval_set + metric_result
-> bad case aggregation
-> report / chart / export
-> result review page
```

## 9. 脚本复用架构

首期架构不重写全部算法逻辑，而是统一封装以下脚本能力：

- `Scripts/意图识别/意图识别计算.py`
- `Scripts/Text2SQL/准确率/执行准确率计算.py`
- `Scripts/Text2SQL/语法有效率/计算语法有效率.py`
- `Scripts/Text2SQL/esm/计算esm.py`
- `Scripts/工具调用/caculate_Recall_Precision.py`
- `Scripts/实体提取/verify_llm.py`
- `Scripts/实体提取/ambiguity.py`
- `Scripts/端到端/combination.py`
- `Scripts/端到端/analyze_latency.py`

统一 Runner 接口建议保持为：

```java
public interface MetricRunner {
    MetricRunResult run(TaskContext taskContext, List<Path> inputFiles, RunnerContext context);
}
```

其中：

- `TaskContext` 描述任务类型、数据集实例、输入输出路径
- `RunnerContext` 描述执行参数、环境配置和产物目录

## 10. 模块职责映射

系统模块应与当前 PRD 模块一一对应：

1. 数据接入与字段映射模块
   - 对应 `ImportMappingService`

2. 原始数据与规范化数据治理模块
   - 对应 `DataGovernanceService`

3. 待规范评测集生成与问题导出模块
   - 对应 `DraftEvalGenerationService`

4. 待规范评测集人工审查与发布模块
   - 对应 `EvalReviewPublishService`

5. 规范化评测集标记与筛选模块
   - 对应 `TaggingFilteringService`

6. 评测任务指定模块
   - 对应 `TaskBindingService`

7. 意图识别评测链路模块
   - 对应 `IntentEvalService`

8. 实体提取评测链路模块
   - 对应 `EntityExtractionEvalService`

9. Text2SQL评测链路模块
   - 对应 `Text2SqlEvalService`

10. 端到端评测链路模块
   - 对应 `EndToEndEvalService`

11. 工具调用专项评测链路模块
   - 对应 `ToolCallingEvalService`
   - 当前处于预留状态

12. 结果展示与坏例复核模块
   - 对应 `MetricResultService`

## 11. 技术栈建议

### 11.1 后端

- `Java 21`
- `Spring Boot 3.x`
- `Spring Web`
- `Jakarta Validation`
- `Picocli`
- `MyBatis`
- `Flyway`
- `PostgreSQL`

### 11.2 前端

前端继续复用 `Design/bistu-agent-bench-main/` 的现有原型技术栈：

- `React 18`
- `TypeScript`
- `Vite`
- `React Router`
- `@tanstack/react-query`
- `Tailwind CSS`
- `shadcn/ui + Radix UI`

### 11.3 集成与执行

- `ProcessBuilder` 执行 Python 脚本
- `WebClient` / `RestClient` 调用 Langfuse 或其他外部服务
- `Jackson`、`Apache Commons CSV`、`Apache POI` 解析文件

## 12. 非功能设计

### 12.1 可审计性

以下动作必须可审计：

- 导入
- 字段映射
- 删除
- 撤销删除
- 字段修改
- 发布规范化评测集
- 任务绑定
- 导入标准答案
- 导入运行结果
- 同步 Langfuse
- 计算指标
- 导出结果

### 12.2 可扩展性

- 新任务类型通过 `task_type` 扩展
- 新指标通过新增脚本 Runner 或适配器扩展
- 新文件格式通过 `FileParser` 扩展

### 12.3 兼容性

当前兼容目标不是旧 schema，而是：

- 兼容现有 `Docs/` 中的验收资料
- 兼容现有 `Scripts/` 中的输入输出格式
- 兼容现有原型前端页面的主要信息结构

### 12.4 安全与治理

- API Key、外部服务地址、敏感数据不得硬编码
- 敏感数据需通过环境变量配置
- 导出结果和归档产物需控制访问范围

## 13. 演进路线

### M1：公共链路落地

- 完成 `import_job`、`field_mapping`、`dataset_set`、`dataset_record`
- 完成原始数据、规范化数据、待规范评测集、规范化评测集主链路

### M2：任务分支落地

- 完成 `task_binding`
- 落地意图识别、实体提取、Text2SQL 三条链路

### M3：端到端集成

- 接入 LangfuseAdapter
- 落地 `trace_id -> trace + score -> 完备评测集` 流程

### M4：指标与结果治理

- 接入首批指标脚本
- 落地 bad case、图表、报告、导出

### M5：平台化

- 对接正式 API
- 接入正式 UI
- 增强权限、协作和任务治理能力

## 14. 待确认事项

- 规范化评测集标签字段是否需要拆成独立标签表，还是继续以 JSON 方式保留
- 端到端任务的 `score_json` 是否要统一拆成结构化字段
- 工具调用专项链路何时从“预留”进入正式开发
