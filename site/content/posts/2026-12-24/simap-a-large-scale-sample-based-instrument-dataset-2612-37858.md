---
title: "SIMAP: A Large-Scale Sample-Based Instrument Dataset"
date: 2026-12-24T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频数据集"]
summary: "发布97,494个基于采样的MIDI可控乐器数据集SIMAP，含快速渲染接口，并验证其训练乐器识别模型的泛化性。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">6.8</div>
<div class="score-stars">★★★☆☆</div>
<div class="score-tier">前50%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音频数据集</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#乐器识别</span> <span class="tag-pill tag-pill-soft">#音频合成</span> <span class="tag-pill tag-pill-soft">#数据增强</span> <span class="tag-pill tag-pill-soft">#音乐信息检索</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.37858</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-22</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.37858" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.37858" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>发布97,494个基于采样的MIDI可控乐器数据集SIMAP，含快速渲染接口，并验证其训练乐器识别模型的泛化性。
</div>

## 👥 作者与机构

**Haokun Tian** ¹ · Stefan Lattner · Charalampos Saitis

**机构**：伦敦玛丽女王大学 · 索尼计算机科学实验室

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做音乐信息检索、乐器识别与音频数据构建的研究者阅读。建议重点看数据集构建与去重流程、三个子集划分，以及表格式的跨数据集覆盖度对比和同乐器检索实验；若关注训练管线，可看合成接口的渲染效率说明。

## 🌍 研究背景

乐器识别与音频机器学习长期依赖NSynth、Synth1B1等合成或采样数据集，但现有数据在乐器种类、音色多样性和真实采样覆盖上有限，模型跨数据集泛化差。此前工作多以单一数据集训练并在同分布测试，缺少对数据分布覆盖度的系统比较。本文构建大规模采样乐器数据集SIMAP，并提供可在线渲染的合成接口，旨在提升乐器识别模型在未见数据上的泛化能力。

## 💡 核心创新

1. 构建97,494个采样乐器的MIDI可控数据集
2. 提供SoundFont/SFZ快速渲染Python接口
3. 设计GM、文本验证、世界乐器三个子集
4. 用覆盖度与同乐器检索验证数据价值

## 🏗️ 模型架构

数据集本身不涉及深度网络架构。数据来自Musical Artifacts平台，经滤波与去重后得到97,494个采样乐器及标签，划分为train/validation/test，并给出General MIDI（4,212）、文本标签验证（6,904）和世界乐器（128）三个子集。合成接口支持SoundFont与SFZ格式，可在训练中实时渲染音频。评估时用统一训练配方分别以SIMAP和NSynth训练乐器身份推断模型，在RWC Instruments Database上做同乐器检索。

## 📚 数据集

- SIMAP（训练/验证/测试，97,494个采样乐器）
- NSynth（对比训练集）
- RWC Instruments Database（评估，未见数据）
- Synth1B1、FSD50K（分布覆盖度对比）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| mAP | RWC Instruments Database（同乐器检索） | NSynth训练模型 15.4% | **SIMAP训练模型 20.5%** | +5.1% |

摘要报告SIMAP在覆盖NSynth、Synth1B1和FSD50K方面排名第一，对RWC Instruments Database覆盖排名第二。统一训练配方下，SIMAP训练模型在RWC同乐器检索mAP为20.5%，NSynth为15.4%，提升5.1个百分点。摘要未给出消融、推理延迟或参数量等细节。

## 🎯 结论与影响

SIMAP以近十万采样乐器规模和可实时渲染接口，提供了比NSynth更具覆盖度的训练数据；同乐器检索mAP提升5.1个百分点说明其跨数据集泛化价值。该数据集可支持乐器识别、音频合成及感知实验，对工业界构建音色检索与音乐生成管线有直接的数据基础意义。

## ⚠️ 局限与未解决问题

摘要未说明去重与标签质量控制细节，世界乐器子集仅128个，规模偏小；覆盖度比较依赖特定特征空间，可能受度量选择影响；仅报告一个检索任务，缺少消融与推理效率数据；数据来源平台可能存在许可与偏差问题。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-24/">← 返回 2026-12-24 速递</a></div>
