---
title: "Continual Multilingual Automatic Speech Recognition Expansion via Identity-Guided Acoustic Modulation"
date: 2026-12-08T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音识别"]
summary: "冻结编码器，用双尺度注意力路由做语言识别，并以语言特定声学残差调制缓解编码器-解码器失配，实现持续多语言ASR扩展。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音识别</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#多语言ASR</span> <span class="tag-pill tag-pill-soft">#持续学习</span> <span class="tag-pill tag-pill-soft">#LoRA</span> <span class="tag-pill tag-pill-soft">#Whisper</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.10498</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-07</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.10498" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.10498" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>冻结编码器，用双尺度注意力路由做语言识别，并以语言特定声学残差调制缓解编码器-解码器失配，实现持续多语言ASR扩展。
</div>

## 👥 作者与机构

**Hong Han** ¹ · Bo-Lin Zhang · Xin Luo · Bingheng Yan · Guanquan Xu · Jianxun Jiang · Xin-Shun Xu

**机构**：山东大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做持续学习/多语言ASR的研究者阅读。值得通读，重点看 §3 的 DSA Router 与 ARM 模块设计，以及表 2 中与 CL-MASR 各 baseline 的对比和稳定性-可塑性权衡分析；若只关心方法，可先看 §3.2 与消融实验。

## 🌍 研究背景

持续多语言ASR扩展要求在加入新语言时不遗忘旧语言。现有方法多冻结编码器、只适配解码器（如 LoRA），以降低更新成本并缓解遗忘。但作者指出两个被忽视的问题：一是解码器侧语言识别（LID）在语言无关推理下会偏向声学相似的已见语言；二是声学漂移使编码器输出与预训练解码器失配。本文针对这两点提出改进。

## 💡 核心创新

1. 提出解码器无关的 Dual-Scale Attention Router，融合全局与局部时序线索做 LID
2. 提出 Similarity-Defense Dynamic Weighting 缓解易混历史语言的 LID 遗忘
3. 引入语言特定 Acoustic Residual Modulation，以身份特征为条件减小编码器-解码器失配

## 🏗️ 模型架构

输入为语音特征，主干为冻结的 Whisper 编码器（small / large-v2）。编码器输出送入解码器无关的 Dual-Scale Attention (DSA) Router，通过全局与局部双尺度注意力提取身份特征用于语言识别；SD-DW 在训练中对易混历史语言动态加权以抗 LID 遗忘。随后以路由得到的身份特征为条件，对编码器输出施加语言特定的 Acoustic Residual Modulation (ARM)，再送入基于 LoRA 的解码器完成识别。

## 📚 数据集

- CL-MASR benchmark（训练与评估，持续多语言扩展）

## 📊 实验结果

摘要仅说明在 CL-MASR benchmark 上使用 Whisper-small 与 Whisper-large-v2 进行实验，IGA 一致优于现有 SOTA 持续 MASR 方法，并保持较好的稳定性-可塑性平衡；未给出具体指标数值，故无法列出量化对比。

## 🎯 结论与影响

本文最强结论是：在冻结编码器条件下，通过身份引导的声学残差调制可同时改善 LID 准确性与编码器-解码器对齐，从而在持续多语言扩展中优于现有方法。这为持续学习 ASR 提供了路由+调制的新思路，对需要低成本增量上线新语言的工业多语言 ASR 系统有参考价值。

## ⚠️ 局限与未解决问题

摘要未给出具体指标与消融数据，难以判断各模块贡献；仅在 CL-MASR benchmark 上评估，跨基准泛化未知；未报告推理延迟与参数量开销；LID 路由在语言数持续增长时的扩展性未讨论。

---

<div class="paper-footer"><span>评分：7.2</span><span>原始：7.2</span><a href="/audio-paper-daily/posts/2026-12-08/">← 返回 2026-12-08 速递</a></div>
