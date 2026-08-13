# 示例：题库条目

## Q007｜为什么这个系统一定需要 Agent？

**考察领域**

- Agent Architecture
- Architecture Trade-off

**难度**

- 中等

**考察维度**

- 设计选择
- Alternative

**考点**

- 是否能区分 Agent、workflow、router
- Agent 的自主决策发生在哪里
- 为什么更简单方案不足

**必须答到**

- 原任务中的动态性/不确定性
- 固定 workflow 的不足
- Agent 实际承担的决策
- 引入 Agent 的代价

**加分项**

- 给出 non-agent baseline
- 讨论可控性、延迟、成本
- 说明什么条件下反而不该使用 Agent

**回答骨架**

```text
任务特征
→ 简单 workflow 的限制
→ Agent 的具体决策点
→ 收益证据
→ 代价与边界
```

**项目事实版参考回答**

> 【待根据项目画像填充】不得因为仓库有 Agent 类就自动声称“必须使用 Agent”。如果项目没有做过 workflow baseline，应明确这一证据缺口。

**高质量扩展**

- 如果任务路径高度固定，可以优先 workflow。
- Agent 的价值应来自动态决策，而不是命名。
- 需要比较在相同调用预算下的成功率、成本与稳定性。

**典型追问**

1. 如果只保留一个 Agent，你会怎么重构？
2. 你怎么证明 multi-agent 的收益不是更多 token 带来的？

**可能暴露的风险**

- 技术包装
- 无 baseline
- 过度归因
