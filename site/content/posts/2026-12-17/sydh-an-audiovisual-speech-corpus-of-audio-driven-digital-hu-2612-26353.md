---
title: "SyDH: An Audiovisual Speech Corpus of Audio-Driven Digital Humans"
date: 2026-12-17T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频驱动数字人"]
summary: "发布 SyDH 语料库：12 个音频驱动数字人、27,200 段视频（22.6 小时），并验证噪声下视听语音识别增益。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">6.0</div>
<div class="score-stars">★★★☆☆</div>
<div class="score-tier">中等</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音频驱动数字人</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#视听语音</span> <span class="tag-pill tag-pill-soft">#多模态数据集</span> <span class="tag-pill tag-pill-soft">#语音识别</span> <span class="tag-pill tag-pill-soft">#数据增强</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.26353</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-16</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.26353" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.26353" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>发布 SyDH 语料库：12 个音频驱动数字人、27,200 段视频（22.6 小时），并验证噪声下视听语音识别增益。
</div>

## 👥 作者与机构

**Dinh Nam Pham** ¹ · Alexander Wißmann · Jasmin Riegel · Tobias Reichenbach · Dorothea Kolossa

**机构**：德累斯顿工业大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做多模态语音感知、虚拟人/数字人、视听 ASR 的研究者阅读。值得通读，重点看语料构建流水线（Character Creator + Audio2Face + Unity）与自动视听语音识别实验部分，可据此判断该语料能否用于自身噪声鲁棒性评测。

## 🌍 研究背景

虚拟人已广泛部署于多平台，但其如何影响视听语音感知仍缺乏系统研究。现有视听语音数据集多基于真人录制（如 LRS 系列），缺少可控的合成数字人语料，难以分离光照、表情、面部对称性、时间平滑等因素的影响。本文构建 SyDH 语料库，用工业级流水线生成音频驱动数字人视频，为研究数字人对人类感知与通信的影响提供可控实验材料。

## 💡 核心创新

1. 基于 Audio2Face 的音频驱动数字人语料构建流水线
2. 12 个数字人、27,200 段视频、22.6 小时规模
3. 子集可控变化光照、表情、面部对称性与时间平滑
4. 公开完整 Unity 工程与语料，支持非商业复用

## 🏗️ 模型架构

流水线为：输入语音 → Character Creator 生成 3D 角色 → NVIDIA Audio2Face 做音频驱动面部动画 → Unity 实时渲染输出视频。语料含 12 个数字人、27,200 段视频（22.6+ 小时），子集对光照、表情强度、面部对称性与时间平滑做受控变化。质量指标确认高保真度；随后用自动视听语音识别模型在噪声条件下评估视听增益。摘要未给出具体网络结构与参数量。

## 📚 数据集

- SyDH（自建语料，12 个数字人、27,200 段视频、22.6+ 小时，用于训练/评估）

## 📊 实验结果

摘要仅定性说明质量指标确认高保真度，且自动视听语音识别实验在噪声下表现出视听增益，未给出 WER、MOS 等具体数值，也未报告与真人语料的对比或消融结果。

## 🎯 结论与影响

本文最强结论是提供了一个规模可观、可控因素丰富且可复现的音频驱动数字人视听语料，并初步验证其在噪声下对视听语音识别的增益。该语料可支撑数字人感知、视听融合鲁棒性等后续研究，对虚拟人产品设计与评测具有参考价值。

## ⚠️ 局限与未解决问题

摘要未给出任何定量结果（WER、MOS、质量指标数值），缺少与真人视听语料的对比及消融；数字人由单一商业流水线生成，存在风格偏置；未报告渲染/推理开销与感知实验设计细节。

---

<div class="paper-footer"><span>评分：6.0</span><span>原始：6.0</span><a href="/audio-paper-daily/posts/2026-12-17/">← 返回 2026-12-17 速递</a></div>
