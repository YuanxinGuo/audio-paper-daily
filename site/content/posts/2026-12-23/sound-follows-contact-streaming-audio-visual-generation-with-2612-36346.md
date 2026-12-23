---
title: "Sound Follows Contact: Streaming Audio-Visual Generation with Contact-Aware State Grounding"
date: 2026-12-23T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频生成"]
summary: "提出Tora-live，用接触感知混合状态约束流式音视频生成，缓解长时程接触相位漂移。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音频生成</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#音视频生成</span> <span class="tag-pill tag-pill-soft">#流式生成</span> <span class="tag-pill tag-pill-soft">#接触感知</span> <span class="tag-pill tag-pill-soft">#状态建模</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.36346</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-22</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.36346" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.36346" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出Tora-live，用接触感知混合状态约束流式音视频生成，缓解长时程接触相位漂移。
</div>

## 👥 作者与机构

**Zhenghao Zhang** ¹ · Litao Li · Tianyi Zeng · Junchao Liao · Zhichao Wei · Ziying Zhang · Wenwen Qiang · Siyu Zhu · … 等 1 人

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做音视频联合生成、流式自回归生成的研究者阅读。建议重点看状态构造与闭环校正部分（§3 状态传播与接触相位构建）以及 ContactBench 的接触对齐指标定义，再对照长时程 rollout 的定量结果判断增益来源。

## 🌍 研究背景

流式音视频生成要求声音事件与视觉成因在时间上对齐，而刚体场景中声音时刻由物理接触严格决定，对细微运动误差高度敏感。现有 chunk-causal 自回归生成器在逐块 rollout 中误差跨转移累积，表现为音频事件延迟、缺失或虚假触发。作者将这一失效模式形式化为 contact-phase drift，并指出长时程下接触时序的退化速度远快于感知质量，因此需要显式建模接触状态而非仅依赖视觉特征。

## 💡 核心创新

1. 形式化 contact-phase drift 失效模式并给出长时程退化分析
2. 构建接触感知混合状态：主导物体运动学 + 显式接触相位变量
3. 在线状态传播与基于生成视频的闭环校正机制
4. 当前状态调制 + 短期状态历史注意力双模态条件注入
5. 接触聚焦的 rollout 优化目标，抑制漏检与虚假音频起始

## 🏗️ 模型架构

输入为视频帧序列与文本/条件提示，主干为 few-step chunk-causal 生成器，逐块自回归输出音频与视频。核心是紧凑的接触感知混合状态：由主导物体运动学量与显式接触相位变量组成，通过轻量状态传播模块在线更新，并由生成视频做闭环校正。该状态以两种方式注入：当前状态调制（current-state modulation）与短期状态历史注意力，同时条件化音频与视频两个模态。训练阶段加入接触聚焦的 rollout 优化目标，约束音频起始点与计划接触时刻对齐。摘要未给出参数量。

## 📚 数据集

- ContactBench（本文构建，接触主导音视频生成评测基准，含接触对齐指标）

## 📊 实验结果

摘要仅给出定性结论：Tora-live 在接触时序、音视频对齐与长时程鲁棒性上优于强流式基线，同时保持有竞争力的感知质量，且增益随 rollout 长度增加而持续扩大。摘要未提供 SI-SDR、PESQ、MOS 等具体数值，也未列出基线名称与消融结果，需查阅正文表格确认。

## 🎯 结论与影响

最强结论是：显式接触相位状态可显著缓解流式音视频生成中的长时程时序漂移，且增益随 rollout 长度增长。这为音视频联合生成提供了“物理状态接地”的思路，后续工作可将其扩展到非刚体与多物体接触场景。工业上对需要音画严格同步的流式内容生成（如交互式视频配音）有参考价值。

## ⚠️ 局限与未解决问题

摘要未给出任何定量指标与基线名称，难以判断增益幅度；方法限定于刚体接触主导场景，对柔性物体、摩擦声等非接触主导声音的适用性未验证；ContactBench 为作者自建，存在评测偏置风险；未报告推理延迟与状态传播的额外开销，流式场景下效率是关键。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-23/">← 返回 2026-12-23 速递</a></div>
