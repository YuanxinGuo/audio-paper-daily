---
title: "SAVSEN: Multi-channel Audio-Visual Speech Enhancement for Spatial Audio with Wearable Arrays"
date: 2026-12-31T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音增强"]
summary: "提出多通道音视频语音增强网络 SAVSEN，在可穿戴麦克风阵列上同时提升增强性能与空间线索保真度。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero hero-focus">
<div class="hero-score">
<div class="score-num">8.8</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音增强</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音增强</span> <span class="tag-pill tag-pill-soft">#双耳音频</span> <span class="tag-pill tag-pill-soft">#音视频融合</span> <span class="tag-pill tag-pill-soft">#多通道阵列</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.48919</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-30</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.48919" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.48919" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出多通道音视频语音增强网络 SAVSEN，在可穿戴麦克风阵列上同时提升增强性能与空间线索保真度。
</div>

## 👥 作者与机构

**Danielle Yaffe** ¹ · Ferdinand Campe · Dorothea Kolossa · Boaz Rafaely

**机构**：柏林工业大学 · 本-古里安大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做多通道语音增强、空间音频与音视频融合的研究者阅读。建议通读，重点看 §3 的 IPD 与视觉特征融合模块、§4 的 ILD/IC 空间线索评估，以及消融实验与目标方向失配分析；若只关心空间保真，可直接看表 2 与方向鲁棒性小节。

## 🌍 研究背景

可穿戴与沉浸式音频系统需用多麦克风阵列在抑制干扰说话人的同时保留空间信息，以支持 AR/VR 与通信中的空间重放。低 SNR、多说话人条件下，纯音频增强方法性能受限；音视频语音增强（AVSE）利用对声学干扰鲁棒的视觉线索，但现有 AVSE 多为单通道或未显式约束输出空间线索，导致增强后 ILD/IC 失真，无法直接用于空间渲染。本文要解决的是：在多通道可穿戴阵列上同时做增强与空间线索保持。

## 💡 核心创新

1. 联合频谱、通道间相位差 IPD 与目标说话人视觉特征的多通道融合框架
2. 面向所有麦克风通道重建目标语音，显式保留空间线索
3. 在 MAVe 七麦数据库上系统评估 ILD/IC 空间线索误差
4. 消融分析架构选择对增强与空间保真度的权衡
5. 目标方向失配鲁棒性分析

## 🏗️ 模型架构

输入为多通道麦克风阵列的频谱特征与通道间相位差（IPD），以及目标说话人的视觉特征（唇部/面部表征）；主干为多通道网络，将 IPD 与视觉嵌入与频谱特征融合后，对每个麦克风通道分别重建目标语音的复数谱/时域波形，输出为多通道增强语音，可直接用于麦克风输出与双耳输出。摘要未给出具体参数量与主干网络名（如 Conformer/BSRNN），需查正文确认。

## 📚 数据集

- MAVe 数据库（七麦克风阵列，混响多说话人条件，-10 dB 至 5 dB SNR，用于训练与评估）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| SI-SDR | MAVe（-10 dB SNR） | 含噪输入 | **SAVSEN** | +10.0 dB |
| SI-SDR | MAVe（-10 dB SNR） | 纯音频基线 | **SAVSEN** | +2.3 dB |
| ILD 误差 | MAVe（全 SNR） | 含噪输入 | **SAVSEN** | 降低（摘要未给具体数值） |
| IC 误差 | MAVe（全 SNR） | 含噪输入 | **SAVSEN** | 降低（摘要未给具体数值） |

摘要报告 SAVSEN 在 -10 dB 至 5 dB 各 SNR 下均优于含噪输入与纯音频基线，-10 dB 时 SI-SDR 相对含噪输入提升约 10.0 dB、相对纯音频基线提升 2.3 dB；ILD 与 IC 误差在所有 SNR 下均低于含噪输入。另含架构消融与目标方向失配分析，但摘要未给出具体数值、PESQ/STOI 等感知指标及推理开销。

## 🎯 结论与影响

最强结论是：在多通道可穿戴阵列上引入视觉线索可在低 SNR 下显著提升增强性能，同时不牺牲（甚至改善）ILD/IC 空间线索。这为空间音频增强提供了可复用的评估范式（同时报增强与空间保真指标），对 AR/VR 与空间通信的工程落地有直接参考价值。

## ⚠️ 局限与未解决问题

仅在单一 MAVe 数据库上评估，缺乏跨数据集泛化验证；摘要未报告 PESQ/STOI 等感知指标与推理延迟、参数量；视觉线索在遮挡、暗光、说话人侧脸等真实场景下的鲁棒性未讨论；空间线索仅以 ILD/IC 衡量，未涉及 ITD 与双耳渲染后的主观 MOS。

---

<div class="paper-footer"><span>评分：8.8</span><span>原始：7.8</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-31/">← 返回 2026-12-31 速递</a></div>
