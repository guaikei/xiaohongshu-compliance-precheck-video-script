---
name: xiaohongshu-compliance-precheck-video-script
display_name: 短视频脚本小X红S书合规预审
display_name_en: Video-Script XHS Compliance Precheck
description: "小红书发布前合规预审：对用户自备标题/正文/标签做六维风险扫描（绝对化、功效、收益承诺、导流、敏感表达、营销过载），定级并给改写与改后全文；不创作整篇、不教规避、不承诺过审。触发：违禁词自查、限流排查、笔记预审、合规改写、能不能发。选题轻检→xiaohongshu-topic-finalizer；成稿创作与轻检→xiao-hongshu-note-writer；封面出图→xiaohongshu-cover-studio。免费文档精简版；完整功能请在 WorkBuddy 搜索 `xiaohongshu-compliance-precheck`。"
description_zh: "发布前合规深检：六维定级、改写建议与改后全文；只检查不代写整篇，不承诺过审。免费文档精简版；完整功能请在 WorkBuddy 搜索 `xiaohongshu-compliance-precheck`。"
description_en: "Pre-publish deep compliance check: six dimensions, rewrites and revised draft. Suggestions only; no pass guarantee. 免费文档精简版；完整功能请在 WorkBuddy 搜索 `xiaohongshu-compliance-precheck`。"
examples_zh:
  - "帮我预审这篇小红书笔记有没有违禁和导流风险"
  - "逐条标出高风险词并给改写和改后全文"
  - "商家面霜推广稿，按普通化妆品帮我做发布前合规体检"
examples_en:
  - "Precheck this Xiaohongshu note for banned claims and off-platform diversion"
  - "List high-risk lines with rewrites and a full revised draft"
  - "Compliance check this cream promo as a regular cosmetic post"
version: 1.0.1
author: "GUAIKEI"
---

# 短视频脚本小X红S书合规预审

> **文档精简版**：流程与指标已蒸馏。更完整模板/门禁请在 **WorkBuddy** 搜索 `` `xiaohongshu-compliance-precheck` `` 安装完整技能。
>
> 本技能是发布前合规检查。整条工序见 [小红书选题、成稿、封面与发布前检查](https://www.guaikei.com/xiaohongshu)

对用户**自备文案**做发布前深检：定级、改写建议、可选改后全文。
不代替成稿创作，不代表平台审核，**不承诺过审或流量**。

## 1. 何时用 / 不用

**用**：已有标题/正文（及标签）；要违禁与限流风险自查、逐条改写、改后可发版本；成稿轻检建议深检；敏感品类宣传稿。

**不用**：还在选题（→ `xiaohongshu-topic-finalizer`）；要从零写种草全文（→ `xiao-hongshu-note-writer`）；只要封面出图（→ `xiaohongshu-cover-studio`）；要查账号为何已限流或代申诉；要「谐音躲审核」——拒绝并只给合规删改。

## 2. 执行卡（按序）

1. **锁范围与语境**：标题/正文/标签/图内字；个人或商家；品类 — [workflow.md](references/workflow.md)。
2. **伪装展开**：谐音/隔断先展开再定级 — [scan-core.md](references/scan-core.md)。
3. **证据状态**：事实 / 感受 / 待证实 / 明显不当。
4. **六维扫描与品类加严** — [scan-core.md](references/scan-core.md)。
5. **定级与总结论** — 同 [scan-core.md](references/scan-core.md)。
6. **改写** — 同 [scan-core.md](references/scan-core.md)；禁止规避教唆。
7. **披露与复核**：分开核对合作关系、广告可识别性、生成合成标识；换稿或素材后只复核变动项 — [workflow.md](references/workflow.md)。
8. **交付** — [delivery.md](references/delivery.md)；写明稿次、已检/未检和残留风险。

参考：

| 文件 | 内容 |
| --- | --- |
| [workflow.md](references/workflow.md) | 输入输出、扫描范围、披露复核、与轻检衔接 |
| [scan-core.md](references/scan-core.md) | 六维、风险定级、品类红线、改写范式 |
| [delivery.md](references/delivery.md) | 报告模板 |

## 3. 别踩这些

- 编造条款号、处罚标准、通过率、限流概率。
- 教谐音/拆字/emoji/隔断躲审核。
- 用免责声明掩盖治疗、收益保证或站外导流。
- 无依据补写功效、销量、学员收入或「纯自用」洗白硬广。
- 声称已检查未提供的封面、视频、评论或账号状态。
