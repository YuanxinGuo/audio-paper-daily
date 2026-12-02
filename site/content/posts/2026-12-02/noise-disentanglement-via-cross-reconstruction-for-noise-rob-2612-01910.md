---
title: "Noise Disentanglement via Cross-Reconstruction for Noise-Robust Speaker Verification"
date: 2026-12-02T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音增强"]
summary: "提出交叉重建框架CRND，用两个轻量编码器分别编码含噪语音与注入噪声，通过跨视图重建与多视图对比损失实现噪声解耦，提升噪声鲁棒说话人确认。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero hero-focus">
<div class="hero-score">
<div class="score-num">8.2</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音增强</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#说话人确认</span> <span class="tag-pill tag-pill-soft">#噪声解耦</span> <span class="tag-pill tag-pill-soft">#对比学习</span> <span class="tag-pill tag-pill-soft">#语音增强</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.01910</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-01</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.01910" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.01910" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出交叉重建框架CRND，用两个轻量编码器分别编码含噪语音与注入噪声，通过跨视图重建与多视图对比损失实现噪声解耦，提升噪声鲁棒说话人确认。
</div>

## 👥 作者与机构

**Chong-Xin Gan** ¹ · Youzhi Tu · Zhe Li · Zezhong Jin · Lishi Zuo · Man-Wai Mak · Peter Bell · Kong Aik Lee

**机构**：香港理工大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做噪声鲁棒说话人确认与前端增强解耦的研究者阅读。建议重点看§3的交叉重建机制与多视图对比损失设计，以及表2的跨噪声条件对比；若关注前端增强与后端任务联合优化，值得通读。

## 🌍 研究背景

噪声鲁棒说话人确认传统上依赖前端语音增强模块（预训练或联合训练）先降噪再提取说话人嵌入，但增强可能损伤说话人线索。近期双分支架构通过辅助自重建任务解耦说话人信息与噪声，然而自重建不显式阻止噪声分支保留说话人信息，形成捷径，削弱解耦效果。本文要解决这一信息泄漏问题。

## 💡 核心创新

1. 提出交叉重建CRND框架，用另一视图的噪声表示重建本视图输入
2. 双轻量编码器分别编码含噪语音与注入噪声，强制语音编码器保留跨视图共享说话人信息
3. 引入多视图对比目标，提升含噪视图间嵌入一致性并增强类间分离

## 🏗️ 模型架构

输入为同一语音段的两个独立增强视图及其对应注入噪声。两个轻量编码器分别提取含噪语音表示与噪声表示；将一个视图的语音表示与另一视图的噪声表示组合，重建后者的输入特征，形成交叉重建约束。所得语音表示送入说话人编码器做监督分类，同时多视图对比损失在嵌入空间拉近同说话人不同噪声视图、推远不同说话人。摘要未给出参数量。

## 📚 数据集

- 多个噪声污染数据集（评估，摘要未列具体名称）

## 📊 实验结果

摘要仅称在多个噪声污染数据集上验证了框架在多样噪声条件下的有效性，未给出SI-SDR、EER、minDCF等具体数值，也未报告与基线方法的定量对比，因此无法量化提升幅度。

## 🎯 结论与影响

最强结论是交叉重建比自重建更有效地阻止噪声分支保留说话人信息，从而提升噪声鲁棒说话人确认。该思路可启发前端解耦与后端任务联合设计，对工业界在复杂噪声场景部署说话人确认有参考价值。

## ⚠️ 局限与未解决问题

摘要未给出具体指标与基线对比，缺少消融验证交叉重建与对比损失各自贡献；未报告推理延迟与参数量；评估数据集未列明，噪声类型覆盖与跨数据集泛化能力存疑。

---

<div class="paper-footer"><span>评分：8.2</span><span>原始：7.2</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-02/">← 返回 2026-12-02 速递</a></div>
