---
title: "Improving Audio Grounding in Referring Audio-Visual Segmentation via Counterfactual Audio-Text Intervention"
date: 2026-12-29T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#多模态分割"]
summary: "提出反事实音频-文本干预数据增强 CATI 与 MISA 框架，缓解 Ref-AVS 中模型忽略音频的视觉-文本捷径。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#多模态分割</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#音视频分割</span> <span class="tag-pill tag-pill-soft">#反事实数据增强</span> <span class="tag-pill tag-pill-soft">#多模态大模型</span> <span class="tag-pill tag-pill-soft">#音频定位</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.44220</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-28</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner"><div class="oc-headline"><span class="oc-pulse"></span><span class="oc-title">本论文已开源</span><span class="oc-hint">点击下方卡片直达对应资源</span></div><div class="oc-grid"><a class="oc-chip oc-chip-proj" href="https://kyoyachuan.github.io/CATI/" target="_blank" rel="noopener"><span class="oc-icon">🌐</span><span class="oc-text"><span class="oc-label">项目主页</span><span class="oc-sub">kyoyachuan.github.io/CATI/</span></span></a></div></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.44220" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.44220" target="_blank" rel="noopener">📑 PDF</a><a class="rsrc rsrc-proj" href="https://kyoyachuan.github.io/CATI/" target="_blank" rel="noopener">🌐 项目主页</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出反事实音频-文本干预数据增强 CATI 与 MISA 框架，缓解 Ref-AVS 中模型忽略音频的视觉-文本捷径。
</div>

## 👥 作者与机构

**Jun-Chuan Chiew** ¹ · Ching-Chun Huang · Chien-Yi Wang · Yi-Hsuan Tsai · Wei-Chen Chiu

**机构**：阳明交通大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做音视频多模态分割与多模态大模型对齐的研究者。建议通读，重点看 §3 的 CATI 三阶段流程与 MISA 的音频-语言对齐模块，以及 C-Ref-AVSBench 子集划分和表 2 的 Audio-Centric 结果；可先复现数据增强管线再评估 MISA 增益。

## 🌍 研究背景

Ref-AVS 要求根据自然语言描述在音视频场景中分割目标，其中部分描述依赖声学证据（如“最响的物体”）。现有方法多基于音视频融合网络或 MLLM，但模型容易利用视觉-文本的虚假相关性走捷径，即使描述需要音频线索也忽略声音。已有工作缺少对模态依赖性的诊断手段，也缺少能迫使模型真正使用音频的训练数据。本文要解决的是如何构造反事实样本并设计模型，使模型在保持标准任务性能的同时可靠地利用音频。

## 💡 核心创新

1. CATI 反事实音频-文本干预三阶段数据增强管线
2. MISA 音频-语言对齐的 MLLM 分割框架
3. C-Ref-AVSBench 按模态依赖划分测试子集
4. 在不损害其他子集的前提下提升 Audio-Centric 性能

## 🏗️ 模型架构

输入为视频帧、音频波形与自然语言表达式。CATI 管线先分离场景中的可分离声源，再对声学属性（如音量）做干预，最后与匹配表达式重新配对生成反事实训练样本。MISA 以音视频 MLLM 为骨干，将音频编码表示与语言指令对齐，输出分割掩码；训练时混合原始数据与干预样本，以增强对细微声学线索的敏感性。摘要未给出参数量与具体编码器细节。

## 📚 数据集

- Ref-AVS（训练与评估，Referring Audio-Visual Segmentation 基准）
- C-Ref-AVSBench（评估，划分为 Audio-Centric / AV-Grounded / Visual-Centric 子集）

## 📊 实验结果

摘要仅给出定性结论：CATI 与 MISA 在 Audio-Centric 子集上持续提升，说明模型更可靠地使用音频模态；增益集中在可分离声源较多的类别，其他子集性能未下降。摘要未提供具体指标数值、消融实验或效率数据，需查阅正文表格确认提升幅度与统计显著性。

## 🎯 结论与影响

最强结论是反事实音频-文本干预能有效缓解 Ref-AVS 中的视觉-文本捷径，使模型在需要声学证据时真正依赖音频。该工作为多模态分割的模态依赖诊断提供了可复用的基准划分与数据增强思路，对需要音频定位的工业场景（如智能监控、机器人听觉）有参考价值。

## ⚠️ 局限与未解决问题

反事实样本依赖场景中存在多个可分离声源，导致增益集中在特定类别，泛化性受限；摘要未报告具体指标、消融与推理开销，也未说明声源分离质量对增强样本的影响。C-Ref-AVSBench 子集划分标准与人工标注一致性亦需正文验证。

## 🔗 开源资源

- **项目主页**：<https://kyoyachuan.github.io/CATI/>

---

<div class="paper-footer"><span>评分：7.2</span><span>原始：7.2</span><a href="/audio-paper-daily/posts/2026-12-29/">← 返回 2026-12-29 速递</a></div>
