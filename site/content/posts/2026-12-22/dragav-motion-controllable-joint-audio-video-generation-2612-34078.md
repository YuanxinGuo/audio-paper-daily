---
title: "DragAV: Motion-Controllable Joint Audio-Video Generation"
date: 2026-12-22T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频生成"]
summary: "提出运动可控的音视频联合生成框架，为音频与视频分别提供对齐各自 token 的运动信号，并构建 500K 数据集与评测基准。"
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
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#音视频联合生成</span> <span class="tag-pill tag-pill-soft">#运动可控生成</span> <span class="tag-pill tag-pill-soft">#扩散模型</span> <span class="tag-pill tag-pill-soft">#多模态生成</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.34078</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-21</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.34078" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.34078" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出运动可控的音视频联合生成框架，为音频与视频分别提供对齐各自 token 的运动信号，并构建 500K 数据集与评测基准。
</div>

## 👥 作者与机构

**Guangzhao Li** ¹ · Jiaming Wang · Huayu Zheng · Qingyan Wei · Xiufeng Song · Yunan Ding · Chaoyang Zhang · Xiaohong Liu

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做音视频联合生成、可控生成与多模态扩散的研究者阅读。建议重点看 §3 中 motion memory tokens 与 kinematics tokens 的设计，以及 DragAV-Bench 的无参考音频评测协议；数据集构建流程（DragAV-500K 筛选策略）也值得细读，可复用于自建数据。

## 🌍 研究背景

现有音视频联合生成模型（如基于扩散的联合 DiT）多依赖文本或首帧条件，运动控制通常只作用于视频 token，音频仅被间接约束，导致声音发生时刻与指定运动不同步。同时，公开数据中缺少“轨迹—运动诱发声音”的配对标注，评测也缺乏衡量声音是否跟随运动的无参考指标。本文要解决的是：如何让运动条件同时、显式地对齐音频与视频两种模态，并补齐数据与评测缺口。

## 💡 核心创新

1. motion memory tokens 将轨迹压缩为少量 token 注入视频分支
2. trajectory-anchored correspondence loss 对齐内部注意力与轨迹
3. kinematics tokens 以音频帧率编码轨迹且仅对音频可见
4. 构建 DragAV-500K 轨迹-声音配对数据集与 DragAV-Bench 基准

## 🏗️ 模型架构

输入为文本描述、稠密点轨迹与噪声 latent。视频分支将轨迹经 motion memory tokens 压缩后注入联合扩散主干，并施加 trajectory-anchored correspondence loss 约束注意力图与轨迹对应；音频分支将轨迹按音频帧率编码为 kinematics tokens，仅对音频 token 可见，避免跨模态泄漏。两模态在联合主干中交互生成，输出同步的视频帧与音频波形。摘要未给出参数量与具体主干网络名。

## 📚 数据集

- DragAV-500K（训练，50 万条带 caption 与稠密点轨迹的片段，含真实视频筛选与真实帧生成两部分）
- DragAV-Bench（评估，1000 条片段、200 类发声物体）

## 📊 实验结果

摘要仅定性说明 DragAV 生成的视频与音频均与指定运动一致，并优于现有方法，未给出 SI-SDR、FVD、CLAP 等具体数值，也未报告消融与效率指标。DragAV-Bench 的评测包含视频是否跟随轨迹、以及无参考音频条件下声音是否跟随运动两方面，但具体分数需查阅正文。

## 🎯 结论与影响

最强结论是：为音频与视频分别提供对齐自身 token 的运动信号，可显著改善联合生成中的声画时序一致性。该思路对可控音视频生成、音效自动配音等方向有参考价值，DragAV-500K 与 DragAV-Bench 也为后续研究提供了数据与评测基础，工业上可用于短视频音效生成与后期配音。

## ⚠️ 局限与未解决问题

摘要未给出任何定量结果与消融，难以判断各模块（memory tokens、correspondence loss、kinematics tokens）的独立贡献；DragAV-500K 由真实视频筛选加真实帧生成构成，存在合成数据偏差；无参考音频的运动-声音一致性评测本身可靠性存疑；未报告推理延迟与参数量。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-22/">← 返回 2026-12-22 速递</a></div>
