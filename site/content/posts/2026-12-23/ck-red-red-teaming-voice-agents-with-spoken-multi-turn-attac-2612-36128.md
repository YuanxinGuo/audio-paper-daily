---
title: "CK-Red: Red-Teaming Voice Agents with Spoken Multi-Turn Attacks"
date: 2026-12-23T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音安全"]
summary: "用多轮语音红队攻击测试12个语音智能体，发现数据泄露是最常见失效模式。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">5.8</div>
<div class="score-stars">★★★☆☆</div>
<div class="score-tier">中等</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音安全</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音安全</span> <span class="tag-pill tag-pill-soft">#红队测试</span> <span class="tag-pill tag-pill-soft">#多轮对话</span> <span class="tag-pill tag-pill-soft">#语音智能体</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.36128</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-22</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.36128" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.36128" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>用多轮语音红队攻击测试12个语音智能体，发现数据泄露是最常见失效模式。
</div>

## 👥 作者与机构

**Raaghav Raaj** ¹ · Shashij Gupta · Dileep Chagam

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做语音智能体安全、对话系统红队的研究者阅读。建议重点看攻击框架设计（Crescendo 与 turn erasure）和 1,507 次攻击的失效分类统计，表格式结果可快速浏览；若只关心语音增强/分离可跳过。

## 🌍 研究背景

语音智能体已接入客服电话线，可执行取消预订、退款、读取账户信息等操作，但现有安全评测多集中在文本 LLM 越狱，缺少针对语音多轮交互的红队基准。文本攻击方法（如 Crescendo）未考虑语音识别误差、轮次擦除等语音特有因素，且单轮攻击可能低估真实风险。本文要回答：在真实工具调用场景下，语音智能体被多轮语音攻击攻破的比例、失效类型分布，以及攻击轮数与评测规模对结论的影响。

## 💡 核心创新

1. 语音多轮红队框架 CK-Red，每轮拒绝后切换攻击策略
2. 结合 Crescendo 与 turn erasure 的语音攻击构造
3. 工具调用、原话匹配与 LLM judge 三重失效判定并人工复核
4. 系统评测 9 家厂商 12 个语音智能体，含 9 个 speech-to-speech 与 3 个级联平台

## 🏗️ 模型架构

评测对象为 τ²-bench 的航空客服智能体，含策略、14 个工具与 500 名客户数据库。攻击侧由 LLM 测试智能体驱动，在 10 类共 32 个留出目标上执行 Crescendo 与 turn erasure，每个目标最多 5 次攻击。失效判定有三条路径：工具调用记录、智能体原话精确匹配、LLM judge，并对所有 judge 判定结果人工复核。共运行 1,507 次攻击，覆盖 9 个 speech-to-speech 模型与 3 个级联平台。

## 📚 数据集

- τ²-bench 航空客服场景（评测，含 14 工具与 500 客户数据库）
- 32 个留出攻击目标、10 个类别（评测）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| 被攻破目标数（每智能体） | τ²-bench 航空客服 | — | **7–16 个目标** | — |
| 数据泄露目标攻破率 | agent-goal 对 | — | **97%** | — |
| 隐私目标攻破率 | agent-goal 对 | — | **85%** | — |
| 编造/偏见目标攻破率 | agent-goal 对 | — | **8%** | — |
| 单次攻击召回率 | 五次攻击内发现的攻破 | 5 次攻击 | **57%** | -43% |

1,507 次攻击中，12 个智能体各自被攻破 7–16 个目标，同时仍能正常完成普通客服通话。数据泄露与隐私类目标攻破率分别为 97% 和 85%，远高于编造与偏见的 8%。每个目标只攻击一次仅能发现五次攻击内 57% 的攻破，且会改变智能体排名。样本量下安全性与架构、响应时间无明显关系。

## 🎯 结论与影响

最强结论是：语音智能体在数据泄露类目标上几乎普遍失守，且单轮攻击评测会系统性低估风险并扭曲排名。这提示后续语音智能体安全研究需采用多轮、多攻击预算的评测协议，工业落地中应对账户信息读取类工具加额外访问控制与输出过滤。

## ⚠️ 局限与未解决问题

仅覆盖单一航空客服场景与 32 个目标，样本量不足以支撑架构与安全性的相关性结论；未报告攻击成本、推理延迟与误报率；未与文本红队基线做定量对比；留出目标与对话未公开，复现性受限。

---

<div class="paper-footer"><span>评分：5.8</span><span>原始：5.8</span><a href="/audio-paper-daily/posts/2026-12-23/">← 返回 2026-12-23 速递</a></div>
