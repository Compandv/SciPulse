# SciPulse Architecture

## 1. 目标

SciPulse 的架构目标不是做一个“单次调用大模型的 Demo”，而是做一个能够长期演进的科研工作流平台。

核心目标：

- 面向科研场景：围绕文献阅读、知识提取、写作、实验整理来设计
- 多 Agent 协同：支持角色化 Agent 分工、任务认领与结果汇总
- 工作区隔离：各 Agent 的中间产物、临时记忆和草稿互不污染
- 可追溯与可审计：回答、草稿、分析结果尽量带证据来源和执行链路
- 可扩展：支持模型替换、工具扩展、Skills 导入和新 Agent 接入
- 商用化预留：为权限、团队协作、日志监控、成本控制和部署留接口

## 2. 分阶段边界

虽然 SciPulse 的目标很大，但首期实现仍然聚焦在“科研阅读内核”。

- M1：文献导入、解析、分块、检索问答、摘要、多文献对比
- M2：多 Agent runtime、任务池、任务认领、工作区隔离
- M3：翻译、润色、Related Work、论文初稿与修订
- M4：表格提取、实验结果整理、轻量分析与图表说明
- M5：权限体系、观测、配置中心、API、团队协作与商业化能力

也就是说：**架构从一开始面向平台化设计，但实施顺序遵循 MVP 优先。**

## 3. 总体架构概览

```mermaid
flowchart LR
    UI[Web UI]
    API[API Service]
    ORCH[Orchestrator]
    TASK[Task Pool]
    REG[Agent Registry]
    WS[Workspace Manager]
    RET[Retrieval Engine]
    SKILL[Skill Loader]
    MODEL[LLM / Embedding Providers]
    DB[(PostgreSQL)]
    VDB[(Vector DB)]
    OBJ[(Object Storage)]
    OBS[Observability]

    UI --> API
    API --> ORCH
    API --> DB
    API --> OBJ
    ORCH --> TASK
    ORCH --> REG
    ORCH --> WS
    ORCH --> RET
    ORCH --> SKILL
    ORCH --> MODEL
    RET --> VDB
    RET --> DB
    RET --> OBJ
    SKILL --> MODEL
    WS --> DB
    ORCH --> OBS
    API --> OBS
```

## 4. 模块划分

| 模块          | 目录                       | 职责                                             |
| ------------- | -------------------------- | ------------------------------------------------ |
| Web UI        | `apps/web`               | 项目、论文库、任务面板、Agent 视图、工作区查看器 |
| API Service   | `apps/api`               | 提供鉴权、文件上传、任务触发、运行查询、导出接口 |
| Core          | `packages/core`          | 领域模型、通用类型、配置、共享业务规则           |
| Agent Runtime | `packages/agent-runtime` | Agent 注册、任务池、认领逻辑、状态机、工作区管理 |
| Retrieval     | `packages/retrieval`     | 论文解析、切块、向量索引、召回、引用定位         |
| Prompts       | `packages/prompts`       | 任务模板、角色提示词、输出约束                   |
| Skills        | `packages/skills`        | Skill 加载、校验、权限声明、执行适配             |
| Connectors    | `packages/connectors`    | 模型、向量库、对象存储、队列等外部适配           |
| UI Shared     | `packages/ui`            | 可复用的界面组件和展示逻辑                       |
| Evals         | `evals`                  | 评测集、任务样例、指标定义与基准结果             |

## 5. 多 Agent Runtime 设计

多 Agent runtime 是 SciPulse 的核心平台层，不建议简单理解为“多个 prompt 并行调用”。

### 5.1 关键组件

| 组件              | 作用                                                 |
| ----------------- | ---------------------------------------------------- |
| Agent Registry    | 保存每个 Agent 的身份、能力、权限、支持的任务类型    |
| Task Pool         | 存放待执行任务、任务依赖、优先级、超时与重试策略     |
| Claim Engine      | 根据任务类型、所需工具、Agent 负载、匹配规则完成认领 |
| Workspace Manager | 为每个 Agent 分配隔离工作区和可控共享边界            |
| Artifact Store    | 存储摘要、表格、草稿、日志、引用片段等中间产物       |
| Review Gate       | 支持高风险环节的人审、驳回、重新分派                 |
| Run Ledger        | 记录每次执行的输入、输出、模型、工具调用和错误       |

### 5.2 任务认领流程

1. 用户或系统创建一个高层任务，例如“比较 5 篇论文的方法差异”。
2. Orchestrator 将高层任务拆为若干子任务，例如导入、解析、阅读、对比、审阅。
3. 子任务进入 `Task Pool`，携带任务类型、优先级、依赖关系和输入材料。
4. `Claim Engine` 根据 Agent 能力声明和当前负载给出候选 Agent。
5. 候选 Agent 认领任务，进入执行状态。
6. 执行结果先写入私有工作区，经校验后再发布到共享产物池。
7. Orchestrator 汇总产物，并在必要时触发 Reviewer 或人工审批。

### 5.3 认领策略建议

任务认领至少参考以下维度：

- `capability_match`：Agent 是否支持该任务类型
- `tool_match`：Agent 是否具备执行所需工具权限
- `context_fit`：Agent 是否已持有相关上下文或项目记忆
- `load_score`：Agent 当前负载是否合适
- `priority_policy`：高优先级任务是否允许抢占
- `cost_policy`：是否优先使用低成本模型或已有缓存结果

首版可以从简单规则引擎开始，后续再演进到评分或策略学习。

## 6. 工作区隔离模型

SciPulse 的可维护性很大程度上取决于“信息边界”是否清晰。

| 层级                    | 可见范围            | 存放内容                                       |
| ----------------------- | ------------------- | ---------------------------------------------- |
| Agent Private Workspace | 当前 Agent 私有     | scratchpad、临时推理、未发布草稿、工具中间结果 |
| Task Workspace          | 当前任务链路可见    | 子任务输入输出、依赖关系、执行状态             |
| Shared Artifact Pool    | 同一项目 Agent 可见 | 已发布摘要、对比表、引用片段、术语表           |
| Project Memory          | 项目级共享          | 长期知识、项目规则、标签、用户偏好             |
| System Catalog          | 系统级              | Agent 定义、Skill 注册、模型配置、权限策略     |

### 6.1 隔离原则

- 私有工作区默认不可见
- 只有显式发布的产物可以共享
- 不同项目之间默认强隔离
- 高风险共享内容需要带版本、来源和发布者信息
- 删除或覆盖共享产物时要保留历史记录

## 7. 文献与知识流

首期最关键的数据链路是论文处理链路。

```mermaid
sequenceDiagram
    participant User
    participant API
    participant Librarian
    participant Retrieval
    participant VectorDB
    participant Reader

    User->>API: 上传 PDF / DOI / arXiv
    API->>Librarian: 创建导入任务
    Librarian->>Retrieval: 解析元数据与正文
    Retrieval->>Retrieval: 分块、抽取章节、构建引用锚点
    Retrieval->>VectorDB: 写入向量索引
    Reader->>Retrieval: 按问题召回片段
    Retrieval-->>Reader: 返回证据片段和引用信息
    Reader-->>API: 输出摘要 / 问答 / 对比结果
    API-->>User: 展示带引用结果
```

### 7.1 首期文献处理子模块

- Ingestion：接收 PDF、DOI、arXiv、BibTeX 等输入
- Metadata：标题、作者、年份、期刊、摘要、关键词提取与去重
- Parsing：OCR、正文提取、章节分割、参考文献区识别
- Chunking：按段落、章节、语义窗口切块
- Indexing：写入向量索引和结构化存储
- Citation Grounding：尽可能将回答绑定到具体片段或页码

## 8. Skill / 插件模型

Skill 是 SciPulse 的扩展单元，允许用户导入自己的领域能力。

一个 Skill 至少应声明：

- 名称、版本、作者、适用领域
- 输入输出契约
- 所需工具和权限
- 推荐由哪个 Agent 执行
- 触发条件和失败处理策略

示意配置：

```yaml
name: literature-review
version: 0.1.0
entry_agent: reader
permissions:
  - retrieval.read
  - artifact.write
inputs:
  - query
  - paper_ids
outputs:
  - comparison_table
  - summary
```

### 8.1 Skill 生命周期

1. 导入 Skill 包
2. 校验元数据与权限声明
3. 注册到 `Skill Registry`
4. 暴露给指定 Agent 或工作流
5. 执行时生成独立运行记录和输出产物

## 9. 核心数据模型

| 实体         | 说明                                 |
| ------------ | ------------------------------------ |
| Project      | 一个科研项目或主题空间               |
| Paper        | 单篇论文及其元数据                   |
| Chunk        | 检索最小单元，包含正文片段与引用锚点 |
| Citation     | 对某个回答或段落所依赖的证据引用     |
| AgentProfile | Agent 的角色、能力、权限、模型偏好   |
| Task         | 一个待执行或执行中的工作单元         |
| TaskRun      | 某次任务执行的实际记录               |
| Workspace    | Agent 或 Task 的隔离工作区           |
| Artifact     | 摘要、表格、草稿、日志等产物         |
| Skill        | 可导入或内置的扩展能力包             |
| ReviewRecord | 审核、驳回、人工修订或验收记录       |

## 10. 部署分层建议

### 10.1 开发阶段

适合先采用单机或轻量部署：

- `apps/api` 与 `apps/web` 本地运行
- PostgreSQL + Qdrant + 本地文件存储
- Redis 用于队列和缓存
- 单模型接入，优先打通功能闭环

### 10.2 平台阶段

当进入团队协作或商用验证时，再演进：

- 对象存储切换到 S3 / MinIO
- 增加鉴权、项目隔离、审计日志
- 引入可观测性平台，监控时延、成本、错误率
- 引入模型路由与成本策略
- 将长任务与同步 API 解耦

## 11. 目录与边界约定

- `apps/` 放用户可直接运行的应用
- `packages/` 放可复用的内部模块
- `docs/` 放架构、ADR 和功能规格
- `evals/` 放评测与基准，不混入业务逻辑
- `scripts/` 放初始化、迁移、开发辅助脚本

一个简单原则：**流程放在 runtime，能力放在 packages，产品入口放在 apps。**

## 12. 建议的近期落地顺序

建议按下面顺序推进，而不是同时铺开所有能力：

1. 定义 `Project / Paper / Chunk / Citation / Task` 数据模型
2. 搭建 `apps/api` 最小服务框架和配置加载
3. 实现文献导入与解析流水线
4. 实现最小 Retrieval 和带引用问答
5. 实现 Reader Agent 的摘要与对比能力
6. 再补 Task Pool、Claim Engine 和 Workspace Manager
7. 最后再扩 Writer、Analyst 和 Skill 导入能力

## 13. 当前未决问题

这些问题可以在后续 ADR 中逐步确定：

- PDF 解析优先选哪套方案，纯文本提取还是 OCR 优先
- 向量库首版选 `pgvector` 还是 `Qdrant`
- Skills 的执行是否需要更强的沙箱隔离
- 多 Agent 认领策略是规则优先还是评分优先
- 写作草稿如何做版本管理与差异对比
- 审计日志是否需要一开始就接入统一 trace 系统

## 14. 结论

SciPulse 的首版不需要一次性实现全部“理想型智能体能力”。

更合理的路径是：

- 先把科研阅读链路做扎实
- 再把多 Agent 协同做成稳定基础设施
- 最后在稳定底座上扩展写作、分析、插件和商用能力

这样既能保证项目早期可交付，也能让后续架构不至于推倒重来。
