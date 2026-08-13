# 状态与持久化协议

## 1. 权威状态

`.interviewer/` 是项目面试训练的权威状态目录。

Skill 自身目录只保存规则和模板，不保存用户项目事实。

## 2. 推荐目录

```text
.interviewer/
├── config.md
├── GLOBAL_PROFILE.md
└── projects/
    └── <project-id>/
        ├── PROJECT_PROFILE.md
        ├── OWNERSHIP.md
        ├── CLAIMS.md
        ├── WEAKNESSES.md
        ├── QUESTION_HISTORY.md
        ├── INTERVIEW_HISTORY.md
        └── PENDING_CHANGES.md
```

## 3. Global 与 Project

### Global

存：

- 默认目标岗位
- 默认级别
- 默认公司类型
- 默认时长
- 默认风格
- 跨项目知识弱点
- 表达弱点
- 行业认知弱点

### Project

存：

- 项目画像
- 项目 Claim
- Ownership
- 项目弱点
- 题目历史
- 面试历史
- 候选变更

## 4. 单一 Active Project

任一时刻只允许一个 active project。

切换时更新 config，不隐式混用项目事实。

## 5. 候选变更

以下新信息必须先进入 `PENDING_CHANGES.md`：

- 新项目事实
- 事实状态升级/降级
- Ownership 变化
- 冲突解决
- 重大版本变化

典型流程：

```text
发现
→ 候选变更
→ 用户审核/证据核验
→ 写入 CLAIMS / OWNERSHIP / PROJECT_PROFILE
→ 标记候选已处理
```

## 6. 弱点更新例外

真实回答直接产生的弱点允许自动记录：

- 明显答错：已观察
- 材料显示可能有缺口但未问过：待验证
- 后续换角度复测成功：已解决

不要因为用户说“我已经会了”就直接标记已解决。

## 7. 历史记录

每场面试生成唯一 ID，推荐：

```text
YYYYMMDD-HHMM-<short-tag>
```

例如：

```text
20260813-1030-agent-eval
```

`INTERVIEW_HISTORY.md` 只做索引；详细复盘可单独存文件，例如：

```text
interviews/20260813-1030-agent-eval.md
```

## 8. 题目历史

历史记录不只存题目文本，还存：

- 主题
- 考察维度
- 深度
- 形式
- 是否暴露弱点
- 是否需要复测
- 最近出现时间

避免字符串去重。

## 9. 环境无法写入

如果当前环境不能持久化：

1. 不说“已保存”。
2. 输出待同步状态包。
3. 明确哪些属于：新弱点、候选 Claim、候选 Ownership、面试历史。
4. 下次有状态目录可写时再同步。

## 10. 不覆盖原始记录

面试原始报告应追加或新建，不回写篡改过去回答。

画像可以更新，但历史必须可追溯。
