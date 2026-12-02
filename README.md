# Bingo Jiang

### AI 应用 · Agent · AI Systems 工程师

**AI 应用 · Agent 系统 · LLM 推理基础设施 · 自动科研与自改进 · 开源实践**

## 关于我

从嵌入式软件到 LLM 平台工程，我关注如何把模型能力转化为**可控、可观测、可评测**的真实业务系统。当前重心：Agent 系统与执行运行时、LLM 推理基础设施（vLLM / MLX），以及 harness 级递归自改进（RSI）的机制级复现与评测。持续探索模型服务、知识检索、智能体工作流、自动化与面向开发者的产品体验。

## 当前开放

正在寻找 AI 原生产品的技术合作与技术合伙（Agent 方向优先）；AI 获客、出海电商、实体产业 AI 等方向的项目均可交流，可通过 GitHub 主页联系。

## 当前聚焦

| 方向 | 工程关键词 |
| --- | --- |
| LLM 推理与服务 | OpenAI 兼容接口、流式服务、模型生命周期、运行时路由、模型评测 |
| Agent 工作流 | 受控工具调用、异步任务、执行节点、结构化产物与验证闭环 |
| 自动科研与自改进 | RSI 机制级复现（RRSI）、决策账本、三流派同域对照（AI Scientist / co-scientist / AlphaEvolve） |
| AI 应用工程化 | FastAPI、Celery、Redis、PostgreSQL、Docker、CI/CD |
| 可靠性与产品化 | 可观测性、权限边界、任务状态机、审计与持续迭代 |

## 代表性工程实践

### LLM 平台与 Agent EDA

围绕复杂工程场景，探索将模型服务、异步任务、受控执行节点与领域验证连接为可运营的工程闭环。

- 设计统一的对话与流式服务入口，隔离不同推理后端的实现差异。
- 覆盖模型注册、部署、推理与评测等生命周期环节，支持可追踪的任务编排。
- 将 AI 辅助编程接入受控的编译、仿真与验证工作流，强调可复核的结构化产物。
- 通过权限、审计、评测记录和观测反馈支撑持续迭代。

### 自动科研与 RSI 复现

harness 级递归自改进（RSI）的机制级复现与对照实验——「机制全真、模型全假」，全程可审计。

- **RRSI 机制级复现**：把 analyst / proposer / critic / digester 四个 LLM 角色 stub 成确定性函数，其余全走真实代码——worktree 候选、critic 前置泄漏筛查、噪声地板、成本规则、fast-forward 提交链、逐编辑 JSONL 历史与归因。
- **三流派同域对照**：AI Scientist-v2（best-first 实验树）、co-scientist（假说锦标赛）、AlphaEvolve（MAP-Elites 演化档案）在同一地形、每臂 120 节点预算、固定种子下逐字节可复算对照。
- 结论与证据链以博文发布（见「公开工程文章」）。

### AI 基础设施与平台工程

围绕 AI 系统的承载层与运维面，构建从服务入口、配置治理到交付监控的基础设施实践。

| 方向 | 实践重点 |
| --- | --- |
| 内部 GPU 智算平台门户（企业环境，已脱敏） | 统一门户与运维控制台：聚合推理服务、AI 编码 Agent、实验追踪、HPC 作业调度等近 30 个自托管服务入口，提供实时健康探测、集群状态与凭据管理，经 CI/CD 自动部署。 |
| [个人站平台层](https://jiangbin-ai.pages.dev) | Cloudflare Workers 多通道 LLM 网关（协议翻译、SSE 流式转换、服务端参数钳制、每日额度限流）、GitHub OAuth + JWT 鉴权、KV 运营配置与管理后台、单管线 CI/CD 与生产冒烟监控。 |
| AI 工程知识库（Obsidian，约 200 篇） | LLM 推理部署与调优、Agent 工具链、Harness / Context Engineering、HPC 调度等工程笔记；部分精选经[公开博客](https://jiangbin-ai.pages.dev/blog)发布。 |

### 其他 AI 应用实践

| 方向 | 实践重点 |
| --- | --- |
| 工业视觉与 LLM | 将专用视觉模型与通用模型能力组合为缺陷识别、分析与辅助决策工作流。 |
| RAG 智能问答 | 围绕企业知识检索、自然语言查询、多轮对话与权限边界设计可维护后端服务。 |
| 数据分析平台 | 以数据处理、聚类与可视化支持质量分析等业务场景。 |
| AI 推理引擎 | 围绕目标检测、模型部署和加速推理构建可复用的 Python 工程能力。 |

> 公开材料仅包含经过脱敏和授权的架构方法论；生产源码、数据、凭据、环境配置及合作方信息均不公开。

## 公开工程文章

| 主题 | 说明 |
| --- | --- |
| [从改代码到改 Harness：RSI 复现](https://jiangbin-ai.pages.dev/blog/2026-10-15-rsi-agent-loop-repro) | 355 仓库全景分层、RRSI 机制级离线复现、三流派同域对照 |
| [决策账本、分支死端与三臂流水](https://jiangbin-ai.pages.dev/blog/2026-10-16-rsi-audit-ledger) | 7 笔决策账本、frontier 阶梯、死端分支现场与真实曲线，8 张图表锚定真实产物 |
| [vLLM 多卡推理部署实战](https://jiangbin-ai.pages.dev/blog/2026-08-19-vllm-tp4-speculative-decoding) | TP4、推测解码、生成与 Embedding 服务拆分，以及观测驱动的调优。 |
| [全部文章](https://jiangbin-ai.pages.dev/blog) | 记录 Agent EDA 架构、受控执行闭环、推理优化和工程化实践。 |

## 技术栈

| AI / ML | 后端与数据 | 前端 | 基础设施与 DevOps |
| --- | --- | --- | --- |
| LLM、RAG、Agent、模型评测、vLLM、MLX、PyTorch、ONNX | Python、FastAPI、Celery、Redis、PostgreSQL、Milvus、Pydantic | React、TypeScript、Vite、Tailwind CSS | Docker、GitHub Actions、Gitea CI/CD、Cloudflare Workers、可观测性 |

## 公开开源项目

以下链接均指向公开仓库，仅展示可公开的个人开源实践。

| 项目 | 说明 |
| --- | --- |
| [Reno Design Tool](https://github.com/jiangbingo/reno-design-tool) | 单文件 2D/3D 户型装修设计台（Canvas 施工图 + three.js 漫游），Playwright 交互验收；复刻 31 万浏览 AI 工具创意，可在线试玩 |
| [Games](https://github.com/jiangbingo/games) | 儿童逻辑游戏中心：26 个游戏 + 3D 迷宫世界（PWA） |
| [AI Learning Hub](https://github.com/jiangbingo/ai-learning-hub) | AI 编程与智能体工程学习地图、方法与资源整理 |
| [Mission Control](https://github.com/jiangbingo/mission-control) | 任务调度与可视化控制台探索 |
| [RepoCleaner](https://github.com/jiangbingo/repoCleaner) | AI 辅助的仓库清理工具 |
| [YoudaoNote → Obsidian](https://github.com/jiangbingo/youdaonote-to-obsidian) | 笔记迁移工具 |
| [Bingo InvestTrack](https://github.com/jiangbingo/bingoInvestTrack) | 数据追踪仪表盘的开源实践 |

## 联系方式

- [AI 个人站](https://jiangbin-ai.pages.dev)
- [公开项目案例](https://jiangbin-ai.pages.dev/portfolio)
- [Substack（Newsletter）](https://jiangbingo.substack.com)
- [LinkedIn](https://www.linkedin.com/in/bingo-jiang-7a161759)
- [Email](mailto:jiangbingo@hotmail.com)

---

_Updated: December 2026_
