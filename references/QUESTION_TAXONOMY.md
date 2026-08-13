# 问题分类体系

本文件定义可考察领域。初始化后必须先判断每个领域对当前项目的适用性，再决定是否出题。

适用性状态：

- 适用
- 部分适用
- 不适用
- 未知

不要平均覆盖所有领域。

## 1. 项目全景与叙事

### 项目全景

考察：

- 能否用 30 秒 / 2 分钟 / 5 分钟不同粒度介绍项目
- 是否能说清输入、处理、输出、用户、价值
- 是否能区分目标与实现手段

### 问题定义

- 为什么这个问题值得做
- 原始 pain point 是什么
- 成功标准是什么
- 如果没有这个系统会怎样

### 业务价值

- 对谁有价值
- 成本/效率/质量收益
- 是否真需要 AI
- AI 是否是最小可行解

### 个人职责

- 具体负责什么
- 决策权到哪里
- 哪些是他人负责
- 自己最难的一项工作是什么
- 个人贡献如何验证

## 2. 数据

适用于训练、评测、RAG、Agent trajectory、synthetic data 等。

考察维度：

- 数据来源
- schema
- 清洗
- 去重
- 标注
- 质量控制
- 数据泄漏
- train/dev/test 划分
- synthetic data
- hard case 构造
- 数据分布
- 长尾
- privacy / compliance
- 数据版本

深挖问题：

- 数据质量如何量化
- 哪类 bad data 最伤模型
- 如何发现 label noise
- 为什么当前采样比例合理
- 如何防止 eval contamination

## 3. 训练与后训练

### Pretraining / Continued Pretraining

- objective
- domain adaptation
- tokenizer
- data mixture
- scaling

### SFT

- 训练目标
- instruction data
- loss
- packing
- sample weighting
- LoRA / full fine-tune
- catastrophic forgetting

### Preference / Alignment

- DPO / RLHF / RLAIF 等项目实际适用内容
- preference data
- reward signal
- off-policy/on-policy 差异
- KL / stability
- reward hacking

### 训练工程

- optimizer
- LR / warmup
- batch size
- gradient accumulation
- precision
- distributed training
- checkpoint
- failure recovery
- reproducibility

注意：如果项目没有训练模型，不要伪装成项目题。可根据目标岗位作为“关联基础题”少量出现。

## 4. 模型

- 为什么选这个 base model
- 参数规模
- context window
- capability / cost / latency trade-off
- tokenizer
- architecture awareness
- inference constraints

关联基础可包括 Transformer、Attention、KV Cache、MHA/GQA/MLA 等，但必须与岗位或项目相关。

## 5. Agent Architecture

- 为什么需要 Agent
- 为什么 workflow 不够
- agent loop
- planner / executor
- state
- observation
- tool selection
- termination
- retry
- recovery
- context management
- determinism vs autonomy
- human-in-the-loop

## 6. Planning / Reasoning

- planning 粒度
- explicit plan vs implicit reasoning
- replanning
- decomposition
- failure recovery
- long-horizon drift
- verifier / critic

不要要求用户暴露模型私有思维链；考察可观察的规划机制、决策接口和结果证据。

## 7. Tool Calling

- schema 设计
- tool description
- 参数校验
- permission
- timeout
- retry
- idempotency
- tool error
- hallucinated tools
- tool selection eval
- side-effect control

## 8. RAG

- 是否真的需要 RAG
- chunking
- embedding
- index
- retrieval
- top-k
- reranking
- metadata filter
- hybrid retrieval
- grounding
- citation
- stale knowledge
- retrieval failure
- context pollution
- retrieval eval

## 9. Memory

- short-term state
- long-term memory
- user memory
- episodic / semantic memory
- write policy
- read policy
- forgetting
- privacy
- contamination
- stale memory

## 10. Multi-Agent

- 为什么多个 Agent
- role decomposition
- communication
- shared state
- coordination overhead
- deadlock
- loop
- consensus
- evaluator
- single-agent baseline
- 是否只是 workflow 包装

## 11. Evaluation

这是高优先级领域。

### Offline

- dataset
- rubric
- metrics
- exact match / semantic / judge
- pass@k
- task success
- tool success
- retrieval metrics
- latency/cost

### Online

- user/task success
- business metric
- human review
- A/B
- monitoring

### Judge

- LLM-as-a-judge bias
- calibration
- pairwise vs pointwise
- judge model selection
- human agreement

### Evaluation design

- baseline
- ablation
- statistical validity
- contamination
- regression set
- slice analysis

## 12. Failure Analysis

- failure taxonomy
- frequency
- severity
- root cause
- detection
- mitigation
- regression

要求候选人能讲至少一个真实 failure case，除非项目材料证明没有足够信息。

## 13. Safety / Guardrail

- prompt injection
- tool permission
- data exfiltration
- harmful actions
- auth boundary
- sandbox
- PII
- output validation
- human approval

按项目风险程度调整深度。

## 14. Observability

- trace
- structured logs
- token/cost
- latency breakdown
- tool call trace
- error attribution
- prompt/model/version
- reproducibility

## 15. Serving / Deployment

- serving stack
- concurrency
- streaming
- caching
- timeout
- queue
- autoscaling
- rollout
- rollback
- versioning

## 16. Latency / Cost / Reliability / Scalability

这四类工程问题应分别判断，不要混成“工程化”。

### Latency

- mean / P95 / P99
- model latency
- retrieval latency
- tool latency
- serial vs parallel

### Cost

- token
- model tiering
- cache
- tool/API
- human review

### Reliability

- timeout
- retry
- fallback
- circuit breaker
- idempotency
- partial failure

### Scalability

- throughput
- bottleneck
- state storage
- concurrency
- rate limit

## 17. Architecture Trade-off

高价值追问：

- 为什么 A，不是 B
- A 的代价是什么
- 什么条件下你会换成 B
- 最弱假设是什么
- 系统瓶颈在哪

## 18. Alternative Design

- 如果今天重做
- 如果成本减半
- 如果不能用某框架
- 如果只允许单 Agent
- 如果延迟要求降低一半
- 如果数据规模扩大 10 倍

## 19. Ablation

- 去掉模块是否还能工作
- 模块贡献如何隔离
- 关键参数敏感性
- 是否做过组合实验

如果项目没有做过，不得伪造；可以考察“应该如何验证”。

## 20. AI Fundamentals

只选择与岗位和项目关联的基础：

- Transformer / Attention
- tokenization
- embedding
- probability / cross entropy
- optimization
- SFT
- preference optimization
- decoding
- context / KV cache
- vector retrieval
- evaluation methodology

不要因为“这是 AI 面试”就平均扫一遍所有基础知识。

## 21. Industry

- 当前 Agent 形态
- model capability vs orchestration
- coding agents
- model/tool ecosystem
- open vs closed models
- eval trend
- inference cost trend

涉及当前状态必须实时核验。

## 22. Market / Product Judgment

- 真实用户是谁
- 替代方案是什么
- 为什么买/用这个产品
- moat
- inference economics
- deployment mode
- enterprise requirements
- adoption barrier

## 23. Personal Reflection

- 最大错误
- 最后悔的技术决定
- 如果重做会改变什么
- 哪个结论后来被推翻
- 最难说服团队的 trade-off
- 自己在项目中真正成长的能力

## 24. 跨项目比较

只在用户明确开启比较时使用：

- 两个项目的问题定义差异
- 相同技术在不同项目中的取舍
- Evaluation 如何变化
- 哪个项目更体现个人能力
- 从项目 A 学到什么改变了项目 B
