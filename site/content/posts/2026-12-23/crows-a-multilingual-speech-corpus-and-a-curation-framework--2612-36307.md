---
title: "CROWS: A Multilingual Speech Corpus and a Curation Framework for Adversarially Incentivized Crowdsourcing"
date: 2026-12-23T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音数据集"]
summary: "发布16语种、约821k条（8k小时）众包语音数据集CROWS，并提出奖励激励下的数据审核与筛选框架。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">6.0</div>
<div class="score-stars">★★★☆☆</div>
<div class="score-tier">中等</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音数据集</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音数据集</span> <span class="tag-pill tag-pill-soft">#众包数据</span> <span class="tag-pill tag-pill-soft">#多语言ASR</span> <span class="tag-pill tag-pill-soft">#数据质量审核</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.36307</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-22</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.36307" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.36307" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>发布16语种、约821k条（8k小时）众包语音数据集CROWS，并提出奖励激励下的数据审核与筛选框架。
</div>

## 👥 作者与机构

**Yash Vyas** ¹

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做多语言ASR数据构建、众包数据质量控制的读者。值得浏览，重点看语言验证导致约27%可用率损失的筛选流程，以及贡献者画像级特征预测人工感知失败的分析；若只关心模型方法可略读。

## 🌍 研究背景

多语言ASR长期受限于长尾语种、口音与设备多样性数据稀缺，奖励驱动的众包采集能快速扩充说话人覆盖，但会引入偏离目标内容、敷衍朗读与高保真合成语音等对抗行为。现有公开语料多缺少来源元数据与质量审计，难以追溯激励结构对数据分布的影响。本文要解决的是：如何在大规模众包语音中系统刻画奖励机制带来的质量偏差，并给出可审计的筛选框架与数据集。

## 💡 核心创新

1. 发布16语种821k条众包语音，含来源与质量元数据
2. 提出审计友好的筛选流水线，量化语言验证约27%产出损失
3. 发现贡献者画像级活动模式比单句特征更能预测人工感知失败
4. 提供基准划分与聚合排除率，支持合成音频检测与溯源学习

## 🏗️ 模型架构

本文为数据集与筛选框架工作，非端到端网络模型。流程为：从5.47M条初始池按贡献者授权筛选 → 语言验证（识别语种与目标语种一致性）→ 内容对齐检查（偏离目标内容、敷衍朗读）→ 合成语音与质量评分 → 输出约821k条音频。每条音频附带来源元数据、预处理与质量分数、基准划分及聚合排除率；分析层面以贡献者画像级活动特征与句子级特征对比预测人工感知失败。

## 📚 数据集

- CROWS（自建，16语种，约821k条/8k小时，约46k贡献者，训练与评估基准划分）
- 初始众包池5.47M条（筛选前原始数据，用于审计分析）

## 📊 实验结果

摘要未给出ASR WER等模型指标，仅报告数据统计与筛选分析：语言验证在内容对齐前造成约27%可用产出损失；贡献者画像级活动模式预测人工感知失败的效力优于句子级特征。未报告下游ASR基线对比、合成检测准确率或推理效率数据。

## 🎯 结论与影响

最强结论是奖励驱动的众包语音质量偏差可由贡献者画像级特征有效预测，并可通过审计流水线量化。该工作为多语言ASR、合成音频检测与溯源学习提供带元数据的基准，对工业界众包语音采集的激励设计与质量门控有直接参考价值。

## ⚠️ 局限与未解决问题

缺少下游ASR与合成检测的定量基线对比，筛选阈值与人工标注一致性未详述；贡献者画像特征可能带来隐私与偏差风险；未报告筛选流水线的计算开销与可复现性细节；16语种覆盖仍偏主流，长尾语种代表性有限。

---

<div class="paper-footer"><span>评分：6.0</span><span>原始：6.0</span><a href="/audio-paper-daily/posts/2026-12-23/">← 返回 2026-12-23 速递</a></div>
