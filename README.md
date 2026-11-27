# 中枢嗜睡疾病中文资料库 - 内容仓库 (`content`)

[![Content Validation](https://github.com/hypersomnia-cn/content/actions/workflows/publish.yml/badge.svg)](https://github.com/hypersomnia-cn/content/actions/workflows/publish.yml)
[![Website](https://img.shields.io/badge/Website-hypersomnia--cn.github.io-blue)](https://hypersomnia-cn.github.io)

[中枢嗜睡疾病中文资料库](https://hypersomnia-cn.github.io) 的内容源，存放 Wiki 词条、文章与自评量表数据。网站前端代码见 [hypersomnia-cn.github.io](https://github.com/hypersomnia-cn/hypersomnia-cn.github.io)。

## 贡献方式

项目目前仍在构建中，后续会陆续开放邮件、微信等更方便的投稿与反馈渠道。

现阶段如需直接修改内容，除了直接联系我之外，可通过 Pull Request 或 GitHub 网页端编辑文件；PR 会自动校验格式与链接，合并至 `main` 后自动构建上线。

### 编写原则

- **循证为本**：临床表现、诊断标准与药物信息以权威指南（专家共识、ICSD-3-TR、AASM 等）、药品说明书（NMPA、FDA、EMA）及证实发表的文献为准。
- **通俗准确**：用清晰的中文解释专业概念。
- **中立客观**：不夸大疗效，如实说明适应症、副作用与证据等级。
- **合规要求**：仅作科普参考，不得出现替代医嘱或推荐自行用药的表述。

## 格式规范

### Wiki 词条 (`wiki/*.md`)

UTF-8 编码，顶部需包含 YAML Frontmatter：

```yaml
---
id: idiopathic-hypersomnia # 唯一英文标识（小写字母与连字符）
status: published # published | draft
title: '特发性睡眠增多（特发性嗜睡）'
english_title: 'Idiopathic Hypersomnia'
abbreviation: 'IH' # 选填
description: 1-2 句话概述，用于摘要与检索。
aliases: # 别名列表，用于自动识别文内链接
  - '特发性睡眠增多'
  - '特发性嗜睡'
language: 'zh-CN'
tags:
  - '睡眠医学'
  - '中枢性睡眠增多障碍'
primary_reference: 'https://...'
updated: '2026-10-25' # YYYY-MM-DD
---
```

正文支持双向维基链接与脚注引用：

- 双向链接：`[[词条名]]` 或 `[[目标词条|显示文本]]`
- 文献角标：正文标注 `[^icsd]`，文末补充 `[^icsd]: 文献来源`

### 自评量表 (`scales/*.yaml`)

量表采用 YAML 格式，需包含以下字段，并在 `scales/index.yaml` 中登记 `id`：

- `schemaVersion`：规范版本（当前为 `1`）
- `id`：英文唯一标识（如 `ihss`、`ess`）
- `title` / `description` / `instructions`：`zh` 与 `en` 双语说明
- `calculator`：计分方式（通常为 `sum`）
- `range`：分值范围 `[最小值, 最大值]`
- `disclaimer`：免责提示
- `sections` / `questions`：题目、选项与分值
- `interpretations`：分值区间解读

### 排版

使用 Prettier 统一格式，单行建议不超过 100 字符。

## 免责声明

本资料库所有词条与量表仅供科普与就诊沟通参考，**不能替代执业医师的面对面诊断或处方建议**。如有持续日间嗜睡或睡眠困扰，请及时前往三甲医院神经内科或睡眠医学专科就诊。

## 许可证

除另有说明外，本仓库原创内容采用 [CC BY-SA 4.0](./LICENSE) 协议共享；`scales/` 中收录的现有临床量表版权归原版权方所有。
