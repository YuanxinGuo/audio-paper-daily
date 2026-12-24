---
title: "Adapting Pretrained ASR Models for Brain-to-Text Decoding"
date: 2026-12-24T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音识别"]
summary: "将预训练 Whisper 编码器-解码器适配到皮层神经信号，实现不依赖音素中间层的端到端脑到文本解码。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音识别</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#脑机接口</span> <span class="tag-pill tag-pill-soft">#语音识别</span> <span class="tag-pill tag-pill-soft">#领域自适应</span> <span class="tag-pill tag-pill-soft">#语言模型重排序</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.37829</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-22</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.37829" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.37829" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>将预训练 Whisper 编码器-解码器适配到皮层神经信号，实现不依赖音素中间层的端到端脑到文本解码。
</div>

## 👥 作者与机构

**Joseph T. Costello** ¹ · Prateeksunder C. Pinchi · Matthew S. Willsey

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合脑机接口与语音识别交叉方向的研究者阅读。方法本身是 Whisper 的领域适配，创新度有限，但可作为端到端解码的基线参考。建议重点看领域适配与辅助目标的设计，以及用 Whisper 做语言模型重排序的 WER 结果；若关注语音增强/分离则不必通读。

## 🌍 研究背景

皮层脑机接口的文本解码早期采用“音素解码器 + 语言模型”的级联架构，依赖音素这一中间潜变量层，误差会逐级累积。ASR 领域已普遍使用端到端编码器-解码器模型，编码器输出灵活潜表示、解码器直接出词。本文要解决的问题是：能否把在 680k 小时音频/文本上预训练的 Whisper 迁移到神经信号，绕开音素层，并保持与级联 SOTA 相当的 WER。

## 💡 核心创新

1. 将 Whisper 编码器-解码器迁移到皮层神经信号，去除音素中间层
2. 采用领域自适应与辅助目标联合微调
3. 用 Whisper-NEURAL 作为语言模型对候选句重排序以降低 WER

## 🏗️ 模型架构

输入为皮层神经活动特征（T15/T12 数据集），经领域适配后送入 Whisper 编码器得到潜表示，再由 Whisper 解码器直接输出词序列，形成端到端脑到文本管线。训练时结合领域自适应与辅助目标（摘要未给出具体辅助损失形式）。此外，同一模型可充当语言模型，对候选句子打分并重排序。摘要未报告参数量与具体网络细节。

## 📚 数据集

- T15（公开皮层神经信号数据集，训练/评估）
- T12（公开皮层神经信号数据集，训练/评估）

## 📊 实验结果

摘要仅说明 Whisper-NEURAL 在 T15 与 T12 两个公开数据集上与先前高性能级联架构表现相当，并称其作为语言模型重排序可进一步降低 WER，但未给出具体 WER 数值、对比基线名称或消融结果，因此无法量化提升幅度。

## 🎯 结论与影响

最强结论是：预训练 ASR 编码器-解码器可迁移到神经信号，在不依赖音素潜层的情况下达到与级联架构相当的 WER，且计算高效。这为脑到文本解码提供了端到端替代路线，也提示大规模语音预训练模型可作为神经解码的通用骨干，对低延迟植入式设备的落地有参考意义。

## ⚠️ 局限与未解决问题

摘要为会议初步结果，缺少具体 WER 数值、基线对比与消融实验；未报告推理延迟与参数量，难以支撑“计算高效”的宣称；仅在 T15/T12 两个数据集验证，跨被试与跨会话泛化未知；领域适配与辅助目标的具体设计未在摘要中说明。

---

<div class="paper-footer"><span>评分：6.0</span><span>原始：6.0</span><a href="/audio-paper-daily/posts/2026-12-24/">← 返回 2026-12-24 速递</a></div>
