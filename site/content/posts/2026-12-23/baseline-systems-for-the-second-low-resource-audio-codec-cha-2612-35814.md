---
title: "Baseline Systems for the Second Low-Resource Audio Codec Challenge (LRAC 2.0)"
date: 2026-12-23T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频编码"]
summary: "LRAC 2.0 官方基线：基于 VoCodec 的时频编解码器，加入有界因果自注意力与 24 层 RVQ，并分析码率模式与输入电平影响。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音频编码</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音编码</span> <span class="tag-pill tag-pill-soft">#低资源模型</span> <span class="tag-pill tag-pill-soft">#RVQ</span> <span class="tag-pill tag-pill-soft">#自注意力</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.35814</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-21</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.35814" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.35814" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>LRAC 2.0 官方基线：基于 VoCodec 的时频编解码器，加入有界因果自注意力与 24 层 RVQ，并分析码率模式与输入电平影响。
</div>

## 👥 作者与机构

**Yusuf Ziya Isik** ¹ · Rafał Łaganowski · Daniel Arismendi

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做低码率神经语音编码、RVQ 设计与资源受限部署的研究者。值得通读，重点看架构与 RVQ 设计节、码率模式分布消融，以及输入电平对传递函数与潜变量的分析；可直接复用其资源核算与 checkpoint 选择流程。

## 🌍 研究背景

低资源音频编码要求在码率、算力、时延三重约束下实现透明编码，此前 LRAC 1.0 中 VoCodec 是较强方案之一，但缺乏统一的基线配方与资源核算规范。现有神经编解码器多在单一码率点评估，训练时码率模式分布如何影响 1 kbps 与高速率性能的权衡、输入电平对编解码器传递函数的影响均未被系统分析。本文为 LRAC 2.0 提供官方基线，并补充上述分析。

## 💡 核心创新

1. 时频域编码器-解码器替代波形域结构
2. 有界因果自注意力 + RoPE 控制时延与算力
3. 24 层 DAC 风格 RVQ 支持多码率模式
4. 码率模式分布与输入电平的系统性分析

## 🏗️ 模型架构

输入 24 kHz 语音经时频编码器提取特征，主干采用带旋转位置嵌入的有界因果自注意力（限制感受野以约束时延与内存带宽），随后由 24 层 DAC 风格残差向量量化器（RVQ）逐层量化，解码器在时频域重建波形。Track 2 额外施加 150 万参数上限与内存带宽惩罚，模型通过多码率模式训练以覆盖 1 kbps 至高速率工作点。

## 📚 数据集

- LRAC 2.0 官方训练集（训练，摘要未给出规模）
- LRAC 2.0 评估集（评估，摘要未给出规模）

## 📊 实验结果

摘要未给出任何具体指标数值（如 SI-SDR、PESQ、ViSQOL 或码率-质量曲线），仅说明提供了训练数据、损失、优化、码率模式、资源核算、checkpoint 选择与评估流程的完整文档，并给出码率模式分布、输入电平与 RVQ 逐层工作点三组扩展分析。具体性能需查阅论文正文与公开 checkpoint。

## 🎯 结论与影响

本文给出 LRAC 2.0 两条赛道的可复现官方基线，证明时频编码器加有界因果自注意力与 24 层 RVQ 可在 1.5M 参数与内存带宽约束下工作。其资源核算与码率模式分析为后续低资源编解码研究提供统一参照，对端侧实时语音通信的码率自适应部署有直接参考价值。

## ⚠️ 局限与未解决问题

作为基线报告，缺少与 LRAC 1.0 其他参赛系统或 EnCodec/SoundStream 等公开编解码器的定量对比；摘要未报告推理延迟、内存带宽实测值与主观 MOS；输入电平分析仅覆盖传递函数与潜变量，未给出对下游 ASR 的影响。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-23/">← 返回 2026-12-23 速递</a></div>
