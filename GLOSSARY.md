# FDE 中英术语表（Glossary）

> 按模块归类，方便查阅。术语首次出现时建议标注英文，便于与客户/海外团队对齐。

## 一、角色与交付

| 英文 | 中文 | 说明 |
| :--- | :--- | :--- |
| FDE（Forward Deployed Engineer） | 前沿/前线部署工程师 | 驻客户现场，连接产品与业务的三合一角色 |
| SWE（Software Engineer） | 软件工程师 | 面向规模化与稳定性的常规研发角色 |
| SE（Solutions Engineer） | 解决方案工程师 | 偏售前，与 FDE 常被混淆 |
| Delta | 差值/鸿沟 | 产品「开箱即用」与客户「真实所需」之间的桥 |
| The Champion | 内部拥护者 | 客户侧为项目背书、推动落地的关键人 |
| The Blocker | 阻碍者 | 最可能叫停项目的部门（通常是 IT 或法务） |
| POC（Proof of Concept） | 概念验证 | 快速证明可行性，允许硬编码 |
| SOW（Statement of Work） | 工作说明书 | 定义交付边界、防范围蔓延 |
| MVA（Minimum Viable Architecture） | 最小可行架构 | 30 天内证明价值的最简方案 |
| UAT（User Acceptance Testing） | 用户验收测试 | 上线前用户侧确认 |
| Day 2 Operations | 第 2 天运维 | 上线后的持续维护与监控（Day 1 是上线本身） |

## 二、数据工程

| 英文 | 中文 | 说明 |
| :--- | :--- | :--- |
| ETL / ELT | 抽取-转换-加载 | 数据管道范式 |
| Data Modeling | 数据建模 | 设计表结构表达业务关系 |
| Star Schema | 星型模型 | 事实表 + 维度表的经典数仓建模 |
| OBT（One Big Table） | 大宽表 | 牺牲规范化换取查询性能 |
| Medallion Architecture | 勋章架构 | Bronze（原始）→ Silver（清洗）→ Gold（聚合） |
| Window Function | 窗口函数 | `ROW_NUMBER()` / `LAG()` 等高级 SQL |
| CTE（Common Table Expression） | 公用表表达式 | `WITH` 子句，递归 CTE 可处理树形数据 |
| Data Skew | 数据倾斜 | 分布式计算中分区不均导致的性能/内存问题 |
| OOM（Out of Memory） | 内存溢出 | 处理超内存数据集时的常见故障 |
| dbt | data build tool | 分析工程/数据转换标准工具 |
| DuckDB | — | 本地进程内分析型数据库，处理客户 CSV/Parquet 利器 |

## 三、云架构与基础设施

| 英文 | 中文 | 说明 |
| :--- | :--- | :--- |
| IaC（Infrastructure as Code） | 基础设施即代码 | 用 Terraform 等声明式拉起资源 |
| VPC | 虚拟私有云 | 逻辑隔离的网络 |
| Shared VPC | 共享 VPC | 多团队共用单一网络 |
| IAP（Identity-Aware Proxy） | 身份感知代理 | 无 VPN 即可访问内网应用 |
| GKE / ACK / TKE | 托管 Kubernetes | 各云厂商的 K8s 服务 |
| Workload Identity | 工作负载身份 | 让 K8s 服务账号映射云 IAM，免管 JSON 密钥 |
| VPC Service Controls | VPC 服务控制 | 圈定安全边界防数据外泄 |
| DLP（Data Loss Prevention） | 数据防泄漏 | 脱敏 PII/敏感信息 |
| Zero-Trust | 零信任 | 不信任任何网络位置，逐请求鉴权 |

## 四、AI 应用工程

| 英文 | 中文 | 说明 |
| :--- | :--- | :--- |
| LLM（Large Language Model） | 大语言模型 | 基础模型（GPT/Qwen/DeepSeek/Llama 等） |
| RAG（Retrieval-Augmented Generation） | 检索增强生成 | 外挂知识库，降低幻觉 |
| Chunking | 分块/切分 | 把文档切成可检索片段 |
| Embedding | 向量化/嵌入 | 把文本转成向量表征 |
| Vector DB | 向量数据库 | Milvus/Qdrant/FAISS/PGVector |
| Hybrid Search | 混合检索 | 向量 + BM25 关键词 + RRF 融合 |
| Rerank | 重排 | 对召回结果二次精排 |
| Groundedness | 基于事实/有据性 | 回答是否严格依据检索上下文 |
| Hallucination | 幻觉 | 模型编造不存在的事实 |
| Evals（Evaluation） | 评测 | 用 Golden 数据集 + 指标证明可靠性 |
| LLM-as-a-Judge | 大模型作评委 | 用更强模型给输出打分 |
| RAGAS | — | RAG 评测开源框架 |
| Guardrails | 护栏 | 输入/输出侧的安全与规则约束 |
| Structured Output | 结构化输出 | JSON Schema 约束模型输出格式 |

## 五、Agent 与工具调用

| 英文 | 中文 | 说明 |
| :--- | :--- | :--- |
| Agent | 智能体 | 能自主规划、调用工具完成任务的 LLM 应用 |
| Multi-Agent | 多智能体 | 多个 Agent 分层协作 |
| Function Call / Tool Call | 函数调用/工具调用 | 模型按 Schema 调用外部工具 |
| Tool Schema | 工具 Schema | JSON Schema 描述工具入参，是「给模型看的说明书」 |
| ReAct | 推理-行动循环 | Reason + Act 交替的经典范式 |
| MCP（Model Context Protocol） | 模型上下文协议 | 标准化的工具/资源接入协议 |
| A2A（Agent2Agent） | 智能体互联协议 | Agent 间通信的开放标准 |
| ADK（Agent Development Kit） | 智能体开发套件 | Google 开源代码优先多智能体框架 |
| Workflow | 工作流 | 确定性强、可编排的固定流程 |
| Orchestration | 编排 | 组合工具/Agent 的调度层 |

## 六、推理与部署

| 英文 | 中文 | 说明 |
| :--- | :--- | :--- |
| vLLM | — | 高吞吐、省显存的 LLM 推理服务引擎 |
| Ollama | — | 本地单机跑模型的零门槛工具 |
| llama.cpp | — | C/C++ 量化推理框架 |
| Xinference | — | 多引擎异构部署推理平台 |
| Quantization | 量化 | 降精度省显存（GGUF/AWQ/GPTQ） |
| LoRA / QLoRA | 低秩适配 | 参数高效微调方法 |
| Fine-tuning | 微调 | 在基座模型上继续训练 |
| Safetensors | 安全张量格式 | 替代 pickle，避免反序列化 RCE |
| KV Cache | 键值缓存 | 加速推理的注意力缓存 |

## 七、私有化与合规

| 英文 | 中文 | 说明 |
| :--- | :--- | :--- |
| Air-Gapped | 离线/物理隔离 | 无外网的内网或涉密环境 |
| ATO（Authority to Operate） | 运行授权 | 政府系统的上线批准（国外）；国内对应等保 |
| 等保 2.0 | 网络安全等级保护 | 国内合规基准 |
| IL2/IL4/IL5/IL6 | 影响级别 | 美 DoD 数据敏感度分级 |
| FedRAMP | 联邦风险授权管理 | 美国联邦云安全认证 |
| STIG | 安全技术实施指南 | 逐行加固清单 |
| Data Diode | 单向数据二极管 | 物理上只允许数据单向流动 |
| CDS（Cross-Domain Solution） | 跨域解决方案 | 不同密级间的受控数据交换 |
| Mirror | 镜像源 | 内网 PyPI/npm/APT 离线源 |
| CVE | 通用漏洞披露 | 漏洞编号 |

## 八、咨询与沟通

| 英文 | 中文 | 说明 |
| :--- | :--- | :--- |
| MECE | 互斥穷尽 | 拆解不重叠、不遗漏 |
| BLUF（Bottom Line Up Front） | 结论先行 | 先给结论再给支撑 |
| Pyramid Principle | 金字塔原理 | 明托的高管沟通方法 |
| 5 Whys | 五个为什么 | 连问五层找根因 |
| 80/20 Rule | 二八法则 | 20% 功能解决 80% 痛点 |
| Gold-Plating | 镀金 | 做没人要的过度复杂功能 |
| Scope Creep | 范围蔓延 | 需求边界被不断突破 |
| ADR（Architecture Decision Record） | 架构决策记录 | 记录设计「为什么」 |
| Stakeholder | 利益相关方 | 影响或被影响的人 |

## 九、评测与监控指标

| 英文 | 中文 | 说明 |
| :--- | :--- | :--- |
| Faithfulness | 忠实度 | 回答与上下文的忠实程度 |
| Answer Relevancy | 回答相关性 | 回答是否切题 |
| Context Precision/Recall | 上下文精确率/召回率 | 检索片段的质量 |
| Tool Trajectory Score | 工具轨迹评分 | Agent 是否用了正确的工具 |
| Prediction Drift | 预测漂移 | 生产数据分布变化导致模型退化 |
| Latency | 时延 | 首 token 时延（TTFT）/总时延 |
| Throughput | 吞吐 | 单位时间处理量 |
| ROUGE / BLEU | — | 文本相似度自动指标 |
