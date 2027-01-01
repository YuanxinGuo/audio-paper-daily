---
title: "Serbian Parliament 2013-2022: 2,150.7 Hours of Speech with the Time of Every Word and Every Letter"
date: 2027-01-01T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音识别"]
summary: "发布2150.7小时塞尔维亚议会语音语料，含逐词逐字母时间戳，可与ParlaSpeech合并使用。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">5.5</div>
<div class="score-stars">★★★☆☆</div>
<div class="score-tier">中等</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音识别</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语料库构建</span> <span class="tag-pill tag-pill-soft">#强制对齐</span> <span class="tag-pill tag-pill-soft">#议会语音</span> <span class="tag-pill tag-pill-soft">#低资源语言</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.49429</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-30</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.49429" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.49429" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>发布2150.7小时塞尔维亚议会语音语料，含逐词逐字母时间戳，可与ParlaSpeech合并使用。
</div>

## 👥 作者与机构

**Dejan Čugalj** ¹

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做低资源语言 ASR、议会语音语料构建与强制对齐的研究者。值得浏览而非通读：重点看语料筛选与95%词对齐阈值的设计、CAWN Etalon Aligner 的无模型对齐流程，以及被剔除283.2小时的原因分析。

## 🌍 研究背景

塞尔维亚语属于低资源语言，议会语音因有官方速记文本而成为构建大规模标注语料的常用来源，此前已有 ParlaSpeech 与 ParlaMint 等语料。但现有语料在时间跨度、说话人标注与细粒度时间戳上仍不完整，且速记文本与真实发音（尤其主席的程序性发言）存在系统性偏差，直接对齐会引入错误。本文旨在补充2013–2022年议会语音，提供逐词逐字母时间戳，并明确记录被剔除数据的原因与规模。

## 💡 核心创新

1. 补充2150.7小时议会语音，列结构与ParlaSpeech兼容可合并
2. 用CAWN Etalon Aligner实现无训练模型、无GPU的逐词逐字母对齐
3. 以整日95%词对齐率为准入门槛，过滤低质片段
4. 系统报告剔除的283.2小时及主席发言等偏差来源

## 🏗️ 模型架构

输入为419个议事日的议会音频与官方速记文本（或ParlaMint文本），按议事日期配对。对齐采用 CAWN Etalon Aligner（ECA），该对齐器不依赖训练模型与GPU，输出每个词与每个字母的起止时间。流程上先对整日音频做全局对齐，仅当投票环节之外的词有至少95%成功对齐时才保留该日；随后进行说话人数据修正与质量检查。最终产出457,865个片段，共2,150.7小时，字段与ParlaSpeech保持一致。

## 📚 数据集

- 塞尔维亚国民议会语音（2013-08-30至2022-12-26，419个议事日，2150.7小时，本文构建）
- ParlaSpeech（对照/可合并使用的既有语料）
- ParlaMint（部分日期的文本来源）

## 📊 实验结果

摘要未给出 SI-SDR、WER、PESQ 等模型性能指标，本文为语料发布类工作。给出的量化信息为：共2,150.7小时、457,865个片段、419个议事日；剔除283.2小时，其中最大部分为主席的程序性发言；准入条件为投票外词对齐率≥95%。另报告了发布集上的检查项与说话人数据修正，但未列出具体数值。

## 🎯 结论与影响

本文最强结论是提供了一个与ParlaSpeech字段兼容、带逐词逐字母时间戳的2150.7小时塞尔维亚议会语音集，并透明披露剔除数据。该资源可直接用于低资源塞尔维亚语ASR训练与细粒度对齐研究，也提示议会语料构建中主席发言等程序性内容需单独处理。对工业落地而言，可作为塞尔维亚语语音识别与说话人建模的补充训练数据。

## ⚠️ 局限与未解决问题

作为资源论文，缺少下游ASR基线实验来验证语料增益；对齐质量仅以95%词对齐率作门槛，未报告时间戳精度（如边界误差）或人工抽检结果；剔除的283.2小时未提供可复现的筛选脚本细节；说话人标注修正的规模与错误率未量化；未说明许可与隐私处理。

---

<div class="paper-footer"><span>评分：5.5</span><span>原始：5.5</span><a href="/audio-paper-daily/posts/2027-01-01/">← 返回 2027-01-01 速递</a></div>
