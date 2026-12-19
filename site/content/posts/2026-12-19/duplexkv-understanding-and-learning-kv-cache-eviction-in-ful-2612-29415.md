---
title: "DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models"
date: 2026-12-19T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音对话系统"]
summary: "分析全双工语音模型KV缓存内容特性，提出L0-Gate与JET调优的DuplexKV驱逐策略，在打断任务上优于现有策略。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音对话系统</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#KV缓存驱逐</span> <span class="tag-pill tag-pill-soft">#全双工语音对话</span> <span class="tag-pill tag-pill-soft">#L0正则化</span> <span class="tag-pill tag-pill-soft">#模型压缩</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.29415</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-17</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.29415" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.29415" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>分析全双工语音模型KV缓存内容特性，提出L0-Gate与JET调优的DuplexKV驱逐策略，在打断任务上优于现有策略。
</div>

## 👥 作者与机构

**Jungwon Choi** ¹ · Saehoon Kim · Byungseok Roh · Juho Lee

**机构**：韩国科学技术院

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做全双工语音对话系统、长会话推理加速与KV缓存压缩的研究者阅读。建议重点看缓存内容分析（token丢失代价与说话人归属）与JET部分，先看Full-Duplex-Bench打断任务的结果表，再对照L0-Gate的联合训练细节。

## 🌍 研究背景

全双工语音对话模型同时听与说，双方每一音频帧都会向KV缓存追加状态，缓存随会话时长线性增长，静音期间也在膨胀。现有KV驱逐策略（如基于recency与累积attention的启发式）假设token重要性只由时间与注意力决定，但本文分析MiniCPM-o 4.5与Raon-SpeechChat发现，丢失代价还取决于内容与token属于用户还是agent；且预算下驱逐可能让模型抢话但回复内容空洞，next-token loss对此追踪不佳。

## 💡 核心创新

1. 揭示KV缓存丢失代价依赖内容与说话人归属，而非仅recency/attention
2. 提出轻量L0-Gate与backbone在固定缓存预算下联合训练，L0正则化控制保留量
3. 推理时融合attention与recency的混合驱逐打分
4. 提出JET，用LLM judge对生成回复的判定来调优gate，弥补token级loss盲区

## 🏗️ 模型架构

输入为全双工对话的音频帧序列，经backbone（MiniCPM-o 4.5 / Raon-SpeechChat）产生逐帧KV状态。在缓存侧引入轻量L0-Gate模块，对每个KV条目输出保留门控，与backbone在固定缓存预算下联合训练，目标含L0正则项以稀疏化保留集合；推理时门控分数与attention累积、recency分数组合决定驱逐。JET阶段冻结backbone，用LLM judge对模型在驱逐条件下实际生成回复的判定作为奖励微调gate。摘要未给出参数量。

## 📚 数据集

- Full-Duplex-Bench（评估，用户打断任务）
- MiniCPM-o 4.5 与 Raon-SpeechChat 上的长会话对话（分析/评估）

## 📊 实验结果

摘要未给出具体数值指标，仅定性说明：在Full-Duplex-Bench用户打断任务上，DuplexKV+JET在两个backbone上均取得现有驱逐策略中最高的judge分数，小预算下仍几乎响应所有打断，且会话越长优势越明显。缺少SI-SDR/PESQ类数值与消融数据。

## 🎯 结论与影响

最强结论是：KV驱逐的重要性应结合内容与说话人归属，并用生成回复级judge信号而非token级loss来调优，可在小缓存预算下维持全双工打断响应。这为长会话全双工语音模型的推理内存控制提供了新视角，对端侧部署长时对话有直接意义。

## ⚠️ 局限与未解决问题

仅在一个任务（用户打断）上评估，缺少ASR WER、回复质量MOS等指标；未报告推理延迟与显存节省的定量数据；JET依赖LLM judge，成本与judge偏差未分析；L0-Gate需与backbone联合训练，迁移到其他模型的开销未讨论。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-19/">← 返回 2026-12-19 速递</a></div>
