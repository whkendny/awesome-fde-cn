# 中文 FDE 学习资料仓库

> 基于 [pierpaolo28/Awesome-FDE-Roadmap](https://github.com/pierpaolo28/Awesome-FDE-Roadmap) 的框架中文化改编。框架结构、学习路径沿用原作，资料全部替换/补充为**中文生态 + 经检索核验**的权威资源，并在每个模块标注了「必学 / 建议学 / 可选」优先级。
>
> FDE（Forward Deployed Engineer，前沿/前线部署工程师）是「软件工程师 + AI/数据架构师 + 战略顾问」三合一角色：驻客户现场，把通用产品对接到客户「老旧、混乱、离线」的真实系统，对业务结果负责。角色源自 Palantir 的 Dev vs Delta，被 OpenAI、Scale AI、Google 沿用。

---

## 目录

1. [FDE 角色认知与使命](#一fde-角色认知与使命)
2. [三阶段主课程（Master Curriculum）](#二三阶段主课程master-curriculum)
   - Phase 1 数据工程
   - Phase 2 云架构与基础设施
   - Phase 3 咨询思维
3. [AI 应用技术手册（Applied AI Playbook）](#三ai-应用技术手册applied-ai-playbook)
   - 多智能体编排 / LLM 系统评测 / 企业级 RAG
4. [私有化与离线/边缘部署](#四私有化与离线边缘部署air-gapped--edge)
5. [软技能与咨询策略（Soft Stack）](#五软技能与咨询策略soft-stack)
6. [面试黑皮书（Interview Blackbook）](#六面试黑皮书interview-blackbook)
7. [交付物模板（Artifact Templates）](#七交付物模板artifact-templates)
8. [综合书单（Reading List）](#八综合书单reading-list)
9. [术语表（Glossary）](#九术语表glossary)

---

## 一、FDE 角色认知与使命

**先搞清楚 FDE 是什么、和 SWE/售前/PM 的区别，别被 title 迷惑。**

| 维度 | 软件工程师（SWE） | 前沿部署工程师（FDE） |
| :--- | :--- | :--- |
| 用户 | 数百万匿名用户 | 高风险利益相关者（CTO、CEO、将军） |
| 环境 | 受控统一云 | 敌对、遗留、离线或混合基础设施 |
| 目标 | 规模化与稳定 | 价值交付速度与问题解决 |
| 代码比例 | 90% 功能开发 | 50% 集成胶水 + 50% 战略 |

### 📚 资源（优先级：必学）

| 资源 | 类型 | 说明 |
| :--- | :--- | :--- |
| [xdash/FDE-the-Guidance-Book-of-Forward-Deployed-Engineer](https://github.com/xdash/FDE-the-Guidance-Book-of-Forward-Deployed-Engineer) ⭐5.9k | GitHub 中文 | **中文首选**。FDE 从零入门指南，基于范冰《增长黑客》原书框架 |
| [pierpaolo28/Awesome-FDE-Roadmap](https://github.com/pierpaolo28/Awesome-FDE-Roadmap) ⭐1.7k | GitHub 英文 | 本仓库框架源，三阶段路线 + AI 应用手册 |
| [VanGong1999/FDE](https://github.com/VanGong1999/FDE) ⭐541 | GitHub 中文 | **中文知识库**：AI 落地、RAG、Agent、Ontology、vLLM/SGLang、面试、交付模板 |
| [RichardXu001/the-fde-handbook](https://github.com/RichardXu001/the-fde-handbook) ⭐139 | GitHub 中文 | 《FDE：企业 AI 落地实战手册》开源手册 |
| [FDE Atlas（fde.beauty）](https://fde.beauty/zh/) | 中文网站 | 中文 FDE 学习站：90 天路线、入门指南、面试拆解 |
| [可信金科《FDE 能力要求与招聘》](https://www.kexinjinke.com/insights/fde-skills-and-hiring) | 中文文章 | 技术/业务/沟通三组能力的「证据法」 |
| [Palantir: Dev vs. Delta](https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87) | 英文博客 | FDE 角色「起源故事」，必读 |

---

## 二、三阶段主课程（Master Curriculum）

### Phase 1：数据工程（地基）

*FDE 的活儿常从「数据审计」开始。搞不定客户 20 年前的表结构，就没法往上盖楼。*

- **高级 SQL 与查询调优**：窗口函数、递归 CTE、EXPLAIN 执行计划
- **面向现实的数据建模**：星型模型 vs 大宽表（OBT）
- **Medallion 架构**：Bronze（原始）→ Silver（清洗）→ Gold（业务聚合）
- **分布式计算**：Spark/Ray 分区、数据倾斜、OOM 排查
- **数据质量与可观测**：数据「熔断器」——上游坏了要在 CEO 看到坏看板之前告警

| 资源 | 类型 | 优先级 |
| :--- | :--- | :--- |
| [《数据密集型应用系统设计》（DDIA 中文版）](https://book.douban.com/subject/30329536/) | 书 | 必学（数据系统「圣经」） |
| [《SQL 必知必会》](https://book.douban.com/subject/35167240/) | 书 | 必学（入门） |
| [《高性能 MySQL》](https://book.douban.com/subject/36454198/) | 书 | 建议学（进阶优化） |
| [SQLBolt](https://sqlbolt.com/) | 交互式网站 | 必学（免费练手，英文但极简） |
| [SQLZoo](https://sqlzoo.net/) | 交互式网站 | 建议学 |
| [LeetCode 数据库题库](https://leetcode.cn/problemset/database/) | 题库 | 建议学（面试刷题） |
| [鱼皮 SQL 学习路线（liyupi/codefather）](https://github.com/liyupi/codefather) | GitHub 中文 | 建议学（零基础到精通一条龙） |
| [DataCamp 数据工程中文指南](https://www.datacamp.com/zh/blog/how-to-learn-data-engineering) | 中文文章 | 建议学（12 个月路线） |
| [dbt Fundamentals](https://courses.getdbt.com/courses/fundamentals) | 官方课程 | 可选（分析工程标准） |
| [DuckDB 官方文档](https://duckdb.org/docs/) | 官方文档 | 建议学（本地分析客户 CSV/Parquet 利器） |

### Phase 2：云架构与基础设施（载具）

*FDE 常被「空降」进复杂云环境，要会用 Terraform 把整套环境在几分钟内拉起。*

- **网络与安全**：VPC、共享 VPC、Cloud VPN/Interconnect、零信任（IAP）
- **Kubernetes**：GKE/ACK/TKE、Workload Identity、私有集群
- **数据架构**：BigQuery（分区/聚簇）、Serverless 管道、消息队列
- **数据防泄漏**：VPC Service Controls / 安全组边界
- **IaC**：Terraform 一键拉起集群 + 数据集 + 权限

| 资源 | 类型 | 优先级 |
| :--- | :--- | :--- |
| [baixianger/iac-k8s-tutorial-cn](https://github.com/baixianger/iac-k8s-tutorial-cn) | GitHub 中文 | 必学（**中文零基础** Terraform + K8s 章节式教学，GKE/Hetzner 真实部署） |
| [Kubernetes 官方中文文档](https://kubernetes.io/zh-cn/docs/) | 官方文档 | 必学 |
| [Terraform 官方文档](https://developer.hashicorp.com/terraform/docs) | 官方文档 | 必学（日常驻扎地） |
| [阿里云 Terraform 建 K8s 教程](https://www.alibabacloud.com/help/zh/terraform/practice-tutorial) | 中文教程 | 建议学（国内云实操） |
| [腾讯云 Terraform 入门](https://cloud.tencent.com.cn/developer/article/1856932) | 中文文章 | 建议学 |
| [Google SRE Workbook（中文《SRE：Google 运维解密》）](https://book.douban.com/subject/26875216/) | 书 | 建议学（监控/故障响应章节） |
| [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework) | 官方文档 | 可选（架构方法论） |

### Phase 3：咨询思维（FDE 的「Forward」所在）

*FDE 是「技术外交官」。先解决人的问题，技术方案才能落地。*

- **结构化拆解（MECE）**：互斥且穷尽地把「AI 战略」拆成不重叠的小任务
- **金字塔原理**：结论先行（BLUF），高管要的是「So What」而非「How」
- **80/20 价值聚焦**：识别解决 80% 痛点的 20% 功能，避免「镀金」
- **发现式提问**：连问五个「为什么」找到业务根因
- **需求翻译**：把 CEO 的「我要更高效」翻译成具体工单

| 资源 | 类型 | 优先级 |
| :--- | :--- | :--- |
| [《金字塔原理》芭芭拉·明托](https://book.douban.com/subject/1020644/) | 书 | 必学（高管沟通黄金标准） |
| [《麦肯锡方法》（The McKinsey Way）](https://book.douban.com/subject/1003729/) | 书 | 建议学（顾问话术） |
| [《信任顾问》（The Trusted Advisor）](https://book.douban.com/subject/21325284/) | 书 | 建议学（从「供应商」到「伙伴」） |
| [MECE 原则（维基百科）](https://zh.wikipedia.org/wiki/MECE%E5%8E%9F%E5%88%99) | 百科 | 必学（概念） |
| [五个为什么（维基百科）](https://zh.wikipedia.org/wiki/%E4%BA%94%E4%B8%AA%E4%B8%BA%E4%BB%80%E4%B9%88) | 百科 | 建议学（根因分析） |

---

## 三、AI 应用技术手册（Applied AI Playbook）

*FDE 是「最前沿研究」和「生产级部署」之间的桥。以下架构必须吃透。*

### 多智能体编排（Multi-Agent Orchestration）

| 资源 | 类型 | 优先级 |
| :--- | :--- | :--- |
| [langgenius/dify](https://github.com/langgenius/dify) ⭐163k | 开源平台 | **必学**。国内最主流 LLM 应用编排平台，Workflow/Agent/RAG 一体化，支持私有化 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) ⭐151k | 框架 | 建议学（Agent 工程平台，生态最全） |
| [run-llama/llama_index](https://github.com/run-llama/llama_index) ⭐53k | 框架 | 建议学（文档处理与数据层） |
| [Google ADK（Agent Development Kit）](https://github.com/google/adk-docs) | 框架 | 可选（代码优先多智能体，原作推荐） |
| [leslie89757/langgraph-tutorials](https://github.com/leslie89757/langgraph-tutorials) ⭐44 | GitHub 中文 | 建议学（**中文 LangGraph 教程**，Jupyter Notebook 全覆盖） |

### LLM 系统评测（The Success Key）

*FDE 不靠「感觉」测 Agent，用「双环评测」向客户证明可靠性。*

- **内环（开发期）**：Golden Dataset + 工具轨迹评分（tool_trajectory_avg_score）
- **外环（生产期）**：成对评测（Model-as-a-Judge）、RAG 三元组（Groundedness/Fulfillment/Coherence）

| 资源 | 类型 | 优先级 |
| :--- | :--- | :--- |
| [ragas（RAGAS）](https://github.com/explodinggradients/ragas) | 开源框架 | 必学（RAG 评测事实标准） |
| [LangSmith](https://www.langchain.com/langsmith) | 平台 | 建议学（链路追踪 + 评测） |
| [Anthropic: Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | 英文文章 | 必学（生产 AI 的评测心智） |

### 企业级 RAG 蓝图

1. **解析**：LlamaParse / MinerU（复杂 PDF、表格）
2. **召回**：混合检索（向量 + BM25 + RRF 融合）+ 重排
3. **向量存储**：Milvus / Qdrant / FAISS / PGVector
4. **防幻觉**：强约束提示词 + 引用溯源 + 拒答阈值

| 资源 | 类型 | 优先级 |
| :--- | :--- | :--- |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) ⭐95.6k | 开源引擎 | **必学**。深度文档理解 + agent-native RAG，中文生态标杆 |
| [chatchat-space/Langchain-Chatchat](https://github.com/chatchat-space/Langchain-Chatchat) ⭐38.7k | 开源项目 | 建议学（中文 RAG+Agent 应用，本地知识库问答） |
| [labring/FastGPT](https://github.com/labring/FastGPT) ⭐30.2k | 开源平台 | 建议学（知识库 + 可视化工作流） |
| [netease-youdao/QAnything](https://github.com/netease-youdao/QAnything) ⭐14.2k | 开源项目 | 可选（有道开源知识库问答） |
| [liguodongiot/llm-action](https://github.com/liguodongiot/llm-action) ⭐25.3k | GitHub 中文 | **必学**（中文大模型工程化 + 落地实战全景） |
| [Pinecone RAG 学习中心](https://www.pinecone.io/learn/series/rag/) | 网站 | 建议学（端到端 RAG 教育最佳） |

---

## 四、私有化与离线/边缘部署（Air-Gapped & Edge）

*最难 FDE 活在没网的地方：内网、SCIF、离线工厂。这里标准云打法全废，你要「交付平台」而非「指向平台」。*

- **合规基石**：等保 2.0 / 分级保护、ATO（运行授权）、数据出境与安全边界
- **离线权重与镜像**：权重走加密介质 + SHA-256 校验 + safetensors（不用 pickle）；内网 PyPI/npm/APT 镜像
- **加固容器**：Harbor 私有仓库 + Cosign 签名 + distroless 底座
- **边缘运行时**：K3s / MicroK8s + Ollama / vLLM / llama.cpp 本地推理
- **离线特有故障**：时钟漂移（NTP）、证书轮换、First Boot

| 资源 | 类型 | 优先级 |
| :--- | :--- | :--- |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) ⭐99k | 推理引擎 | 必学（生产级私有化部署事实标准） |
| [ollama/ollama](https://github.com/ollama/ollama) ⭐190k | 推理工具 | 必学（本地单机跑模型零门槛） |
| [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) ⭐139k | 推理框架 | 建议学（CPU/单卡量化推理） |
| [xorbitsai/inference（Xinference）](https://github.com/xorbitsai/inference) ⭐9.7k | 推理平台 | 建议学（多引擎异构部署，OpenAI 兼容 API） |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) ⭐161k | 前端界面 | 可选（私有化对话界面） |
| [AiHubCN/Awesome-Chinese-LLM](https://github.com/AiHubCN/Awesome-Chinese-LLM) ⭐22.8k | GitHub 中文 | 建议学（**可私有化部署的中文开源模型汇总**） |
| [qshine/llm-lora-tutorial](https://github.com/qshine/llm-lora-tutorial) ⭐29 | GitHub 中文 | 建议学（**QLoRA 微调 + vLLM 部署中文实操手册**） |
| [K3s 离线安装指南](https://docs.k3s.io/zh/installation/airgap) | 官方文档 | 可选（无包仓库起 K8s） |

---

## 五、软技能与咨询策略（Soft Stack）

*FDE 是「技术外交官」。进不了会议室，代码就到不了生产。*

### 诊断心态（The Three Whys）

1. **系统的真相在哪？**（如果真相是某人桌面的 Excel，项目已经危险）
2. **不做的代价是什么？**（定义优先级）
3. **「Day 2」长什么样？**（FDE 走后谁来维护？没人接盘项目必死）

### 交付物与红旗

- **SOW（工作说明书）**：防范围蔓延的盾牌
- **MVA（最小可行架构）**：30 天内证明价值的最简方案
- **技术 Demo**：不是功能导览，而是「价值叙事」
- 🚩 红旗：**「数据两周内就绪」（永远不会）** / **「我们不需要 PM」（项目会失焦）** / **「先跑本地吧」（暗示对云的不信任会阻塞后续）**

| 资源 | 类型 | 优先级 |
| :--- | :--- | :--- |
| [腾讯云《FDE 自主学习路线图》](https://cloud.tencent.com/developer/article/2783669) | 中文文章 | 建议学（问题定义、砍需求、复盘模板、六问自评表） |
| [FDE Atlas《90 天五阶段路线》](https://fde.beauty/zh/articles/27100) | 中文文章 | 建议学（概念→RAG→Agent→模拟部署→产品化） |
| [YesApi Pro《FDE 学习资源与成长路线图 2026》](https://pro.yesapi.cn/guides/fde-learning-roadmap-2026.html) | 中文文章 | 建议学（六个月最小路径） |
| [《好战略，坏战略》](https://book.douban.com/subject/25724692/) | 书 | 可选（识别问题「症结」） |
| [Architecture Decision Records（ADR）](https://github.com/joelparkerhenderson/architecture-decision-record) | GitHub | 建议学（记录「为什么」做某设计决策） |

---

## 六、面试黑皮书（Interview Blackbook）

*Palantir / OpenAI / Scale AI 的 FDE 面试不考刷题，考你的「Delta」——把产品和使命之间的鸿沟填平。*

### C.A.S.E. 框架（拿到案例先别写代码）

1. **Clarify**：问清数据量、安全（PII/PHI）、「完成」的定义
2. **Architect**：设计从源系统到用户 UI 的数据流
3. **Solve（Delta）**：找出产品开箱即用「做不到」的部分，写胶水代码
4. **Evaluate**：怎么证明 AI 没幻觉？怎么监控？

### ⚠️ 关键洞察（2026）

- 面试共五轮（动机 → take-home → 技术深潜 → **客户案例** → 行为面）
- **客户案例轮权重约 30%、通过率仅约 40%**，却是最少人准备的轮次
- 技术轮高频考点：**evals（评测）、RAG guardrails、微调 vs 提示词 vs RAG 的取舍、token 成本预算**
- 建议：围绕**一个端到端项目 + 评测集**准备，别刷 LeetCode

| 资源 | 类型 | 优先级 |
| :--- | :--- | :--- |
| [FDE Atlas《2026 FDE 面试五轮全拆解》](https://fde.beauty/articles/7424) | 中文文章 | 必学（含每轮真题 + 评分点） |
| [TopTechTransition FDE 面试真题库](https://experiences.toptechtransition.com/role/forward-deployed-engineer) | 英文网站 | 建议学（15 家公司 30 场真实面试原题 + 答案） |
| [今日头条《如何正确面试一个 FDE》](https://www.toutiao.com/a7677391562958963238) | 中文文章 | 建议学（4-6 轮结构 + 挂人点） |
| [Liyuk/Interview-Book](https://github.com/Liyuk/Interview-Book) ⭐440 | GitHub | 建议学（9 个可运行 TS Lab + 10 个系统设计） |
| [calmrocks/ai-engineer-notebooks](https://github.com/calmrocks/ai-engineer-notebooks) ⭐788 | GitHub | 必学（免框架 Colab：evals/MCP/guardrails 面试必考点，免费 Groq API 可跑） |
| [AIR-hl/llm-interview-code](https://github.com/AIR-hl/llm-interview-code) ⭐660 | GitHub 中文 | 可选（LLM 面试手撕合集） |

---

## 七、交付物模板（Artifact Templates）

*以下模板直接复制即用，覆盖 FDE 最常用的交付文档。*

| 模板 | 用途 | 关键要素 |
| :--- | :--- | :--- |
| SOW（工作说明书） | 防范围蔓延 | 交付边界、验收标准、明确「职责到此为止」 |
| 技术 PRD（产品需求文档） | 需求翻译 | 背景 / 目标 / 非目标 / 验收指标 |
| MVA（最小可行架构） | 30 天验证价值 | 最简组件（如 Cloud Run + BigQuery） |
| ADR（架构决策记录） | 记录「为什么」 | 背景 / 决策 / 后果 / 备选方案 |
| 评测方案（Eval Plan） | 证明不幻觉 | Golden 数据集、指标、回归基线、拒答阈值 |

> 具体模板骨架见 [FDE Atlas 交付物模板](https://fde.beauty/zh/) 与 [VanGong1999/FDE](https://github.com/VanGong1999/FDE)（含可复用交付模板）。

---

## 八、综合书单（Reading List）

### 数据与工程
- 《数据密集型应用系统设计》（DDIA）— 数据系统圣经
- 《SQL 必知必会》 / 《高性能 MySQL》 — 数据库底座
- 《SRE：Google 运维解密》 — 监控/故障响应

### AI 工程
- Chip Huyen《AI Engineering》（O'Reilly）— 从 SWE 到生产 AI 工程师
- [mlabonne/llm-course](https://github.com/mlabonne/llm-course) ⭐85.8k（有中文翻译版 [friendmine/llm-course-chn](https://github.com/friendmine/llm-course-chn)）

### 咨询与战略
- 《金字塔原理》 / 《麦肯锡方法》 / 《信任顾问》 / 《好战略，坏战略》
- 范冰《增长黑客》— xdash FDE 指南的原书框架

---

## 九、术语表（Glossary）

完整中英对照术语表见 **[GLOSSARY.md](GLOSSARY.md)**。核心术语速览：

| 术语 | 中文 | 说明 |
| :--- | :--- | :--- |
| FDE | 前沿/前线部署工程师 | 驻场交付复合角色 |
| Delta | 差值/鸿沟 | 产品开箱即用 vs 客户所需之间的桥 |
| RAG | 检索增强生成 | 外挂知识库降低幻觉 |
| Evals | 评测 | 证明 AI 可靠性的体系 |
| MECE | 互斥穷尽 | 结构化拆解原则 |
| BLUF | 结论先行 | Bottom Line Up Front |
| Air-Gapped | 离线/物理隔离 | 无外网部署环境 |
| SOW / MVA | 工作说明书 / 最小可行架构 | 交付物 |

---

## 附：学习路线建议

### 快速入门（30 天）
1. 读 xdash 中文指南 + FDE Atlas 入门指南，建立角色认知
2. 用 `ai-engineer-notebooks` 跑通 evals/MCP/RAG 三个 Lab
3. 用 Dify 搭一个「权限感知知识库问答」原型

### 系统进阶（90 天）
- **第 1-4 周**：Phase 1 数据工程（SQL + 建模 + DuckDB）
- **第 5-8 周**：RAG 企业级实战（RAGFlow + 混合检索 + RAGAS 评测）
- **第 9-12 周**：Agent + 私有化（vLLM/Ollama + Dify 私有化部署 + 模拟客户交付）

### 面试冲刺
- 围绕**一个端到端项目**（带评测集）打磨叙事，重点练客户案例拆解（C.A.S.E. 框架）

---

## 声明

- 本仓库框架结构参考 [pierpaolo28/Awesome-FDE-Roadmap](https://github.com/pierpaolo28/Awesome-FDE-Roadmap)（按其开源许可），内容为中文生态资料的独立整理。
- 所有 GitHub star 数均为 2026-12-18 检索时的实时数据，随社区变化浮动，以官方为准。
- 检索通道：GitHub Search API（gh CLI）+ GitHub Trending + 全网网页搜索。
