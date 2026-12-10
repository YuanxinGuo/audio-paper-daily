---
title: "A Wavelet-Domain Multichannel Noise Suppression Framework for Distributed Acoustic Sensing"
date: 2026-12-10T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音增强"]
summary: "提出小波域多通道分布式声学传感降噪框架，并在两条海底光缆实测数据上验证噪声抑制与波形相干性提升。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero hero-focus">
<div class="hero-score">
<div class="score-num">7.0</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">中等</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音增强</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音增强</span> <span class="tag-pill tag-pill-soft">#小波变换</span> <span class="tag-pill tag-pill-soft">#多通道降噪</span> <span class="tag-pill tag-pill-soft">#分布式声学传感</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.14498</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-09</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.14498" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.14498" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出小波域多通道分布式声学传感降噪框架，并在两条海底光缆实测数据上验证噪声抑制与波形相干性提升。
</div>

## 👥 作者与机构

**Jiawei Luo** ¹ · Ekhiñe Irurozki · Élie Awwad

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做分布式声学传感（DAS）信号处理与多通道降噪的研究者阅读。若关注语音增强方法迁移，可重点看小波域多通道处理的具体设计（§方法）与两条海底光缆的实测结果；若关注语音任务本身，本文相关性有限，建议快速浏览摘要与实验结论即可。

## 🌍 研究背景

分布式声学传感（DAS）利用光纤作为密集传感阵列，可长距离、低成本采集声学信号，但实测数据受环境噪声、通道间不一致与低信噪比困扰。传统降噪多依赖单通道滤波或简单多通道平均，难以在抑制噪声的同时保持波形相干性。本文针对海底光缆 DAS 记录，提出小波域多通道降噪框架，目标是在压制噪声的同时提升多通道波形的相干性。

## 💡 核心创新

1. 小波域多通道 DAS 降噪框架
2. 联合噪声抑制与波形相干性增强
3. 在两条海底光缆实测数据上验证

## 🏗️ 模型架构

摘要未给出网络结构细节。整体流程为：多通道 DAS 原始记录 → 小波域变换 → 多通道联合降噪处理 → 小波逆变换重建波形。框架强调在变换域内利用通道间相关性抑制噪声，并提升重建波形的相干性。摘要未提及主干网络类型、参数量或具体模块名。

## 📚 数据集

- 两条海底光缆实测 DAS 数据（评估）

## 📊 实验结果

摘要仅给出定性结论：实验表明该框架能抑制噪声并增强波形相干性，未报告 SI-SDR、PESQ、WER 等定量指标，也未给出与基线方法的数值对比。

## 🎯 结论与影响

本文最强结论是小波域多通道处理可在海底光缆 DAS 实测数据上同时实现噪声抑制与相干性提升。这为 DAS 信号预处理提供了可参考的变换域多通道思路，对海底光缆监测等工程应用有潜在价值，但尚缺定量评估支撑。

## ⚠️ 局限与未解决问题

摘要未给出任何定量指标、基线对比与消融实验，难以判断相对现有方法的实际增益；仅在两条光缆数据上验证，泛化性未知；未报告计算开销与实时性；与语音增强主流方法（如 BSRNN、Conformer）缺少对照。

---

<div class="paper-footer"><span>评分：7.0</span><span>原始：6.0</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-10/">← 返回 2026-12-10 速递</a></div>
