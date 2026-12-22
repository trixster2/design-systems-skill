---
name: design-systems
description: |
  Build or review frontend UI using the public design systems of Apple (HIG), Google (Material Design 3), Microsoft (Fluent 2), IBM (Carbon), Atlassian, and Ant Design. Use when creating web pages, apps, dashboards, admin panels, mobile UI, or when the user asks for 大厂设计规范 / 设计系统 / 间距规范 / 栅格 / 高级感 / 页面排版. Pick one system per product, apply its spacing scale, grid, type scale, touch targets and component rules; never mix scales arbitrarily.
---

# Design Systems（六大厂设计规范整合）

大厂网站的高级感，一半靠审美，一半靠把间距、字号、留白量化成规则。
本 skill 把 Apple、Google、Microsoft、IBM、Atlassian、Ant Design 六套公开规范
整合为一套可执行规则。先选系统，再套数值，不要凭感觉写像素。

## 第一步：按场景选一套（只选一套）

| 场景 | 选 | 理由 |
|---|---|---|
| iOS/macOS 原生感、消费级 App、克制留白 | Apple HIG | 安全区、44pt 触控、语义字阶 |
| Android / 跨设备自适应、手机到桌面同一套 | Material Design 3 | 断点体系、canonical layouts |
| Windows / Office 风、生产力工具、密集桌面端 | Fluent 2 | 4px 间距、token 分层 |
| 企业后台、数据密集、控制台、表格表单 | IBM Carbon | 2x 网格、方角、层级靠底色 |
| 协作工具、Jira/Confluence 风、状态驱动 | Atlassian | 8px 基准、语义 token、状态标签 |
| 国内中后台、管理系统、表单列表详情 | Ant Design | 24 栅格、8/16/24 纵向间距 |

用户没指定时：移动端消费级选 Apple/Material，Web 工具选 Fluent/Atlassian，
数据后台选 Carbon/Ant Design。选定后全程用这一套的数值，不要混搭。

## 通用铁律（六家共识）

1. **间距只用阶梯值**，禁止随手写 13px、27px。基准不是 4 就是 8。
2. **内部间距 ≤ 外部间距**。卡片内 padding 小于卡片之间 gap，小于页面边距。
3. **亲密性分组**：相关元素靠得近（4-8px），无关元素拉开（24-32px+）。
   分组靠留白，不靠分割线；分割线是最后手段。
4. **触控目标**：移动端 ≥44pt（Apple）/ 48dp（Material），桌面指针 ≥32-40px 高。
   图标可以小，点击区不能小。
5. **字阶用语义角色**（标题/正文/说明），不用任意字号。正文最小 12px，
   移动端正文 15-17px，桌面正文 14px。
6. **行高**：正文 1.4-1.6 倍字号，标题 1.1-1.3 倍。行宽 45-75 字符。
7. **对比度**：正文文字 ≥4.5:1，大字 ≥3:1（WCAG AA，六家一致）。
8. **对齐**：所有元素共享少数几条对齐线。标题、正文、卡片左边缘对齐。
9. **圆角成体系**：小控件 4-6px，卡片 8-12px，弹窗 12-16px；嵌套时
   内圆角 = 外圆角 − 间距（Apple 同心圆角）。
10. **层级靠间距和底色**，少靠阴影和边框。阴影只给浮层（弹窗、菜单）。

## 间距阶梯速查

- **4px 系（Fluent / Ant 组件级）**：2, 4, 6, 8, 10, 12, 16, 20, 24, 28, 32, 40, 48
- **8px 系（Material / Atlassian / Ant 布局级）**：4, 8, 12, 16, 24, 32, 40, 48, 64, 80
- **Carbon 双阶梯**：组件内 2,4,8,12,16,24,32,40,48；页面布局 16,24,32,48,64,96,160

常用落点（拿不准就用这些）：
- 图标与文字：4-8px
- 按钮内边距：左右 12-16px，上下 8-12px，按钮高 32/40/48px 三档
- 卡片内边距：16px（紧凑）/ 24px（标准）
- 卡片之间：16px（列表）/ 24px（区块）
- 页面边距：移动 16px，平板 24px，桌面 24-32px
- 区块之间：32-48px，页面大区块 64-96px

## 栅格与断点速查

- **Material 3**：Compact <600（4栏，边距16）/ Medium 600-839（8栏，边距24）/
  Expanded 840-1199（12栏）/ Large 1200-1599 / XL ≥1600。导航随宽度
  底栏→侧边轨→抽屉，不要在桌面保留手机底栏。
- **Carbon**：16 栏 2x 网格，断点 320/672/1056/1312/1584，槽宽 32px（移动16），
  最大内容宽 1584px。
- **Atlassian**：12 栏，固定宽 1296px（宽）/ 864px（阅读），流式用于看板类。
- **Ant Design**：24 栅格，gutter 16px（列表/表单）或 24px（展示/仪表盘），
  一行盒子最多 4 个。1440 画布内容区约 1208px。
- **Apple**：边距 16pt（紧凑）/ 20pt（常规），内容避开安全区，
  背景可铺满，交互元素不出安全区。

## 各系统要点

### Apple HIG
- 触控 ≥44×44pt；正文 17pt，字阶 Large Title 34 / Title1 28 / Title2 22 /
  Title3 20 / Headline 17 semibold / Body 17 / Footnote 13 / Caption 12。
- 克制：内容优先，控件退后；一个界面一个主操作；不用全宽按钮，内缩到边距。
- 圆角用连续曲线（squircle），嵌套同心。深色模式用系统语义色，不硬编码。

### Material Design 3
- 8dp 网格，间距 token 化；触控 ≥48dp，目标间隔 ≥8dp。
- 先选 canonical layout（Feed / List-detail / Supporting pane），再填内容，
  不要从裸栅格开始拼。
- 导航自适应：宽度变，导航形态变；内容重排不溢出。

### Microsoft Fluent 2
- 4px 基准全局间距 ramp：0,2,4,6,8,10,12,16,20,24,28,32,36,40,48,52,56。
  2/6/10 是给图标对齐的微调值。
- Token 三层：global（原始值）→ alias（语义）→ component。代码里只用语义名，
  不写裸像素。默认控件内边距 12px，卡片 16px。
- 圆角：控件 4px，卡片 8px，头像/胶囊全圆。正文 14px，Caption 12px。

### IBM Carbon
- 2x 网格 + 16 栏；组件间距与布局间距两套阶梯（见上）。
- 方角是标志：按钮/卡片/输入框 0 圆角（或极小），层级靠底色分层，不靠阴影。
- 焦点环 2px 蓝色描边必须可见，键盘导航是一等公民。
- 控件高 32/40/48px 三档；正文 14px，IBM Plex 字体气质：理性、工程感。

### Atlassian
- 8px 基准，space token 按百分比命名：space.100=8px，space.200=16px，
  阶梯 0,2,4,6,8,12,16,20,24,32,40,48,64,80。
- 三档用法：0-8px 紧凑 UI 内部；12-24px 组件内边距；32-80px 页面布局。
- 语义颜色 token（color.text / color.background.brand.bold…），
  品牌蓝只给每屏唯一主操作。状态用标签（lozenge）表达，不用大段文字。

### Ant Design
- 24 栅格；纵向间距三档 8/16/24（y = 8+8n），横向靠栅格。
- 组件级 4px 基准（sizeUnit），布局级 8px 网格。控件高 24/32/40px，
  圆角 2/4/6/8px 梯度。
- 亲密性、对齐、对比、重复四原则；表单标签对齐，数字右对齐等宽。
- 中后台默认：顶栏+侧边导航+内容区，内容区边距 24px，卡片间距 24px。

## 执行流程

1. 判断场景，选定一套系统，告诉用户选了哪套、为什么（一句话）。
2. 先定 token：间距阶梯、字阶、圆角、颜色语义，写成 CSS 变量或主题对象。
   参考 `references/tokens.css`。
3. 先布局骨架（栅格/断点/导航形态），再填组件，最后调细节。
4. 自检清单（交付前逐项过）：
   - [ ] 所有间距都在阶梯上，无任意像素
   - [ ] 触控目标达标，按钮高在标准档位
   - [ ] 字号只用字阶，正文对比度 ≥4.5:1
   - [ ] 对齐线 ≤3 条主线，卡片内边距统一
   - [ ] 移动/桌面断点下导航形态正确，无横向溢出
   - [ ] 主操作每屏一个，颜色语义一致
   - [ ] 深色模式（如需要）用语义色切换，不是反色

## 官方来源

- Apple HIG: https://developer.apple.com/design/human-interface-guidelines
- Material Design 3: https://m3.material.io/foundations/layout
- Fluent 2: https://fluent2.microsoft.design/layout
- IBM Carbon: https://carbondesignsystem.com/guidelines/spacing/overview
- Atlassian: https://atlassian.design/foundations/spacing
- Ant Design: https://ant.design/docs/spec/layout-cn

数值以官方文档为准；本 skill 是整合速查，细节冲突时查原文。
