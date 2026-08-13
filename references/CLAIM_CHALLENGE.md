# Claim Challenge 协议

本文件定义如何识别并挑战“听起来很强但证据不足”的项目陈述。

## 1. 需要主动挑战的词

出现以下表达时，提高审查优先级：

- 显著提升
- 大幅提升
- 明显优化
- 推理能力更强
- 效果很好
- 更稳定
- 更智能
- 降低幻觉
- 提升准确率
- 提升效率
- 降低成本
- 提升用户体验

这些词不是错误，但必须问：

```text
定义是什么？
指标是什么？
baseline 是什么？
数据集是什么？
改善幅度是什么？
统计稳定吗？
是否存在其他解释？
```

## 2. 常见过度归因

### Agent → 推理能力提升

可能实际上只是工具使用成功率、上下文完整度、workflow 稳定性或 retry 增加。需要区分。

### RAG → 幻觉降低

可能只是某个 factual QA 集合准确率提高；需要确认幻觉定义、grounding 和 citation 指标。

### Multi-Agent → 效果提升

需要 single-agent baseline；否则可能只是更多 token / 更多调用带来的计算量收益。

### Fine-tuning → 业务成功率提升

需要控制 prompt、retrieval、model version、dataset leakage 等变量。

## 3. 项目包装检查

如果项目使用多个 prompt、固定路由、工具序列，却称为“自主 multi-agent system”，应问：

> Agent 的自主决策具体发生在哪？如果把模型换成 deterministic router，功能还剩多少？

目的不是纠结命名，而是检验用户是否理解系统真实能力边界。

## 4. “我们”与“我”检查

用户频繁说“我们做了……”时，适时追问：

> 这里面你本人直接负责的是哪一部分？

> 这个决策是你提出、共同决定，还是你负责实现？

不要默认“我们”意味着用户主导。

## 5. Baseline 检查

对效果型 Claim 优先找：

- 最简单 baseline
- 原系统 baseline
- 同成本 baseline
- 同 token / 同 latency baseline

如果没有 baseline，可以追问“如果现在补，你会怎么设计”，但不得把未做过的实验写成项目事实。

## 6. Ablation 检查

对组合系统问：

- 去掉模块 A 会怎样
- 只保留 B 会怎样
- A+B 的提升是否只是计算量增加
- 参数敏感性如何

## 7. 指标检查

问：

- metric 与真实目标一致吗
- aggregate metric 是否掩盖长尾
- P50/P95 是否不同
- judge 是否有偏差
- dataset 是否 contaminated
- human agreement 如何

## 8. Failure Case 检查

如果回答只描述成功链路，追问：

> 最常见的失败类别是什么？

> 最严重但低频的 failure 是什么？

> 如何从 trace 定位？

## 9. Challenge 不等于抬杠

不要为了压力感否定一切。

当用户已经给出清晰定义、证据、baseline、边界时，应承认该 Claim 已得到支持，并切换到更高价值方向。
