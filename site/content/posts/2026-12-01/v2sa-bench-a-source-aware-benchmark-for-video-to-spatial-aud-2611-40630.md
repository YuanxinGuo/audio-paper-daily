---
title: "V2SA-Bench: A Source-Aware Benchmark for Video-to-Spatial Audio Generation"
date: 2026-12-01T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#双耳音频"]
summary: "提出源感知的视频到空间音频基准 V2SA-Bench，含1274段人工标注视频与12个无参考指标，评测13个基线。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#双耳音频</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#双耳音频</span> <span class="tag-pill tag-pill-soft">#空间音频生成</span> <span class="tag-pill tag-pill-soft">#基准评测</span> <span class="tag-pill tag-pill-soft">#视听对齐</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2611.40630</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-11-30</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">🔥 强烈推荐通读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2611.40630" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2611.40630" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出源感知的视频到空间音频基准 V2SA-Bench，含1274段人工标注视频与12个无参考指标，评测13个基线。
</div>

## 👥 作者与机构

**Saksham Singh Kushwaha** ¹ · Kazuki Shimada · Koichi Saito · Takashi Shibuya · Yapeng Tian · Yuki Mitsufuji

**机构**：德克萨斯大学达拉斯分校 · 索尼计算机科学实验室 · Sony AI

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做空间音频生成、双耳渲染与视听多模态的研究者阅读。建议通读，重点看 §3 五个评测维度与12个源感知指标的定义，以及 §4 表2/表3 的13个基线对比与中心偏置分析；做模型的可直接拿指标当训练/评测目标。

## 🌍 研究背景

视频到空间音频生成随 AR/VR 兴起而受关注，目标是从视频推断声源方位并合成双耳/立体声。现有评测多为全局场景级、单声道中心化指标（如 FAD、CLAP），无法反映单个声源的空间位置是否正确，也难以定位失败原因。本文要解决的是缺少源级、可解释、与人类判断对齐的评测体系这一问题。

## 💡 核心创新

1. 构建1274段人工标注的源感知视频-空间音频数据集，覆盖透视与360°视频
2. 定义语义/时序/空间/声学/感知五维度共12个无参考源感知指标
3. 验证指标与人类判断对齐，并系统评测13个基线揭示中心偏置

## 🏗️ 模型架构

本文为基准而非新模型：输入为视频帧（透视或360°）及对应立体声/双耳/一阶Ambisonics音频；流程为先用源检测/分割获得视频中声源掩码与轨迹，再将生成音频按源分解（借助源分离或掩码），在语义（CLAP类嵌入一致性）、时序（起始对齐）、空间（方位/ITD-ILD一致性）、声学（频谱/能量）、感知质量五个维度上计算12个无参考指标，最终给出源级与场景级评分。

## 📚 数据集

- V2SA-Bench自建数据集（评估，1274段视频，含立体声/双耳/一阶Ambisonics）

## 📊 实验结果

摘要未给出具体数值结果，仅报告定性发现：13个基线普遍存在强中心偏置，空间对齐是最大瓶颈，单源到多源性能明显下降；验证声源存在性检查必不可少，且更高感知质量并不代表更好的视听对齐。

## 🎯 结论与影响

最强结论是现有视频到空间音频模型在源级空间对齐上普遍失败且强中心偏置。该基准提供了可解释、与人类判断对齐的评测口径，有望推动后续模型从全局感知质量转向源级空间正确性优化，对 AR/VR 空间音频落地有直接指导意义。

## ⚠️ 局限与未解决问题

作为基准论文缺少对指标计算鲁棒性的消融（如源分离误差对指标的敏感性），数据集规模1274段偏小且标注者一致性未在摘要说明；未报告各基线的推理延迟与计算成本；指标依赖外部源检测/分离模型，可能引入偏差。

---

<div class="paper-footer"><span>评分：8.8</span><span>原始：7.8</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-01/">← 返回 2026-12-01 速递</a></div>
