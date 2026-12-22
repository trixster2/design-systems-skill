# design-systems skill

把 Apple、Google、Microsoft、IBM、Atlassian、Ant Design 六家公开设计规范，
整合为一个可喂给 AI 编程助手（Muse / Codex / Cursor 等）的 Skill。

大厂网站的高级感，一半靠审美，一半靠把间距、字号、留白量化成规则。
这个 Skill 让 AI 写前端时先选一套系统、再套数值，不再凭感觉写像素。

## 包含什么

- `design-systems/SKILL.md` — 主文件：选型表、通用铁律、间距/栅格速查、
  六家要点、执行流程与交付自检清单
- `design-systems/references/tokens.css` — 共识版设计 token（间距、字阶、
  圆角、控件高、语义色），可直接引入项目

## 怎么用

把 `design-systems/` 文件夹放进你的 skills 目录，或在对话里让 AI 先读
`SKILL.md` 再写页面。场景选型：

| 场景 | 系统 |
|---|---|
| iOS/macOS 原生感、消费级 App | Apple HIG |
| Android / 跨设备自适应 | Material Design 3 |
| Windows / 生产力工具 | Fluent 2 |
| 企业后台、数据密集 | IBM Carbon |
| 协作工具、状态驱动 | Atlassian |
| 国内中后台 | Ant Design |

## 官方来源

- Apple HIG: https://developer.apple.com/design/human-interface-guidelines
- Material Design 3: https://m3.material.io/foundations/layout
- Fluent 2: https://fluent2.microsoft.design/layout
- IBM Carbon: https://carbondesignsystem.com/guidelines/spacing/overview
- Atlassian: https://atlassian.design/foundations/spacing
- Ant Design: https://ant.design/docs/spec/layout-cn

数值以官方文档为准，本仓库是整合速查。各设计系统归其各自公司所有。
