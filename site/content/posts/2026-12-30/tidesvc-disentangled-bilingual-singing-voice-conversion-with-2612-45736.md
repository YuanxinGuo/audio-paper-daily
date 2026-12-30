---
title: "TideSVC: Disentangled Bilingual Singing Voice Conversion with Pitch-Aware Interaction and Unified Streaming"
date: 2026-12-30T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#歌声转换"]
summary: "TideSVC 用内容码本约束、相对音高邻域交互与统一流式掩码，实现中英双语歌声转换并兼顾离线与流式。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#歌声转换</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#歌声转换</span> <span class="tag-pill tag-pill-soft">#双语语音</span> <span class="tag-pill tag-pill-soft">#流式推理</span> <span class="tag-pill tag-pill-soft">#扩散模型</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.45736</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-29</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner"><div class="oc-headline"><span class="oc-pulse"></span><span class="oc-title">本论文已开源</span><span class="oc-hint">点击下方卡片直达对应资源</span></div><div class="oc-grid"><a class="oc-chip oc-chip-code" href="https://github.com/ABLingss/TideSvc" target="_blank" rel="noopener"><span class="oc-icon">💻</span><span class="oc-text"><span class="oc-label">代码仓库</span><span class="oc-sub">ABLingss/TideSvc</span></span></a><a class="oc-chip oc-chip-demo" href="https://ablingss.github.io/TideSvc-Demo/" target="_blank" rel="noopener"><span class="oc-icon">🔊</span><span class="oc-text"><span class="oc-label">在线 Demo</span><span class="oc-sub">ablingss.github.io/TideSvc-Demo/</span></span></a></div></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.45736" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.45736" target="_blank" rel="noopener">📑 PDF</a><a class="rsrc rsrc-code" href="https://github.com/ABLingss/TideSvc" target="_blank" rel="noopener">💻 代码</a><a class="rsrc rsrc-demo" href="https://ablingss.github.io/TideSvc-Demo/" target="_blank" rel="noopener">🔊 Demo</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>TideSVC 用内容码本约束、相对音高邻域交互与统一流式掩码，实现中英双语歌声转换并兼顾离线与流式。
</div>

## 👥 作者与机构

**Yingzhe Ma** ¹ · Yuzhe Liang · Qixi Zheng · Haina Zhu · Kangwen Zhou · Jianwei Yu · Xie Chen

**机构**：上海交通大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做歌声转换、语音转换与流式扩散生成的读者。建议通读，重点看 §3 的码本子空间探测与 Relative Pitch-Aware Neighborhood Interaction，以及流式掩码如何统一离线/在线；再核对表 2 的跨音域压力测试与 16 人盲听结果。

## 🌍 研究背景

双语歌声转换需在极端音高与长元音下解耦音素内容、旋律和说话人身份。现有语义主导表示在跨音高持续元音上丢失声学连续性，全残差音频编解码器会在局部片段泄漏源音色，扩散式 SVC 多依赖整句上下文而难以流式。本文要解决的是：在单一 checkpoint 下同时支持离线与有界上下文流式合成，并降低音色泄漏、提升音高保真与自然度。

## 💡 核心创新

1. 码本子空间探测后仅用内容码本，并加多语言音素与身份监督
2. Relative Pitch-Aware Neighborhood Interaction 保持跨音高连续性
3. 共享离线-流式窗口掩码，单模型统一两种推理模式
4. 参考相对对齐与确定性去噪器权重融合，零推理开销平衡身份与音高

## 🏗️ 模型架构

输入为源歌声的离散内容码本 token 与参考说话人/音高条件，经多语言音素与身份监督约束的内容编码器提取表示；主干为扩散式去噪网络，在共享的离线-流式窗口掩码下运行，并通过 Relative Pitch-Aware Neighborhood Interaction 在邻域内做相对音高感知交互以维持持续元音连续性；参考相对对齐与确定性去噪器权重融合在推理时融合条件，输出目标说话人的声学特征并由声码器重建波形。摘要未给出参数量。

## 📚 数据集

- 中英双语歌声转换基准（训练与评估，具体名称摘要未给出）
- 跨音域与音高偏移压力测试集（评估）
- 16 名听者盲听研究（主观评估）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| RTF | 流式模式（RTX 4090） | 未给出 | **0.035** | — |
| compute TTFB | 流式模式（RTX 4090） | 未给出 | **10.1 ms** | — |
| VRAM | 流式模式（RTX 4090） | 未给出 | **0.68 GiB** | — |

摘要称在中英双语基准、跨音域与音高偏移压力审计中取得最优客观相似度与音高保真，并降低局部音色泄漏；16 人盲听中自然度排名第一。流式模式在 RTX 4090 上达 0.035 RTF、10.1 ms 计算首包延迟、0.68 GiB 显存。摘要未给出与具体基线的数值对比及消融细节。

## 🎯 结论与影响

最强结论是单一 checkpoint 即可在离线与有界上下文流式两种模式下取得领先的相似度、音高保真与自然度。该工作把码本子空间约束与流式扩散掩码结合，对双语 SVC 的表示解耦和实时部署有参考价值；0.035 RTF 与 10.1 ms 首包延迟说明其具备工程落地潜力。

## ⚠️ 局限与未解决问题

摘要未给出与主流 SVC 基线的逐项数值对比，消融是否覆盖码本约束、邻域交互与权重融合尚不明确；主观评估仅 16 人，规模偏小；流式模式的有界上下文长度与音质损失未量化；跨语言与跨音域泛化仅以压力审计形式呈现。

## 🔗 开源资源

- **代码**：<https://github.com/ABLingss/TideSvc>
- **Demo / 试听**：<https://ablingss.github.io/TideSvc-Demo/>

---

<div class="paper-footer"><span>评分：7.8</span><span>原始：7.8</span><a href="/audio-paper-daily/posts/2026-12-30/">← 返回 2026-12-30 速递</a></div>
