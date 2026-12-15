---
title: "Distance-Selective Auditory Augmentation on Wireless Hearables"
date: 2026-12-15T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#目标说话人提取"]
summary: "将左右助听器组成无线协同麦克风阵列，利用30ms通信延迟提取空间线索，实现按距离选择性增强目标说话人。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero hero-focus">
<div class="hero-score">
<div class="score-num">9.2</div>
<div class="score-stars">★★★★★</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#目标说话人提取</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#目标说话人提取</span> <span class="tag-pill tag-pill-soft">#双耳音频</span> <span class="tag-pill tag-pill-soft">#语音增强</span> <span class="tag-pill tag-pill-soft">#助听器</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.22680</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-14</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">🔥 强烈推荐通读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.22680" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.22680" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>将左右助听器组成无线协同麦克风阵列，利用30ms通信延迟提取空间线索，实现按距离选择性增强目标说话人。
</div>

## 👥 作者与机构

**Malek Itani** ¹ · Tuochao Chen · Arun Raghavan · Riya Yerramilli · Andrea S. Chen · Gavriel D. Kohlberg · Shyamnath Gollakota

**机构**：华盛顿大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做助听器、双耳阵列与实时语音增强的研究者阅读。建议通读，重点看方法部分如何把30ms延迟转化为空间线索，以及§实验中的256人听音测试与42名感音神经性听损受试者结果；同时关注5.35ms端侧推理的实现细节与消融。

## 🌍 研究背景

现有无线助听器受限于微型体积，每侧仅能布置少量近距离麦克风，难以分辨同方向但不同距离的多个说话人；传统方向性处理对同方向干扰几乎无效。此前基于深度学习的多麦克风语音增强多依赖有线同步阵列或大孔径设备，无法直接用于左右耳无线异步链路。本文要解决的核心问题是：在左右设备存在最高30ms通信延迟、实时处理窗口不足10ms的条件下，仍实现按距离选择目标说话人的听觉增强。

## 💡 核心创新

1. 将左右助听器组成协同无线麦克风阵列，实现距离选择性增强
2. 不消除30ms延迟，而是用神经网络从过期对侧音频提取空间线索
3. 端侧低功耗AI加速器上5.35ms实时推理
4. 256人听音测试含42名感音神经性听损者，验证同方向干扰下的收益

## 🏗️ 模型架构

系统由左右两只助听器形态设备组成。每侧采集本地麦克风信号，并通过无线链路接收对侧最多延迟30ms的音频；每侧部署神经网络，将本地当前帧与对侧过期音频联合编码，提取距离相关的空间线索并估计目标说话人掩码，再对本地信号做增强输出。模型运行在低功耗AI加速器上，端到端推理5.35ms。摘要未给出具体网络名与参数量，仅说明为每设备独立部署的深度学习模型。

## 📚 数据集

- 自建多说话人距离场景听音测试（评估，256名受试者，含42名感音神经性听损者）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| out-of-distance speaker suppression | 自建多说话人距离场景 | 未给出具体基线数值 | **22.0 dB** | 抑制1-6个距离外说话人 |
| Speech Reception Threshold (SRT) | 自建speech-in-noise测试（256人） | 未处理/方向性处理 | **降低4-9 dB** | -4~-9 dB |
| 主观偏好 | 自建听音测试 | 未处理音频 | **79/88 trials偏好** | 89.8%偏好率 |

摘要报告：系统在端侧5.35ms内完成推理，可抑制1-6个距离外说话人达22.0dB；256人speech-in-noise测试中，目标与干扰同方向时SRT降低4-9dB；听损者与正常听力者获益相当；使用实时模型并叠加自身处方放大后，受试者报告更低聆听努力与更高音质，88次试验中79次偏好处理音频。摘要未给出与具体深度基线方法的对比数值及消融实验。

## 🎯 结论与影响

最强结论是：把无线通信延迟从缺陷转化为空间线索来源，使助听器形态设备具备距离选择性听觉增强能力，并在同方向干扰这一方向性处理失效的场景中取得4-9dB SRT改善。该思路对双耳协同、异步阵列与端侧实时语音增强研究有直接启发，也展示了助听器产品落地的可行性。

## ⚠️ 局限与未解决问题

摘要未报告与现有深度多麦克风增强基线的定量对比，缺少网络结构、参数量与消融细节；22.0dB抑制与4-9dB SRT改善的测试条件、混响与噪声类型未说明；30ms延迟下对快速移动声源或动态场景的鲁棒性未知；受试者规模虽大但未给出统计显著性与跨设备泛化结果。

---

<div class="paper-footer"><span>评分：9.2</span><span>原始：8.2</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-15/">← 返回 2026-12-15 速递</a></div>
