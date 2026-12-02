---
title: "MiguMusic V1.0: Full-Song Generation and Rearrangement via Dual-Codebook Modeling and Cascaded Acoustic Refinement"
date: 2026-12-02T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音乐生成"]
summary: "提出双码本音乐tokenizer DoMT与级联扩散Transformer，实现歌词+风格驱动的整曲立体声生成与重编排。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音乐生成</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#音乐生成</span> <span class="tag-pill tag-pill-soft">#扩散模型</span> <span class="tag-pill tag-pill-soft">#音频编解码</span> <span class="tag-pill tag-pill-soft">#偏好优化</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.01638</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-01</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.01638" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.01638" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出双码本音乐tokenizer DoMT与级联扩散Transformer，实现歌词+风格驱动的整曲立体声生成与重编排。
</div>

## 👥 作者与机构

**Zongcai Du** ¹ · Guilin Deng · Siyu Yang · Xin Gao · Fubo Han · Zhan Zhang · Binzhe Fu · Yunhao Wang · … 等 7 人

**机构**：咪咕音乐

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做音乐生成、音频codec与扩散渲染的研究者与工程团队阅读。建议通读，重点看 §DoMT 双码本联合训练目标（next-token + flow-matching 重建）与两级扩散（跨域重建 + 域内精修）的设计，以及复合奖励 DPO 与 rearrangement harness 的闭环流程；实验部分关注 SongBench/CMI-RM/AudioBox 复合奖励的消融与 leaderboard 对比。

## 🌍 研究背景

整曲生成需要在长序列上可预测的离散 token 与高保真立体声细节之间取得平衡：纯自回归语义 token 易预测但丢失音色与空间细节，纯声学 codec 细节丰富却难以长程建模。此前 SOTA 多为单码本语义+声学耦合方案或两阶段 pipeline，长曲结构一致性与瞬态/立体声保真度难以兼顾，且缺乏基于渲染反馈的偏好优化与可迭代重编排机制。本文要解决长序列可预测性与高保真立体声合成之间的张力。

## 💡 核心创新

1. DoMT 双码本 codec：语义流+对齐残差流，联合 next-token 与 flow-matching 重建训练
2. 共享因果 LM 并行预测双流 token
3. 两级级联 DiT：跨域重建 + 同潜空间域内精修
4. 复合奖励（SongBench/CMI-RM/AudioBox）离线 DPO
5. ABC 记谱 masked chain-of-thought 驱动的重编排 harness

## 🏗️ 模型架构

输入为歌词与风格描述文本，经共享因果语言模型并行预测语义流与残差流两路离散 token；DoMT 为双码本 codec，语义流承载音乐内容、残差流承载对齐的声学细节，训练时同时优化 next-token 预测与 flow-matching 重建。渲染阶段用两个级联扩散 Transformer：第一个做跨域重建，以双流离散 token 为条件，将噪声 flow 映射到连续立体声潜变量；第二个在同一声学潜空间内做域内精修，从加噪重建结果出发学习 flow，改善音色、瞬态与空间细节。摘要未给出参数量。

## 📚 数据集

- SongBench（评估，复合奖励与生成质量评测）
- CMI-RM（评估，奖励模型打分）
- AudioBox（评估，奖励模型打分）
- Artificial Analysis music generation leaderboard（评估，排名对比）

## 📊 实验结果

摘要未给出 SI-SDR/PESQ 类具体数值，仅报告在 Artificial Analysis 音乐生成排行榜上接近 Mureka V9.5，并说明复合奖励由 SongBench、CMI-RM、AudioBox 三路打分构成用于离线 DPO。缺少与基线的定量对比表、消融与推理效率数据，难以判断各模块的独立贡献。

## 🎯 结论与影响

最强结论是双码本对齐 + 两级扩散渲染可在整曲立体声生成上逼近 Mureka V9.5 级别系统，并以渲染反馈闭环支持 DPO 与迭代重编排。对音乐生成方向的潜在影响在于把 codec 设计、扩散渲染与偏好优化串成统一流水线；工业落地可支撑歌词驱动的整曲创作与可交互改稿工具。

## ⚠️ 局限与未解决问题

摘要仅给排行榜相对排名，无绝对指标、无消融、无推理延迟与参数量；复合奖励依赖三个外部评分器，存在奖励黑客与偏差风险；重编排 harness 的闭环效果缺乏定量评估；与 Mureka V9.5 的差距未量化。

---

<div class="paper-footer"><span>评分：7.8</span><span>原始：7.8</span><a href="/audio-paper-daily/posts/2026-12-02/">← 返回 2026-12-02 速递</a></div>
