---
title: "Encode, Mix, then Read: An Adapted Token-Pruning Strategy for Encoder-Free Omnimodal LLMs"
date: 2026-12-22T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#多模态大模型"]
summary: "针对无编码器全模态大模型，提出免训练token剪枝策略，联合考虑模态顺序与深度分配，约一半算力保持近稠密精度。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#多模态大模型</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#Token剪枝</span> <span class="tag-pill tag-pill-soft">#无编码器架构</span> <span class="tag-pill tag-pill-soft">#音视频理解</span> <span class="tag-pill tag-pill-soft">#推理加速</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.33695</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-20</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.33695" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.33695" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>针对无编码器全模态大模型，提出免训练token剪枝策略，联合考虑模态顺序与深度分配，约一半算力保持近稠密精度。
</div>

## 👥 作者与机构

**Hugo Malard** ¹ · Michel Olvera · Prem Seetharaman · Slim Essid · Gaël Richard · Juan Pablo Bello · Stéphane Lathuilière

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做多模态LLM推理加速与token压缩的研究者阅读。建议通读，重点看模态顺序对因果信息流影响的分析，以及深度相关token分配的实验部分；可先看方法章节的剪枝策略定义与主实验表，再对照消融验证两项设计各自的贡献。

## 🌍 研究背景

无编码器全模态模型用单一共享网络同时处理音视频与语言，端到端适配感知特征，省去独立模态编码器。但原始音频与视觉token序列很长，推理开销大。现有token剪枝方法假设输入是预编码特征且存在清晰的编码器边界，而无编码器模型两者都不具备，直接套用会失效。本文要解决的是：在无编码器设定下如何设计有效的token剪枝，以改善精度-算力权衡。

## 💡 核心创新

1. 指出剪枝需联合考虑模态顺序对因果信息流的影响
2. 提出深度相关的token分配策略，跟随token角色变化
3. 免训练剪枝流程，可直接迁移现有剪枝方法到无编码器模型

## 🏗️ 模型架构

输入为原始音频与视觉token序列，直接送入共享的无编码器全模态主干（音视频与语言共用同一模型），不设独立模态编码器。方法在推理阶段插入免训练剪枝：先按模态顺序组织token以控制因果信息流，再按网络深度分层设定token保留比例，使浅层与深层采用不同分配。输出为剪枝后序列经主干得到的多模态理解结果，摘要未给出参数量。

## 📊 实验结果

摘要仅给出总体结论：在约一半计算成本下保持接近稠密模型的精度，并说明该发现可让现有剪枝方法更有效地适配无编码器模型。摘要未提供具体数据集、指标数值或消融表格，因此无法列出定量对比。

## 🎯 结论与影响

最强结论是：无编码器全模态模型的剪枝必须联合考虑模态顺序与深度相关token分配，可在约一半算力下维持近稠密精度。这为无编码器架构的推理加速提供了免训练基线，也提示后续剪枝研究需重新审视编码器边界假设；对工业落地意味着长音视频序列的部署成本可显著下降。

## ⚠️ 局限与未解决问题

摘要未给出具体数据集、指标与算力测量方式，缺少与稠密模型及现有剪枝方法的定量对比；免训练策略在更复杂任务或更长序列上的泛化性未知；未报告延迟、显存等实际部署指标，也未说明剪枝比例选择的敏感性。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-22/">← 返回 2026-12-22 速递</a></div>
