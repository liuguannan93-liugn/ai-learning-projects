# Hermes Agent Skill 最佳实践指南 (2026)

## 1. Skill 设计哲学
- **Progressive Disclosure**：Level 0（索引）→ Level 1（常用）→ Level 2（完整）
- **Agent 可自主优化**：优先让 Agent 通过 skill_manage 工具自己改进
- **Prompt Stability**：保持 Skill 描述清晰稳定

## 2. 推荐目录结构
```bash
skills/
└── category/
    └── skill-name/
        ├── SKILL.md          # 核心
        ├── scripts/          # 辅助脚本
        ├── references/       # 参考资料
        └── templates/        # 输出模板
```

## 3. SKILL.md 标准模板

```markdown
---
name: skill-name
description: 一句话精准描述（非常重要！）
version: 1.0.0
author: Guannan
license: MIT
platforms: [linux, macos]
metadata:
  hermes:
    tags: [tag1, tag2]
    category: ai-learning
    level: 1
---

# Skill Name

## When to Use
...

## Procedure
1. ...

## Pitfalls & Solutions
...

## Verification
...
```

## 4. 最佳实践清单
- Description 写得越具体越好
- 使用编号步骤 + 明确工具调用
- 加入 Examples
- 定期让 Agent 优化 Skill
- 把 custom-skills 纳入 Git 版本控制

更多细节持续更新中...