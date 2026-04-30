# AI Handoff Prompt

Use this file when you want another AI system to review, extend, or continue this kit without first re-explaining everything manually.

## Short Handoff Prompt

```text
Please review and continue the documentation system in this folder:

/home/echo007/桌面/social-product-system/ai-seo-friendly-system-kit

Read in this order:
1. README.md
2. CURRENT-CANON.md
3. DOC-TREE-SYSTEM.md
4. AI-REVIEW-BRIEF.md

This package is a reusable documentation and page-architecture operating system for human-friendly, SEO-friendly, and AI-agent-friendly product work.

It already includes:
- current canon
- root / branch / leaf system
- iteration ledger
- pattern library
- failure atlas
- success casebook
- page templates
- checklists
- change governance
- state transition rules

Your task:
1. assess whether the current file structure is correct
2. identify missing system-level pieces
3. suggest stronger field definitions where needed
4. avoid adding new files unless a real structural gap exists
5. keep current canon small and strict
6. prefer reusable patterns over project-specific narratives

Focus especially on:
- governance quality
- state-transition quality
- pattern/failure/success reuse quality
- template usefulness
- whether this is already strong enough to reuse across projects

Do not treat this as a generic writing exercise.
Treat it as a decision-driving operating system that should help teams:
- find current truth fast
- preserve iteration reasons
- avoid repeating failures
- reuse successful patterns

If you propose changes, distinguish clearly between:
- must-have
- good-to-have
- over-engineering risk
```

## Chinese Handoff Prompt

```text
请帮我评估并继续完善这个文档系统资产包：

/home/echo007/桌面/social-product-system/ai-seo-friendly-system-kit

请按这个顺序阅读：
1. README.md
2. CURRENT-CANON.md
3. DOC-TREE-SYSTEM.md
4. AI-REVIEW-BRIEF.md

这不是普通文档整理，而是一套可复用的系统，用于支持：
- 人类可理解
- SEO 友好
- AI Agent / Answer Engine 可解析
- 当前规则、历史原因、失败经验、成功经验、页面模板的统一管理

目前已包含：
- 当前生效规则
- root / branch / leaf 结构
- 迭代记录
- 模式库
- 失败图谱
- 成功案例库
- 页面模板
- 清单
- 变更治理
- 状态流转

请重点评估：
1. 当前文件拆分是否合理
2. 是否还缺关键系统层
3. 哪些地方需要增强字段定义
4. 哪些内容应该继续补充真实案例
5. 哪些扩展属于过度设计

请区分：
- 必须补
- 建议补
- 暂时不要补

重要要求：
- 不要把它当成普通知识库
- 要把它当成“可驱动决策的操作系统”
- 不要为了优雅而增加文件数量
- 只有在真实结构性缺口存在时，才建议新增文件
```

## Focus Questions For Reviewers

You can ask reviewers to answer these explicitly:

1. Is the current canon strict enough?
2. Is the tree system sufficient for long-term maintenance?
3. Are governance and state-transition rules strong enough?
4. Are patterns, failures, and successes structured well enough for reuse?
5. Which next additions will increase real value, and which are just elegant complexity?

## Suggested Expected Output

Ask the next AI to return:

- a short overall judgment
- 3 to 5 must-fix items
- 3 good-to-have items
- 3 explicit anti-overengineering warnings
- if proposing new files, a one-sentence role for each new file
