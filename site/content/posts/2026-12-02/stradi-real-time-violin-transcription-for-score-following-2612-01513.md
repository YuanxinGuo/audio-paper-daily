---
title: "STRAdi: Real-Time Violin Transcription for Score Following"
date: 2026-12-02T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音乐转录"]
summary: "提出全因果流式小提琴转录模型 STRAdi，配合符号跟踪器实现实时乐谱跟随，性能接近非因果离线版本。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">7.2</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音乐转录</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#音乐转录</span> <span class="tag-pill tag-pill-soft">#乐谱跟随</span> <span class="tag-pill tag-pill-soft">#流式推理</span> <span class="tag-pill tag-pill-soft">#因果模型</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.01513</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-01</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.01513" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.01513" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出全因果流式小提琴转录模型 STRAdi，配合符号跟踪器实现实时乐谱跟随，性能接近非因果离线版本。
</div>

## 👥 作者与机构

**Sein Lee** ¹ · Jiyun Park · Juhan Nam

**机构**：韩国科学技术院

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做音乐信息检索（MIR）、实时音乐交互、流式音频建模的研究者与工程人员阅读。值得通读，重点看 §3 的因果架构设计与 §4 的 transcribe-and-track 流水线，以及小提琴静音段鲁棒性实验表。若只关心流式建模，可先看因果性约束如何影响转录精度那一节。

## 🌍 研究背景

自动音乐转录（AMT）与乐谱跟随在钢琴上已有大量工作，CRNN/Transformer 类离线模型在 MAPS、MAESTRO 上达到较好精度。但小提琴因弱起音、颤音与滑音造成的连续音高变化、训练数据稀缺、合奏中频繁静音而研究不足；现有小提琴转录模型多为离线非因果处理，无法用于实时跟随场景。本文要解决的是在严格因果约束下实现可流式推理的小提琴转录，并与符号跟踪器组合成实时乐谱跟随流水线。

## 💡 核心创新

1. 全因果流式小提琴转录模型 STRAdi，支持逐帧在线推理
2. 针对弱起音与连续音高变化设计因果转录主干
3. transcribe-and-track 流水线：转录结果驱动符号跟踪器
4. 对小提琴静音段更鲁棒的跟踪策略

## 🏗️ 模型架构

输入为流式音频帧特征（推测为 CQT/梅尔类频谱），主干为严格因果的序列模型（摘要未指明具体网络名，应为因果卷积/因果注意力结构），逐帧输出音高与起音（onset）后验，再经阈值与后处理得到音符事件序列；转录结果送入符号跟踪器与乐谱做对齐，输出当前演奏位置。摘要未给出参数量与具体模块名。

## 📚 数据集

- 摘要未指明具体训练数据集
- 摘要未指明具体评估数据集

## 📊 实验结果

摘要仅给出定性结论：STRAdi 在严格因果条件下与离线非因果对应模型性能相当；transcribe-and-track 流水线相比基于音频的基线跟踪器更鲁棒，尤其在小提琴静音段落上优势明显。摘要未提供 SI-SDR、F1、WER 等具体数值，也无消融与效率指标。

## 🎯 结论与影响

最强结论是严格因果的流式小提琴转录可接近离线非因果模型，且转录驱动的符号跟踪显著提升静音段鲁棒性。这为实时乐谱跟随与音乐人机交互提供了可行路径，对实时伴奏、智能谱面翻页等落地场景有直接意义。

## ⚠️ 局限与未解决问题

摘要未给出任何定量指标、数据集规模与推理延迟，难以判断实时性与精度折衷；缺少与非因果基线之外的强 AMT 系统对比；小提琴静音段鲁棒性仅定性描述，无消融验证各模块贡献；训练数据稀缺问题是否缓解未说明。

---

<div class="paper-footer"><span>评分：7.2</span><span>原始：7.2</span><a href="/audio-paper-daily/posts/2026-12-02/">← 返回 2026-12-02 速递</a></div>
