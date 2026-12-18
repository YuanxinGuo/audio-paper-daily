---
title: "Ungrounded Spans and Unverified Claims: Auditing and Aligning Explain-then-Decide Models for Partial Audio Deepfake Detection"
date: 2026-12-18T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频深度伪造检测"]
summary: "审计解释-决策式音频语言模型的部分伪造检测，发现时间戳不可靠，并用GRPO与反事实监督对齐定位与验证。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">7.8</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音频深度伪造检测</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#音频深度伪造检测</span> <span class="tag-pill tag-pill-soft">#部分伪造定位</span> <span class="tag-pill tag-pill-soft">#音频语言模型</span> <span class="tag-pill tag-pill-soft">#GRPO对齐</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.28147</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-17</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">🔥 强烈推荐通读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.28147" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.28147" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>审计解释-决策式音频语言模型的部分伪造检测，发现时间戳不可靠，并用GRPO与反事实监督对齐定位与验证。
</div>

## 👥 作者与机构

**Yunlong Wang** ¹ · Zengqiang Shang · Li Wang · Pengyuan Zhang

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做音频深度伪造检测、可解释性与RLHF对齐的研究者。建议通读，重点看§3的线性探针与配对反事实测试设计、§4的GRPO+反事实两阶段训练，以及表2中IoU与配对排序准确率的对比；可复现其配对测试协议作为评估补充。

## 🌍 研究背景

部分语音深度伪造检测（PartialSpoof）要求同时给出伪造分数与编辑区间，但现有指标（EER、AUC）只评话语级判别，不检验模型报告的位置是否真实。此前VeriSpoof、ThinkOmni等解释-决策式音频语言模型在PartialSpoof上分数尚可，却可能给出与真实编辑无关的时间戳。本文要回答：这些模型是否真能识别报告位置与实际编辑的错配，并如何通过训练修正。

## 💡 核心创新

1. 用线性探针审计音频token表示，揭示定位与判别解耦
2. 提出配对反事实测试：同段伪造插入两位置，要求匹配声明得分更高
3. 两阶段对齐：GRPO做定位，反事实监督做声明验证
4. 冻结声学编码器，仅训练低秩适配器，成本可控

## 🏗️ 模型架构

输入为语音波形经冻结声学编码器得到的音频token序列，与文本提示拼接送入音频语言模型（VeriSpoof / ThinkOmni）。第一阶段用GRPO对低秩适配器做强化学习，奖励基于预测编辑区间与真实区间的定位重叠；第二阶段加入反事实监督，构造声明区间与真实编辑错配的样本，训练模型对错配声明给出更低伪造分数。输出为话语级伪造分数与时间戳区间声明。

## 📚 数据集

- PartialSpoof（训练与评估，说话人无关划分）
- ADD 2023 Track 2 子集（零样本评估）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| mean IoU | PartialSpoof | VeriSpoof 0.177 | **0.438** | +0.261 |
| 配对排序准确率 | PartialSpoof | VeriSpoof 12.5% | **98.0%** | +85.5% |
| 配对排序准确率 | PartialSpoof | ThinkOmni 84.5%（对齐后） | **84.5%** | — |
| 配对排序准确率 | ADD 2023 Track 2 子集 | VeriSpoof 2.0% / ThinkOmni 3.0% | **84.0%** | +82.0% / +81.0% |

GRPO使VeriSpoof的mean IoU从0.177升至0.438，但两模型仍接受全部488条错位声明；反事实训练后错位接受数降至60（VeriSpoof）与190（ThinkOmni）。两阶段对齐在保持或降低话语级EER的同时提升定位，配对排序准确率VeriSpoof由12.5%升至98.0%，ThinkOmni达84.5%；ADD 2023 Track 2零样本达84.0%。

## 🎯 结论与影响

最强结论是：解释-决策式音频语言模型的定位声明与判别分数可被解耦，需显式验证声明区间；两阶段GRPO+反事实对齐能显著修复该问题。这为部分伪造检测提供了新的评估协议（配对反事实测试），对工业界部署可解释伪造检测系统有直接参考价值。

## ⚠️ 局限与未解决问题

仅审计两个模型，未覆盖更多音频语言模型；反事实训练后ThinkOmni仍接受190条错位声明，未完全解决；未报告推理延迟与适配器参数量；ADD 2023仅用子集且未与专用检测器对比；配对测试依赖合成插入，真实部分伪造分布可能不同。

---

<div class="paper-footer"><span>评分：7.8</span><span>原始：7.8</span><a href="/audio-paper-daily/posts/2026-12-18/">← 返回 2026-12-18 速递</a></div>
