---
title: "Omni-H3-AV: Scaling Universal Audio-Video Restoration to Infinite Horizons"
date: 2026-12-08T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音增强"]
summary: "提出 Omni-H3-AV，用解耦视觉/声学轨迹与门控路由，统一处理现代视频与百年档案影片的音视频修复。"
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
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音增强</span> <span class="tag-pill tag-pill-soft">#视频超分</span> <span class="tag-pill tag-pill-soft">#音频-视觉联合修复</span> <span class="tag-pill tag-pill-soft">#长视频处理</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.10365</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-07</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner"><div class="oc-headline"><span class="oc-pulse"></span><span class="oc-title">本论文已开源</span><span class="oc-hint">点击下方卡片直达对应资源</span></div><div class="oc-grid"><a class="oc-chip oc-chip-code" href="https://github.com/RedRoman/Omni-H3-AV" target="_blank" rel="noopener"><span class="oc-icon">💻</span><span class="oc-text"><span class="oc-label">代码仓库</span><span class="oc-sub">RedRoman/Omni-H3-AV</span></span></a></div></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.10365" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.10365" target="_blank" rel="noopener">📑 PDF</a><a class="rsrc rsrc-code" href="https://github.com/RedRoman/Omni-H3-AV" target="_blank" rel="noopener">💻 代码</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出 Omni-H3-AV，用解耦视觉/声学轨迹与门控路由，统一处理现代视频与百年档案影片的音视频修复。
</div>

## 👥 作者与机构

**Zihao He** ¹ · Songhua Liu

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做音视频联合修复、长视频推理与语音增强工程化的读者。建议重点看 §3 的双路门控与 tonal-notch 音乐保护机制，以及 §4 的 O(1) 显存 stride phase-locking 与 AdaLN mask 实现；实验部分关注档案影片与 OOD 路由审计。若只关心纯语音增强，可略读。

## 🌍 研究背景

音视频修复长期分裂为两条路线：现代多退化素材需要去模糊、白平衡与文字保真，而百年档案电影则面临分块边界色闪与语音增强误伤配乐的问题。现有统一方案直接拼接视觉与声学模型，导致文本 CFG 色偏漂移、长双向注意力显存爆炸、无约束声学去噪把提琴/歌声当噪声抹除。本文试图在 Open-H3 基础上做解耦式统一修复，兼顾两类素材且保持长时推理显存恒定。

## 💡 核心创新

1. 解耦视觉/声学轨迹，视觉侧用像素空间白平衡 LoRA 加笔画守卫
2. 语义否决双路门控 + tonal-notch 音乐保护，避免误伤谐波
3. 训练无关的 3×17 stride phase-locking 实现长视频 O(1) 显存
4. 渐进式 per-row AdaLN mask 抑制分块边界色闪

## 🏗️ 模型架构

以 Open-H3 为基座，视觉与声学轨迹解耦。视觉支路：输入帧经 daylight-neutral LoRA（像素空间白平衡、anti-clutter、stroke guards 训练）微调，后接可选有界 3D post-refiner 做时序一致精修。声学支路：判别式语音前端 + partial-noise Audio DiT，输出经语义否决双路门控路由，并带 tonal-notch 音乐保护。长视频侧不重训，用 3×17 stride phase-locking 与 progressive per-row AdaLN masks 维持恒定显存。摘要未给参数量。

## 📚 数据集

- 现代视频超分基准（评估）
- 配对多语种基准（评估）
- 分钟级档案有声电影（评估）
- OOD 音频路由审计集（评估）

## 📊 实验结果

摘要以定性描述为主：消除接缝色闪、保持文字与色度中性、清理对白同时保留音乐谐波，并在 OOD 音频路由审计中验证门控行为；未给出 SI-SDR / PESQ / WER 等具体数值，也无与强 baseline 的定量对比表，实验说服力受限。

## 🎯 结论与影响

最强结论是解耦轨迹加门控路由可在不重训长视频的前提下统一现代与档案素材修复，并保持恒定显存。对音视频联合修复的长时推理与声学路由设计有参考价值；工业上利于低成本处理长档案片，但缺定量指标难以直接评估落地收益。

## ⚠️ 局限与未解决问题

摘要无任何定量指标与 baseline 对比，缺消融与推理延迟报告；档案影片与多语种基准规模未说明，存在数据 bias 风险；音乐保护与语音增强的权衡仅定性描述，未给出客观分离/增强指标。

## 🔗 开源资源

- **代码**：<https://github.com/RedRoman/Omni-H3-AV>

---

<div class="paper-footer"><span>评分：7.0</span><span>原始：6.0</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-08/">← 返回 2026-12-08 速递</a></div>
