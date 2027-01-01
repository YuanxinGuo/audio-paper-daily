---
title: "Robust Streaming ASR with Decoupled Separation and Recognition"
date: 2027-01-01T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音识别"]
summary: "提出解耦的在线分离前端与仅用干净语音训练的流式ASR后端，在LibriSpeech、CHiME-4、LibriCSS上优于多条件训练基线。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero hero-focus">
<div class="hero-score">
<div class="score-num">7.8</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前50%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音识别</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音分离</span> <span class="tag-pill tag-pill-soft">#流式ASR</span> <span class="tag-pill tag-pill-soft">#语音增强</span> <span class="tag-pill tag-pill-soft">#鲁棒性</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.49410</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-30</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.49410" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.49410" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出解耦的在线分离前端与仅用干净语音训练的流式ASR后端，在LibriSpeech、CHiME-4、LibriCSS上优于多条件训练基线。
</div>

## 👥 作者与机构

**Yufeng Yang** ¹ · Cheng Yu · Vahid Ahmadi Kalkhorani · DeLiang Wang

**机构**：俄亥俄州立大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做鲁棒流式ASR与前端-后端联合系统的研究者阅读。建议通读，重点看解耦框架的接口设计、CHiME-4与LibriCSS上的WER对比表，以及前端分离质量对后端识别的影响分析；可先看方法总览图与实验主表，再回看消融。

## 🌍 研究背景

真实场景流式ASR需同时应对背景噪声、混响与干扰说话人。常见做法是多条件训练（MCT），将带噪/混响数据混入训练集，但需要大规模多条件数据，且会损害干净语音上的识别性能。另一类做法是级联前端增强/分离与后端ASR，但往往需要联合微调或任务特定重训练。本文要解决的是：能否用在线分离前端加仅用干净语音训练的流式ASR后端，在不做MCT的情况下获得鲁棒流式识别。

## 💡 核心创新

1. 解耦在线分离前端与流式ASR后端，后端仅用干净语音训练
2. 避免MCT与任务特定重训练，保持模块化可替换
3. 在LibriSpeech/CHiME-4/LibriCSS上系统对比MCT基线
4. 验证框架可泛化到大型预训练语音模型

## 🏗️ 模型架构

输入为含噪/混响/多说话人混合语音流；前端采用在线语音分离模块，以流式方式输出增强或分离后的单路语音；后端为流式ASR模型，仅用干净语音训练，接收前端输出并输出转录文本。整体为级联式解耦结构，前端与后端独立训练、通过音频接口连接，因此可替换为大型预训练语音模型。摘要未给出具体网络名、参数量或特征维度。

## 📚 数据集

- LibriSpeech（评估，干净语音识别）
- CHiME-4（评估，噪声与混响鲁棒性）
- LibriCSS（评估，重叠说话人场景）

## 📊 实验结果

摘要仅给出定性结论：解耦框架在LibriSpeech、CHiME-4与LibriCSS上一致优于基于MCT的流式ASR基线，并可泛化到大型预训练语音模型。摘要未提供具体WER数值、消融实验、推理延迟或前端分离指标，因此无法列出定量对比表。

## 🎯 结论与影响

最强结论是：用在线分离前端加干净语音训练的流式ASR后端，可在不做MCT的情况下稳定优于MCT基线。这为鲁棒流式ASR提供模块化路线，后续研究可分别优化前端与后端而无需联合重训练；工业上便于复用现有干净语音ASR模型并快速替换前端。

## ⚠️ 局限与未解决问题

摘要未给出具体WER、前端分离指标（如SI-SDR）、推理延迟与参数量，缺少消融与误差传播分析；未说明前端分离错误对后端识别的影响，也未报告与端到端联合训练方法的对比。数据集以英文朗读与会议场景为主，跨语言与真实远场泛化性待验证。

---

<div class="paper-footer"><span>评分：7.8</span><span>原始：6.8</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2027-01-01/">← 返回 2027-01-01 速递</a></div>
