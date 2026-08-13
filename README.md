# AI 项目资深面试官 Skill

这是一个面向 **AI / 大模型训练 / 后训练 / Agent / RAG / Evaluation / AI 工程化** 项目的长期面试训练 Skill。

它不是普通题库生成器。它会先建立真实项目画像，区分“项目里有什么”和“你本人做了什么”，再结合目标岗位、历史回答、项目证据和已暴露弱点进行自适应提问。

---

## 1. 五分钟开始使用

### 在 Codex 中

将整个 `ai-project-interviewer` 目录放到 Codex 可发现的 Skill 目录，例如：

```text
$HOME/.agents/skills/ai-project-interviewer/
```

或者放在某个仓库内：

```text
<repo>/.agents/skills/ai-project-interviewer/
```

然后可以直接说：

```text
初始化这个项目用于 AI 面试。
```

或显式选择该 Skill 后说：

```text
开始一次 45 分钟 Agent Engineer 模拟面试。
```

### 在 ChatGPT 中

如果当前账号/工作区支持个人 Skills，可将本目录作为 Skill 上传/创建。不同 ChatGPT 界面之间的个人 Skill 不一定自动同步，因此需要按当前界面的 Skill 管理入口分别安装。

如果当前 ChatGPT 环境没有 Skill 安装入口，也可以把本目录作为项目资料使用；此时应让模型优先读取 `SKILL.md`，但状态持久化能力取决于当前环境。

---

## 2. 这个 Skill 解决什么问题

典型 AI 项目面试最容易出现四类问题：

1. 项目讲得很顺，但经不起细节追问。
2. 把“团队做过”无意中讲成“自己做过”。
3. 能讲实现，却讲不清为什么这么设计、如何证明有效。
4. 只准备固定答案，一旦面试官换角度就失去主线。

本 Skill 因此围绕四个核心对象组织：

```text
项目事实
个人责任
能力证据
历史弱点
```

并把它们与出题、追问、复盘绑定。

---

## 3. 三种核心模式

### 模拟面试

用于尽可能真实地模拟面试。

特点：

- 一次只问一个问题。
- 不提前显示考点和答案。
- 不逐题打分。
- 回答有漏洞时通过追问暴露，而不是马上纠正。
- 默认 45 分钟。
- 整场结束后统一复盘。

示例：

```text
对当前项目开始一次 30 分钟压力面，目标岗位是 Agent Engineer。
```

### 学习模式

用于“先答，再看解析”。

流程：

```text
问题
→ 你的回答
→ 回答评价
→ 考点
→ 必须答到
→ 加分项
→ 回答骨架
→ 项目事实版参考回答
→ 高质量扩展
→ 追问
```

示例：

```text
针对 Agent Evaluation 开始学习模式。
```

### 题库模式

用于离线系统准备。

默认生成约 25 道核心题，根据项目复杂度动态调整。每题包含考点、答案骨架、项目事实版回答、扩展、追问和风险。

示例：

```text
给当前项目生成核心面试题库。
```

之后可以继续：

```text
扩展 Evaluation 方向。
```

```text
再生成一组高压追问题。
```

---

## 4. 初始化项目

第一次使用某项目时说：

```text
初始化这个项目用于面试。
```

Skill 会尝试建立：

- 项目目标与业务问题
- 技术架构
- 数据与训练流程
- Agent / RAG / Tool / Memory 等相关模块
- Evaluation
- 部署与工程约束
- 结果和证据
- 个人 Ownership
- Claim / Evidence
- 关键未知与冲突
- 可用题目领域

初始化的目标不是把项目整理成百科全书，而是建立**足够支持高质量面试的最小项目模型**。

因此它只应追问影响面试质量的关键缺口。

---

## 5. 项目事实不是同一种可信度

Skill 对事实使用五种中文状态：

| 状态 | 含义 |
|---|---|
| 确信 | 有足够直接证据支持 |
| 存疑 | 有陈述或部分依据，但暂时不足以确认 |
| 推断 | 根据现有材料推测出来 |
| 未知 | 当前没有足够信息 |
| 冲突 | 不同来源互相矛盾 |

例如：

```text
陈述：项目最终使用 Qwen3。
状态：冲突

用户描述：Qwen3
训练配置：Qwen2.5
实验报告：Qwen3
```

Skill 不应擅自决定哪个版本正确，而应等待版本/时间/实验上下文被澄清。

---

## 6. 项目存在，不代表是你做的

个人责任独立记录：

| 状态 | 含义 |
|---|---|
| 主导 | 主要方案、实现或结果由本人负责 |
| 合作 | 与他人共同承担核心责任 |
| 参与 | 参与其中，但不是主要负责人 |
| 了解 | 能理解该部分，但没有实际负责 |
| 非本人 | 明确由其他成员负责 |
| 未知 | 当前无法判断 |

例如仓库里同时存在：

```text
src/agent/
src/rag/
src/eval/
```

Skill 只能得出“项目包含这些模块”，不能自动得出“你主导了这些模块”。

---

## 7. 参考回答为什么故意允许“不完整”

三层参考回答：

### 回答骨架

告诉你一个优秀的 1～2 分钟回答应如何组织。

### 项目事实版

只能使用能够支持的真实信息。

不知道的部分会写：

```text
【待补充】当前材料不足以确认当时的 chunk 策略及实验依据。
```

### 高质量扩展

给出更深入的 trade-off、alternative、ablation、行业做法和“如果重做”的分析。

**扩展思路不会被伪装成你当时实际做过的事情。**

---

## 8. Claim Challenge：面试官会主动找漏洞

Skill 不会默认接受类似说法：

```text
“Agent 显著提升了推理能力。”
```

它可能追问：

```text
“推理能力具体指什么？”
“用什么指标？”
“baseline 是什么？”
“是否只是工具调用成功率提高？”
“你怎么证明收益来自 Agent 架构，而不是 prompt？”
```

重点攻击：

- 无 baseline
- 无 ablation
- 模糊收益
- 错误因果归因
- 指标与结论不匹配
- 只讲成功案例
- “我们”和“我”混淆
- 只会描述实现，不会解释 trade-off

---

## 9. 面试官风格

支持以下主风格：

```text
正常
技术深挖
压力
架构
研究
业务
```

采用“一个主风格 + 少量辅助风格”。

例如：

```text
开始 45 分钟技术深挖面，重点 Agent 架构和 Evaluation，少量行业问题。
```

---

## 10. 默认配置

初始化时可保存默认配置，例如：

```yaml
目标岗位: Agent Engineer
目标级别: 校招
目标公司类型: 大模型公司
默认时长: 45 分钟
默认主风格: 技术深挖
```

以后临时说：

```text
今天只做 20 分钟压力面。
```

只覆盖本次，不必永久改默认值。

---

## 11. 评分不是百分制

Skill 使用 0～4 行为等级：

| 等级 | 表现 |
|---|---|
| 0 | 无法回答 / 明显错误 |
| 1 | 知道概念，但无法落到项目 |
| 2 | 能解释实现，但理解深度有限 |
| 3 | 能解释设计、证据和 trade-off |
| 4 | 能主动讨论边界、反事实和系统性风险 |

整体准备度：

```text
未准备好
临界
已准备
较强
```

风险等级：

```text
严重
高
中
低
```

---

## 12. 弱点会持续积累，但不会永久贴标签

弱点类别：

- 知识弱点
- 项目弱点
- 表达弱点
- 证据弱点

状态：

- 已观察
- 待验证
- 已解决

例如第一次无法解释 offline evaluation 和在线任务成功率的关系，会形成弱点；后续 Skill 会换角度复测。只有重新证明掌握后才标记为“已解决”。

---

## 13. 为什么题目不会机械去重

同一个 RAG 主题可以有完全不同的考察：

```text
RAG / 原理
RAG / 项目实现
RAG / 参数选择
RAG / failure case
RAG / evaluation
RAG / trade-off
RAG / alternative design
```

所以 Skill 按：

```text
主题 + 考察维度 + 深度 + 问题形式
```

判断重复，而不是简单比较题目文字。

---

## 14. 多项目

可以维护多个项目，但任何时刻只有一个 Active Project。

示例：

```text
切换到 recommendation-agent 项目。
```

跨项目必须明确说：

```text
比较 project-a 和 project-b 在 Evaluation 设计上的区别。
```

Skill 不应隐式把两个项目的事实混在一起。

---

## 15. `.interviewer/` 状态目录

推荐运行状态：

```text
.interviewer/
├── config.md
├── GLOBAL_PROFILE.md
└── projects/
    ├── project-a/
    │   ├── PROJECT_PROFILE.md
    │   ├── OWNERSHIP.md
    │   ├── CLAIMS.md
    │   ├── WEAKNESSES.md
    │   ├── QUESTION_HISTORY.md
    │   ├── INTERVIEW_HISTORY.md
    │   └── PENDING_CHANGES.md
    └── project-b/
```

其中：

```text
Skill 目录
= 面试官如何工作

.interviewer/
= 关于你与项目的权威状态
```

如果当前环境不能真正写入 `.interviewer/`，Skill 只能输出待同步变更，不能声称已经保存。

---

## 16. 状态更新为什么需要审核

如果你在一次面试中说：

```text
“RAG evaluation 是我主导的。”
```

而画像之前是“未知”，Skill 不应该立即改成“主导”。

它应该产生：

```text
候选变更

陈述：RAG Evaluation 由本人主导
当前责任：未知
候选责任：主导
事实状态：存疑
建议：审核后写入
```

项目事实和个人责任都采用：

```text
候选变更 → 审核 → 写入画像
```

弱点则可以根据真实面试表现自动记录。

---

## 17. 项目源码保护

本 Skill 默认严格只读项目源码。

允许写：

```text
.interviewer/
```

不允许为了“顺便解决问题”自动修改：

```text
src/
configs/
训练脚本
业务代码
README
```

如果你明确要求修复项目问题，应作为一个独立开发任务处理。

---

## 18. 安全扫描

初始化默认不读取无关敏感内容，例如：

- `.env` 与凭证
- API key / token
- private key
- 私钥证书
- `.git/`
- `node_modules/`
- `build/` / `dist/` / cache
- 大型模型权重和 checkpoint
- 无必要的海量训练数据原文

大数据集优先读取：

- 数据说明
- schema
- 采样样例
- 统计结果
- 数据构造代码

而不是遍历全部数据。

---

## 19. 当前行业与市场问题

如果问题涉及：

```text
目前
最近
最新
行业趋势
市场格局
当前主流框架
最新模型 / 产品
```

有联网能力时应先核验。

真实模拟面试过程中保持问题自然，不要把引用塞进题目里；在复盘、学习或题库中再提供必要来源，并区分：

```text
事实
行业普遍判断
争议观点
面试官推论
```

---

## 20. 常用自然语言

```text
初始化这个项目。
```

```text
查看当前项目画像。
```

```text
开始 45 分钟模拟面试。
```

```text
今天用压力面，重点问 Agent 和 Evaluation。
```

```text
针对训练数据构造开始学习模式。
```

```text
生成核心题库。
```

```text
扩展 RAG Failure Analysis 的题目。
```

```text
查看我最近的高风险弱点。
```

```text
换角度重新测试已观察的知识弱点。
```

```text
审核本场面试产生的候选变更。
```

```text
比较两个项目的 Agent 设计。
```

---

## 21. 文件结构

```text
ai-project-interviewer/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── CORE_PROTOCOL.md
│   ├── QUESTION_TAXONOMY.md
│   ├── FOLLOWUP_STRATEGY.md
│   ├── EVALUATION_RUBRIC.md
│   ├── CLAIM_CHALLENGE.md
│   ├── EVIDENCE_POLICY.md
│   ├── SCHEDULER.md
│   ├── STATE_PROTOCOL.md
│   └── ENVIRONMENT_ADAPTERS.md
├── templates/
│   ├── GLOBAL_PROFILE.md
│   ├── PROJECT_PROFILE.md
│   ├── OWNERSHIP.md
│   ├── CLAIMS.md
│   ├── WEAKNESSES.md
│   ├── QUESTION_HISTORY.md
│   ├── INTERVIEW_REPORT.md
│   ├── QUESTION_BANK.md
│   └── PENDING_CHANGES.md
└── examples/
    ├── INIT_EXAMPLE.md
    ├── INTERVIEW_EXAMPLE.md
    ├── STUDY_EXAMPLE.md
    └── QUESTION_BANK_EXAMPLE.md
```

---

## 22. 维护原则

以后扩展 Skill 时，优先扩展 `references/`，不要不断膨胀 `SKILL.md`。

新增规则前问三个问题：

1. 它是否改变实际面试质量？
2. 它是否已有现有规则可以覆盖？
3. 它是否会增加无价值的状态和上下文负担？

如果第三项的代价明显高于收益，不要加入。
