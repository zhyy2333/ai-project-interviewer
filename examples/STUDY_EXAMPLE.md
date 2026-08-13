# 示例：学习模式

## 用户

> 针对 Agent Evaluation 学习。

## Skill

> 你们为什么选择当前的离线 Evaluation 指标？它和真实线上任务成功之间是什么关系？

此时不要显示答案。

## 用户回答后

Skill 才输出：

### 回答评价

指出技术正确性、项目落地、证据、表达问题。

### 考点

- 是否理解 proxy metric
- offline / online gap
- metric selection
- dataset representativeness

### 必须答到

- 指标具体定义
- 为什么选
- 与真实成功目标的关系
- 已知偏差或限制

### 加分项

- slice analysis
- human agreement
- online validation
- judge calibration

### 回答骨架

```text
真实目标
→ 离线可测代理指标
→ 为什么选择
→ 如何验证相关性
→ 当前限制
```

### 项目事实版参考回答

只填项目已经能确认的信息。未知指标不得擅自补成常见指标。

### 高质量扩展

可以讨论如果重做 Evaluation 会如何加入 online validation、ablation 或 slice analysis，但不得说“我们当时已经做了”。

### 动态追问

根据用户刚才真正薄弱的地方继续问，而不是固定下一题。
