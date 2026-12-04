---
title: "BL3SS: Binaural Localization Beyond Geometric Limitations and Room Reverberation"
date: 2026-12-04T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#声源定位"]
summary: "提出 BL3SS 双耳多声源三维定位框架，用单耳编码器加耳间融合编码器缓解前后与俯仰歧义，并在混响下保持鲁棒。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero hero-focus">
<div class="hero-score">
<div class="score-num">8.2</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#声源定位</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#双耳音频</span> <span class="tag-pill tag-pill-soft">#多声源定位</span> <span class="tag-pill tag-pill-soft">#混响鲁棒性</span> <span class="tag-pill tag-pill-soft">#空间音频</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.03887</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-02</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.03887" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.03887" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出 BL3SS 双耳多声源三维定位框架，用单耳编码器加耳间融合编码器缓解前后与俯仰歧义，并在混响下保持鲁棒。
</div>

## 👥 作者与机构

**Hongju Jeong** ¹ · Jung-Woo Choi ✉

**机构**：韩国科学技术院

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做双耳空间听觉、声源定位与空间音频的研究者阅读。值得通读，重点看 §3 编码器设计（单耳编码器与耳间融合编码器如何解耦几何歧义）以及多声源 object-centric 头的实现；实验部分先看混响鲁棒性与多声源定位表，再核对是否报告推理延迟与真实环境泛化细节。

## 🌍 研究背景

双耳定位仅用两只麦克风估计声源方位，是计算高效的人类空间听觉替代方案。此前方法多依赖 ILD/ITD 等单轴耳间线索配合 CNN 或 GCC-PHAT 类特征，在消声条件下尚可，但沿单轴布放导致前后与俯仰歧义，且多声源重叠时单轴线索缺乏空间分集，难以区分并发源。混响进一步破坏耳间线索。本文要解决的核心问题是：在编码器层面消解几何歧义，并在混响与多声源场景下实现稳健的三维定位。

## 💡 核心创新

1. 单耳编码器捕捉通道特定频谱线索，缓解前后歧义
2. 耳间融合编码器动态建模双耳关系，抑制俯仰误差
3. 将空间特征接入 object-centric 框架实现多源同时定位
4. 面向混响环境的多声源双耳定位统一框架

## 🏗️ 模型架构

输入为双通道（左/右耳）波形或频谱特征，分别送入单耳编码器提取通道特定频谱线索，同时由耳间融合编码器动态建模双耳间关系，两路特征融合为空间特征表示；随后将空间特征输入 object-centric 检测式框架，以对象查询方式同时输出多个声源的三维位置（方位/俯仰等）。摘要未给出参数量与具体主干网络名。

## 📊 实验结果

摘要仅定性声称 BL3SS 有效降低方向歧义、对房间混响具有强鲁棒性、多声源定位性能优于对比方法并能泛化到真实环境，但未给出任何具体指标数值、数据集名称或基线结果，无法量化评估改进幅度。

## 🎯 结论与影响

最强结论是编码器级解耦单耳与耳间线索可同时缓解几何歧义与混响退化，并支撑多声源定位。若结果可复现，该思路对双耳空间听觉与空间音频渲染中的声源感知有参考价值，也可用于助听与 AR/VR 场景的实时空间解析。

## ⚠️ 局限与未解决问题

摘要缺乏具体数据集、指标与基线数值，难以判断改进幅度；未说明推理延迟与模型规模，双耳实时部署可行性不明；真实环境泛化仅定性描述，缺少消融验证各编码器贡献。

---

<div class="paper-footer"><span>评分：8.2</span><span>原始：7.2</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-04/">← 返回 2026-12-04 速递</a></div>
