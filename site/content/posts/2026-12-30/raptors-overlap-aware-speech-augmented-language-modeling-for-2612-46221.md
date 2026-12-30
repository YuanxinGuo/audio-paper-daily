---
title: "RAPTORS: Overlap-aware Speech-augmented Language Modeling for Speaker Diarization and Recognition via Overlap Event Vector"
date: 2026-12-30T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#说话人日志"]
summary: "用重叠事件向量增强 SLM 的声学提示，缓解重叠语音区间的说话人日志与识别退化。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#说话人日志</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#说话人日志</span> <span class="tag-pill tag-pill-soft">#语音识别</span> <span class="tag-pill tag-pill-soft">#重叠语音检测</span> <span class="tag-pill tag-pill-soft">#大语言模型</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.46221</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-29</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.46221" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.46221" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>用重叠事件向量增强 SLM 的声学提示，缓解重叠语音区间的说话人日志与识别退化。
</div>

## 👥 作者与机构

**Jhih-Rong Guo** ¹ · Bi-Cheng Yan · Tien-Hong Lo · Jeih-weih Hung · Berlin Chen

**机构**：台湾师范大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做说话人日志、重叠语音处理与 SLM 统一建模的研究者阅读。建议重点看重叠事件向量如何注入 LLM 声学表示、扰动训练策略，以及 AMI-SDM/AliMeeting 上随检测器性能变化的曲线；可先看方法节与主结果表，再决定是否精读。

## 🌍 研究背景

说话人日志与识别（SDR）需联合回答“谁在何时说了什么”，在会议等对话语音中很关键。近期基于 LLM 的统一语音语言模型（SLM）把 SDR 重构成下一词预测，取得进展，但在重叠语音区间性能明显受限，导致转写质量与日志准确率下降。本文针对该痛点，提出在 SLM 中显式引入重叠声学线索，并兼容任意现成的重叠语音检测器，以提升重叠区间的鲁棒性。

## 💡 核心创新

1. 提出 overlap event vector，将重叠事件编码为可注入的声学提示
2. 以声学提示方式适配任意 off-the-shelf 重叠语音检测器
3. 设计扰动训练策略，提升对检测器误检/漏检的鲁棒性
4. 在 AMI-SDM 与 AliMeeting 上跨检测器性能水平验证

## 🏗️ 模型架构

输入为对话语音的声学特征（经语音编码器得到 speech representation）与重叠语音检测器输出的重叠事件信息；重叠事件被编码为 overlap event vector，用于在重叠区间对语音表示做自适应调制，再作为声学提示与文本 token 一起送入主干 LLM，由 LLM 以自回归方式预测带说话人标签的转写序列（who-when-what）。训练阶段加入扰动策略，对检测结果施加扰动以模拟检测误差。摘要未给出参数量与具体编码器细节。

## 📚 数据集

- AMI-SDM（评估，会议说话人日志与识别）
- AliMeeting（评估，中文会议说话人日志与识别）

## 📊 实验结果

摘要仅说明在 AMI-SDM 与 AliMeeting 上、跨不同性能水平的重叠语音检测器条件下，RAPTORS 优于若干前沿基线，但未给出具体指标数值（如 DER、tcpWER、WER），也未报告消融与效率数据，因此无法列出定量对比表。

## 🎯 结论与影响

最强结论是：显式注入重叠事件向量并配合扰动训练，可让 SLM 式 SDR 在重叠区间更稳健，且不绑定特定检测器。这为统一语音语言模型的声学提示设计提供了可复用思路，对会议转写、多人对话分析等工业场景有直接参考价值。

## ⚠️ 局限与未解决问题

摘要未给出定量结果与消融，难以判断重叠事件向量与扰动训练各自的贡献；依赖外部重叠检测器，检测器误差上界未充分刻画；未报告推理延迟与参数量；仅在两个会议数据集评估，跨域泛化未知。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-30/">← 返回 2026-12-30 速递</a></div>
