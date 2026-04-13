# Agent Eval Dataset Spec v1

状态：Draft v1  
更新时间：2026-04-09

## 1. 文档目标

本文档基于当前 `project-prd-v3.md`，重新定义 Agent 评测数据集管理工具的数据对象、流程约束和数据库设计。

本版规格重点解决以下问题：

- 明确六种数据/评测集的含义和边界
- 用统一的数据模型描述从原始数据到完备评测集的流转
- 保证各阶段评测集之间可追溯
- 支持在指定评测任务后按任务完全分离
- 支持端到端任务从 Langfuse 直接读取 trace 和 score

本版不再以“重版本控制”为核心，而是以“流程清晰 + 数据可追溯”为核心。

## 2. 适用范围

本规格覆盖以下业务范围：

- 源文件导入与字段映射
- 原始数据人工清洗
- 规范化数据生成待规范评测集
- 待规范评测集人工审查并发布为规范化评测集
- 规范化评测集打标签、筛选、指定任务
- 意图识别、实体提取、Text2SQL、端到端、工具调用五类任务链路
- 标准评测集、完备评测集、指标结果和坏例复核

说明：

- 工具调用专项评测链路当前仍为预留，不作为当前开发重点
- 端到端任务不依赖标准答案导入，而是直接依赖 Langfuse 中的 trace 和 score

## 3. 设计原则

### 3.1 以流程状态为核心

系统的核心不是“文件版本”，而是数据在不同业务阶段中的状态变化。数据状态统一为：

- 原始数据
- 规范化数据
- 待规范评测集
- 规范化评测集
- 标准评测集
- 完备评测集

### 3.2 以可追溯替代重版本控制

本版不单独设计复杂的版本快照、版本对比、版本冻结机制。  
系统需要记录的是：

- 某个数据集从哪里来
- 某条记录由哪条上游记录生成
- 某个任务评测集对应哪一个规范化评测集
- 某个完备评测集对应哪一个标准评测集或 Langfuse trace 来源

### 3.3 指定任务后按任务完全分离

规范化评测集在指定评测任务之前走公共链路。  
一旦指定任务，后续标准答案导入、结果导入、指标计算都必须按任务完全分离处理。

### 3.4 原始数据和待规范评测集以人工审查为主

当前业务中两处核心人工处理节点为：

- 原始数据清洗
- 待规范评测集审查

用户在这两个阶段的主要操作是：

- 删除
- 撤销删除
- 修改字段内容

### 3.5 端到端链路单独处理

端到端链路不依赖手工导入标准答案。  
用户只需要填写 `trace_id`，系统从 Langfuse 读取 trace 和 score，并按固定列结构入库。

## 4. 六种数据/评测集定义

| 名称 | 含义 | 核心特点 | 必备字段要求 |
| --- | --- | --- | --- |
| 原始数据 | 文件解析和字段映射完成后的第一层数据 | 还未经过人工清洗 | 至少保留导入映射后的字段和值，以及原始列内容 |
| 规范化数据 | 原始数据经过人工审查、删除、撤销删除、字段修改后的结果 | 可继续用于生成评测问题，但还不是评测集 | 至少保留 `input` 或后续生成评测集所需字段 |
| 待规范评测集 | 由规范化数据生成的问题集合 | 已具备评测问题形态，但还没人工审查 | `input` 必填，其他字段按任务生成结果决定 |
| 规范化评测集 | 待规范评测集经人工审查并发布后的结果 | 可打标签、筛选、指定评测任务 | `input` 必填，支持标签和任务绑定 |
| 标准评测集 | 已经有 `input` 和 `expected_output` 的评测集 | 适用于意图识别、实体提取、Text2SQL、工具调用 | `input`、`expected_output` 必填，`output` 为空 |
| 完备评测集 | 已有运行结果、可直接进入评测计算的评测集 | 适用于指标计算、坏例复核和结果展示 | 一般任务下 `input`、`expected_output`、`output` 必填；端到端任务下 `trace_id`、score 信息必填，`expected_output` 可为空 |

## 5. 业务主链路

### 5.1 公共主链路

`源文件导入与字段映射`
-> `原始数据`
-> `规范化数据`
-> `待规范评测集`
-> `规范化评测集`
-> `标签与筛选`
-> `指定评测任务`

### 5.2 指定任务后的任务链路

- 意图识别：`规范化评测集` -> `意图识别标准评测集` -> `意图识别完备评测集` -> `指标结果`
- 实体提取：`规范化评测集` -> `实体提取标准评测集` -> `实体提取完备评测集` -> `指标结果`
- Text2SQL：`规范化评测集` -> `Text2SQL标准评测集` -> `Text2SQL完备评测集` -> `指标结果`
- 端到端：`规范化评测集` -> `填写 trace_id` -> `端到端完备评测集` -> `指标结果`
- 工具调用：`规范化评测集` -> `工具调用标准评测集` -> `工具调用完备评测集` -> `指标结果`

## 6. 数据模型设计

为保证模型简单明了，本版使用“数据集实例 + 数据记录 + 关系表”的方式建模，不再采用旧版的 `dataset_version`、`sample_revision` 模型。

### 6.1 表设计总览

| 表名 | 用途 |
| --- | --- |
| `import_job` | 记录一次源文件导入 |
| `field_mapping` | 记录导入时的字段映射关系 |
| `dataset_set` | 记录一个具体的数据集实例，如某份原始数据、某份规范化评测集 |
| `dataset_record` | 记录某个数据集实例中的单条记录 |
| `dataset_relation` | 记录数据集实例之间的可追溯关系 |
| `record_relation` | 记录单条记录之间的可追溯关系 |
| `task_binding` | 记录规范化评测集与评测任务的绑定关系 |
| `process_job` | 记录生成、导入、同步、计算等处理任务 |
| `operation_log` | 记录人工删除、撤销删除、字段修改、发布等操作 |
| `metric_result` | 记录各任务评测指标结果 |

### 6.2 `import_job`

记录一次外部文件导入。

| 字段名 | 字段类型 | 是否可为空 | 默认值 | 描述 |
| --- | --- | --- | --- | --- |
| `id` | BIGINT | 否 | 自增 | 主键 |
| `job_code` | VARCHAR(64) | 否 | 无 | 导入任务唯一编码 |
| `source_file_name` | VARCHAR(255) | 否 | 无 | 上传文件名 |
| `source_type` | VARCHAR(32) | 否 | 无 | 来源类型，支持 `csv`、`xlsx`、`jsonl`、`trace_file` |
| `source_path` | TEXT | 是 | NULL | 文件存储路径 |
| `raw_set_id` | BIGINT | 是 | NULL | 导入后生成的原始数据集实例 ID |
| `parse_status` | VARCHAR(32) | 否 | `pending` | 解析状态 |
| `total_rows` | INT | 否 | 0 | 解析出的总行数 |
| `created_by` | VARCHAR(64) | 是 | NULL | 操作人 |
| `created_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 创建时间 |
| `finished_at` | DATETIME | 是 | NULL | 完成时间 |
| `remark` | TEXT | 是 | NULL | 备注 |

### 6.3 `field_mapping`

记录导入时用户将原始列拖拽到标准槽位的结果。

| 字段名 | 字段类型 | 是否可为空 | 默认值 | 描述 |
| --- | --- | --- | --- | --- |
| `id` | BIGINT | 否 | 自增 | 主键 |
| `import_job_id` | BIGINT | 否 | 无 | 对应的导入任务 ID |
| `original_column_name` | VARCHAR(255) | 否 | 无 | 原始列名 |
| `column_index` | INT | 是 | NULL | 原始列序号 |
| `target_field` | VARCHAR(32) | 否 | 无 | 目标字段，支持 `input`、`output`、`expected_output`、`meta_data` |
| `target_key` | VARCHAR(128) | 是 | NULL | 当目标字段为 `meta_data` 时，保存映射后的键名 |
| `is_enabled` | TINYINT(1) | 否 | 1 | 是否生效 |
| `created_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 创建时间 |

### 6.4 `dataset_set`

记录一个具体的数据集实例。  
例如：

- 一次导入生成的一份原始数据
- 一次清洗完成后的一份规范化数据
- 一次发布后的一份规范化评测集
- 某任务下的一份标准评测集
- 某任务下的一份完备评测集

| 字段名 | 字段类型 | 是否可为空 | 默认值 | 描述 |
| --- | --- | --- | --- | --- |
| `id` | BIGINT | 否 | 自增 | 主键 |
| `set_code` | VARCHAR(64) | 否 | 无 | 数据集实例唯一编码 |
| `set_name` | VARCHAR(128) | 否 | 无 | 数据集实例名称 |
| `stage_type` | VARCHAR(32) | 否 | 无 | 阶段类型，见下方枚举 |
| `task_type` | VARCHAR(32) | 是 | NULL | 任务类型，未指定任务前可为空 |
| `source_type` | VARCHAR(32) | 是 | NULL | 来源类型 |
| `source_path` | TEXT | 是 | NULL | 来源路径或外部文件路径 |
| `description` | TEXT | 是 | NULL | 描述 |
| `total_count` | INT | 否 | 0 | 总记录数 |
| `active_count` | INT | 否 | 0 | 有效记录数 |
| `set_status` | VARCHAR(32) | 否 | `active` | 数据集实例状态 |
| `created_by` | VARCHAR(64) | 是 | NULL | 创建人 |
| `created_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 创建时间 |
| `updated_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 更新时间 |
| `published_at` | DATETIME | 是 | NULL | 发布为规范化评测集时的发布时间 |

### 6.5 `dataset_record`

记录数据集实例中的单条记录。  
同一张表承载六种阶段的数据记录，通过 `set_id` 对应到具体阶段。

| 字段名 | 字段类型 | 是否可为空 | 默认值 | 描述 |
| --- | --- | --- | --- | --- |
| `id` | BIGINT | 否 | 自增 | 主键 |
| `set_id` | BIGINT | 否 | 无 | 所属数据集实例 ID |
| `row_no` | INT | 是 | NULL | 原始行号或导入序号 |
| `source_record_key` | VARCHAR(128) | 是 | NULL | 外部主键或业务主键 |
| `input_text` | LONGTEXT | 是 | NULL | 输入内容 |
| `output_text` | LONGTEXT | 是 | NULL | 实际输出 |
| `expected_output_text` | LONGTEXT | 是 | NULL | 标准答案 |
| `meta_data_json` | JSON | 是 | NULL | 元数据 |
| `raw_columns_json` | JSON | 是 | NULL | 原始列内容，仅原始数据阶段推荐填写 |
| `tags_json` | JSON | 是 | NULL | 标签集合，规范化评测集阶段主要使用 |
| `trace_id` | VARCHAR(128) | 是 | NULL | Langfuse trace ID，端到端任务主要使用 |
| `external_record_id` | VARCHAR(128) | 是 | NULL | 外部记录 ID，如端到端 CSV 中的 `id` |
| `project_id` | VARCHAR(128) | 是 | NULL | 外部项目 ID，如端到端 CSV 中的 `projectId` |
| `event_time` | DATETIME | 是 | NULL | 外部时间，如端到端 CSV 中的 `timestamp` |
| `score_json` | JSON | 是 | NULL | 评分结果，端到端任务主要使用 |
| `extra_payload_json` | JSON | 是 | NULL | 任务特有补充字段 |
| `is_deleted` | TINYINT(1) | 否 | 0 | 是否已被人工删除 |
| `created_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 创建时间 |
| `updated_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 更新时间 |

### 6.6 `dataset_relation`

记录数据集实例之间的关系，用于回答“这份数据集是从哪一份数据集来的”。

| 字段名 | 字段类型 | 是否可为空 | 默认值 | 描述 |
| --- | --- | --- | --- | --- |
| `id` | BIGINT | 否 | 自增 | 主键 |
| `parent_set_id` | BIGINT | 否 | 无 | 上游数据集实例 ID |
| `child_set_id` | BIGINT | 否 | 无 | 下游数据集实例 ID |
| `relation_type` | VARCHAR(64) | 否 | 无 | 数据集关系类型 |
| `task_type` | VARCHAR(32) | 是 | NULL | 任务类型 |
| `note` | TEXT | 是 | NULL | 备注 |
| `created_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 创建时间 |

### 6.7 `record_relation`

记录单条记录之间的关系，用于回答“这条记录是由哪条上游记录生成或修改而来”。

| 字段名 | 字段类型 | 是否可为空 | 默认值 | 描述 |
| --- | --- | --- | --- | --- |
| `id` | BIGINT | 否 | 自增 | 主键 |
| `parent_record_id` | BIGINT | 否 | 无 | 上游记录 ID |
| `child_record_id` | BIGINT | 否 | 无 | 下游记录 ID |
| `relation_type` | VARCHAR(64) | 否 | 无 | 记录关系类型 |
| `created_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 创建时间 |

### 6.8 `task_binding`

记录规范化评测集与评测任务的绑定关系。  
从这里开始，后续链路按任务完全分离。

| 字段名 | 字段类型 | 是否可为空 | 默认值 | 描述 |
| --- | --- | --- | --- | --- |
| `id` | BIGINT | 否 | 自增 | 主键 |
| `normalized_eval_set_id` | BIGINT | 否 | 无 | 规范化评测集 ID |
| `task_type` | VARCHAR(32) | 否 | 无 | 任务类型 |
| `status` | VARCHAR(32) | 否 | `active` | 绑定状态 |
| `bound_by` | VARCHAR(64) | 是 | NULL | 绑定人 |
| `bound_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 绑定时间 |
| `remark` | TEXT | 是 | NULL | 备注 |

### 6.9 `process_job`

记录系统中的处理任务，包括生成评测集、导入标准答案、导入运行结果、同步 Langfuse、计算指标等。

| 字段名 | 字段类型 | 是否可为空 | 默认值 | 描述 |
| --- | --- | --- | --- | --- |
| `id` | BIGINT | 否 | 自增 | 主键 |
| `job_code` | VARCHAR(64) | 否 | 无 | 处理任务唯一编码 |
| `job_type` | VARCHAR(64) | 否 | 无 | 任务类型，见下方枚举 |
| `task_type` | VARCHAR(32) | 是 | NULL | 任务类型 |
| `source_set_id` | BIGINT | 是 | NULL | 上游数据集实例 ID |
| `target_set_id` | BIGINT | 是 | NULL | 下游数据集实例 ID |
| `source_file_path` | TEXT | 是 | NULL | 导入文件路径 |
| `status` | VARCHAR(32) | 否 | `pending` | 处理状态 |
| `config_json` | JSON | 是 | NULL | 任务配置 |
| `created_by` | VARCHAR(64) | 是 | NULL | 创建人 |
| `created_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 创建时间 |
| `finished_at` | DATETIME | 是 | NULL | 完成时间 |
| `remark` | TEXT | 是 | NULL | 备注 |

### 6.10 `operation_log`

记录人工操作，用于审计和回放。

| 字段名 | 字段类型 | 是否可为空 | 默认值 | 描述 |
| --- | --- | --- | --- | --- |
| `id` | BIGINT | 否 | 自增 | 主键 |
| `set_id` | BIGINT | 否 | 无 | 所属数据集实例 ID |
| `record_id` | BIGINT | 是 | NULL | 记录级操作时对应的记录 ID |
| `operation_type` | VARCHAR(64) | 否 | 无 | 操作类型 |
| `field_name` | VARCHAR(64) | 是 | NULL | 修改字段名 |
| `before_value` | LONGTEXT | 是 | NULL | 修改前值 |
| `after_value` | LONGTEXT | 是 | NULL | 修改后值 |
| `operator` | VARCHAR(64) | 是 | NULL | 操作人 |
| `created_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 操作时间 |

### 6.11 `metric_result`

记录任务级或数据集级的指标结果。

| 字段名 | 字段类型 | 是否可为空 | 默认值 | 描述 |
| --- | --- | --- | --- | --- |
| `id` | BIGINT | 否 | 自增 | 主键 |
| `process_job_id` | BIGINT | 是 | NULL | 关联的指标计算任务 ID |
| `task_type` | VARCHAR(32) | 否 | 无 | 任务类型 |
| `complete_set_id` | BIGINT | 否 | 无 | 完备评测集 ID |
| `metric_name` | VARCHAR(64) | 否 | 无 | 指标名称 |
| `metric_group` | VARCHAR(64) | 是 | NULL | 指标分组 |
| `metric_value` | DECIMAL(18,6) | 是 | NULL | 指标值 |
| `metric_unit` | VARCHAR(32) | 是 | NULL | 指标单位 |
| `sample_count` | INT | 否 | 0 | 参与计算的样本数 |
| `metric_payload_json` | JSON | 是 | NULL | 指标详情 |
| `bad_case_path` | TEXT | 是 | NULL | 坏例文件路径 |
| `report_path` | TEXT | 是 | NULL | 报告文件路径 |
| `created_at` | DATETIME | 否 | CURRENT_TIMESTAMP | 创建时间 |

## 7. 关键枚举与约束

### 7.1 `dataset_set.stage_type`

- `raw_data`
- `normalized_data`
- `draft_eval_set`
- `normalized_eval_set`
- `standard_eval_set`
- `complete_eval_set`

### 7.2 `dataset_set.task_type`

- `intent`
- `entity_extraction`
- `text2sql`
- `end_to_end`
- `tool_calling`

### 7.3 `dataset_relation.relation_type`

- `import_to_raw`
- `raw_to_normalized`
- `normalized_to_draft_eval`
- `draft_to_normalized_eval`
- `normalized_eval_to_standard_eval`
- `standard_to_complete_eval`
- `normalized_eval_to_complete_eval`
- `normalized_eval_to_task_binding`

说明：

- 一般任务通过 `normalized_eval_to_standard_eval` 和 `standard_to_complete_eval` 串联
- 端到端任务可直接使用 `normalized_eval_to_complete_eval`

### 7.4 `record_relation.relation_type`

- `cleaned_from`
- `generated_from`
- `reviewed_from`
- `answer_aligned_from`
- `output_merged_from`
- `trace_loaded_from`

### 7.5 `process_job.job_type`

- `generate_draft_eval`
- `publish_normalized_eval`
- `bind_task`
- `import_standard_answer`
- `import_runtime_output`
- `sync_langfuse_trace`
- `calculate_metrics`
- `export_result`

### 7.6 `operation_log.operation_type`

- `delete_record`
- `restore_record`
- `edit_field`
- `publish_set`
- `bind_task`
- `import_answer`
- `import_output`

## 8. 阶段字段约束

`dataset_record` 在不同阶段的字段要求不同，约束如下：

| 阶段 | `input_text` | `expected_output_text` | `output_text` | `trace_id` | `score_json` | 说明 |
| --- | --- | --- | --- | --- | --- | --- |
| 原始数据 | 可空 | 可空 | 可空 | 可空 | 可空 | 取决于导入映射结果 |
| 规范化数据 | 建议非空 | 可空 | 可空 | 可空 | 可空 | 至少保留后续生成评测问题所需字段 |
| 待规范评测集 | 必填 | 可空 | 可空 | 可空 | 可空 | 人工审查前的问题集合 |
| 规范化评测集 | 必填 | 可空 | 可空 | 可空 | 可空 | 可打标签、筛选、指定任务 |
| 标准评测集 | 必填 | 必填 | 为空 | 可空 | 可空 | 适用于非端到端任务 |
| 完备评测集（一般任务） | 必填 | 必填 | 必填 | 可空 | 可空 | 用于意图识别、实体提取、Text2SQL、工具调用 |
| 完备评测集（端到端） | 建议非空 | 可空 | 建议非空 | 必填 | 必填 | 用户填写 `trace_id` 后由系统从 Langfuse 直接同步 |

## 9. 任务分支规则

### 9.1 意图识别

- 输入：规范化评测集
- 标准答案来源：外部文件导入并按 `input` 对齐
- 运行结果来源：外部文件导入
- 输出：意图识别标准评测集、意图识别完备评测集、指标结果

### 9.2 实体提取

- 输入：规范化评测集
- 标准答案来源：外部文件导入并按 `input` 对齐
- 运行结果来源：外部文件导入
- 输出：实体提取标准评测集、实体提取完备评测集、指标结果

### 9.3 Text2SQL

- 输入：规范化评测集
- 标准答案来源：外部文件导入并按 `input` 对齐
- 运行结果来源：外部文件导入
- 输出：Text2SQL标准评测集、Text2SQL完备评测集、指标结果

### 9.4 端到端

- 输入：规范化评测集
- 用户操作：只填写 `trace_id`
- 系统动作：从 Langfuse 读取 trace 和 score
- 入库列要求：按 `D:\Codex_Project\AgentBench\Scripts\端到端\验收\combine\combine_验收50.csv` 的列结构存储
- 当前列结构：`id`、`projectId`、`timestamp`、`input`、`output`、`端到端验收-准确率`、`端到端验收-准确率-理由`
- 输出：端到端完备评测集、指标结果

建议映射方式：

- `external_record_id` <- `id`
- `project_id` <- `projectId`
- `event_time` <- `timestamp`
- `input_text` <- `input`
- `output_text` <- `output`
- `score_json` <- `{ "accuracy": "...", "reason": "..." }`
- `extra_payload_json` <- 原始端到端列的补充结构

### 9.5 工具调用

- 当前为预留链路
- 后续支持从 trace 中抽取工具路径并构造工具调用标准评测集

## 10. 可追溯要求

系统至少要满足以下追溯能力：

### 10.1 数据集级追溯

能够回答：

- 某份规范化数据来自哪份原始数据
- 某份待规范评测集来自哪份规范化数据
- 某份规范化评测集来自哪份待规范评测集
- 某份标准评测集来自哪份规范化评测集
- 某份完备评测集来自哪份标准评测集，或来自哪份规范化评测集

### 10.2 记录级追溯

能够回答：

- 某条规范化数据由哪条原始数据清洗而来
- 某条待规范评测记录由哪条规范化数据生成
- 某条规范化评测记录由哪条待规范评测记录审查而来
- 某条标准评测记录由哪条规范化评测记录加标准答案得到
- 某条完备评测记录由哪条标准评测记录补充输出得到
- 某条端到端完备评测记录对应哪个 `trace_id`

### 10.3 人工操作追溯

能够回答：

- 谁删除了某条记录
- 谁撤销了删除
- 谁修改了哪个字段
- 谁发布了规范化评测集
- 谁将某份规范化评测集绑定到了哪个任务

## 11. 推荐索引

为支持查询、筛选和追溯，建议建立以下索引：

- `dataset_set(stage_type, task_type, created_at)`
- `dataset_record(set_id, is_deleted)`
- `dataset_record(trace_id)`
- `dataset_record(source_record_key)`
- `dataset_relation(parent_set_id, child_set_id)`
- `record_relation(parent_record_id, child_record_id)`
- `task_binding(normalized_eval_set_id, task_type)`
- `process_job(job_type, task_type, created_at)`
- `metric_result(task_type, complete_set_id, metric_name)`

## 12. 本版结论

当前项目最适合的实现方式不是“复杂版本控制”，而是：

- 用 `dataset_set` 和 `dataset_record` 统一承载六种数据状态
- 用 `dataset_relation` 和 `record_relation` 做上下游追溯
- 用 `task_binding` 表示规范化评测集到任务的分叉点
- 用 `process_job`、`operation_log`、`metric_result` 记录处理过程、人工操作和指标结果

这套结构足以支撑当前 `project-prd-v3.md` 中的主链路，并且比旧版 `dataset_version/sample_revision` 方案更贴近当前业务。
