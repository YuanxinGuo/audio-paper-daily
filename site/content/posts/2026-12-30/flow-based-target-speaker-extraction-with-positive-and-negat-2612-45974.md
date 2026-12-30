---
title: "Flow-Based Target Speaker Extraction with Positive and Negative Enrollments"
date: 2026-12-30T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#目标说话人提取"]
summary: "首个面向正负注册（PN Enrollments）的流匹配目标说话人提取框架，用估计混合比实现单步推理，SI-SNRi 提升 2.3~2.4 dB。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#目标说话人提取</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#目标说话人提取</span> <span class="tag-pill tag-pill-soft">#流匹配生成模型</span> <span class="tag-pill tag-pill-soft">#正负注册</span> <span class="tag-pill tag-pill-soft">#语音分离</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.45974</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-29</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.45974" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.45974" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>首个面向正负注册（PN Enrollments）的流匹配目标说话人提取框架，用估计混合比实现单步推理，SI-SNRi 提升 2.3~2.4 dB。
</div>

## 👥 作者与机构

**GaRam Lee** ¹ · Jiseong Woo · Jaehyun Ahn · Heeseung Kim

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做 TSE 与生成式语音分离的研究者阅读。建议通读，重点看 §3 中 MR-Jitter、DualDSO、DSSS 三个模块的定义与消融表，以及四种混合/注册条件下的主结果表；若只关心工程落地，可先看单步推理的复杂度与 DNSMOS 结果。

## 🌍 研究背景

TSE 通常假设注册语音是干净的目标说话人语音，但在噪声多说话人场景中难以获得。近期工作提出正负注册（PN Enrollments），即注册语音中目标说话人可能存在也可能不存在，但现有方法集中在判别式模型上。生成式方法（如流匹配）在常规 TSE 上已显示较强性能，但在 PN 注册设定下尚未被探索。本文要解决的核心问题是：如何在注册语音含噪且目标存在性不确定时，用生成式框架稳定地提取目标说话人。

## 💡 核心创新

1. 首个面向 PN Enrollments 的流匹配 TSE 框架，基于估计混合比实现单步推理
2. MR-Jitter：对混合比估计误差做扰动增强，提升鲁棒性
3. DualDSO：在数据空间对端点与轨迹同时施加监督
4. DSSS：偏斜分布说话人采样，提升重复说话人曝光同时保持多样性

## 🏗️ 模型架构

输入为混合语音与正/负注册语音的特征，主干为流匹配（flow matching）生成网络，条件包含注册语音嵌入与估计的混合比（MR）。模型先估计 MR，再以单步推理从噪声分布直接映射到目标语音，避免多步迭代。训练时引入 MR-Jitter 对 MR 施加扰动以模拟估计误差；DualDSO 在数据空间对生成轨迹的端点与中间轨迹施加监督；DSSS 在采样阶段偏斜说话人分布。输出为提取出的目标说话人波形。摘要未给出参数量与具体主干网络名。

## 📚 数据集

- 摘要未明确说明训练数据集
- 摘要未明确说明评估数据集（四种混合/注册条件）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| SI-SNRi | 四种混合/注册条件（摘要未指明具体测试集） | P/N baseline | **本文框架** | +2.32 ~ +2.41 dB |

摘要报告在四种混合/注册条件下，SI-SNRi 相对 P/N 基线提升 2.32 至 2.41 dB，STOI 与 DNSMOS 也有一致提升。摘要未给出具体数据集名称、绝对指标值、消融实验细节、推理延迟或参数量，因此无法评估各模块（MR-Jitter / DualDSO / DSSS）的独立贡献。

## 🎯 结论与影响

本文最强结论是：生成式流匹配框架在 PN Enrollments 设定下可显著优于判别式 P/N 基线，且通过估计混合比实现单步推理。这为 TSE 中注册语音不干净、目标存在性不确定的实际场景提供了新方向，对工业上免干净注册的个性化语音提取有潜在价值。

## ⚠️ 局限与未解决问题

摘要未报告具体数据集、绝对指标与参数量，缺少各模块消融与推理延迟数据；单步推理依赖 MR 估计精度，MR 估计失败时的退化行为未说明；四种条件的构造方式与说话人重叠度未交代，泛化性存疑。

---

<div class="paper-footer"><span>评分：8.8</span><span>原始：7.8</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-30/">← 返回 2026-12-30 速递</a></div>
