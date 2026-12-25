---
title: "ACE Music v1 Flash: Loop Is All You Need for SOTA Music Generation"
date: 2026-12-25T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音乐生成"]
summary: "提出循环Transformer文本到歌曲模型，1.95B参数实现32层深度，并支持流式音频输出。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音乐生成</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#音乐生成</span> <span class="tag-pill tag-pill-soft">#流式生成</span> <span class="tag-pill tag-pill-soft">#循环Transformer</span> <span class="tag-pill tag-pill-soft">#扩散模型</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.40640</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-24</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner"><div class="oc-headline"><span class="oc-pulse"></span><span class="oc-title">本论文已开源</span><span class="oc-hint">点击下方卡片直达对应资源</span></div><div class="oc-grid"><a class="oc-chip oc-chip-proj" href="https://acemusic.ai/acemusic-v1-flash/" target="_blank" rel="noopener"><span class="oc-icon">🌐</span><span class="oc-text"><span class="oc-label">项目主页</span><span class="oc-sub">acemusic.ai/acemusic-v1-flash/</span></span></a><a class="oc-chip oc-chip-demo" href="https://acemusic.ai/acemusic-v1-flash/" target="_blank" rel="noopener"><span class="oc-icon">🔊</span><span class="oc-text"><span class="oc-label">在线 Demo</span><span class="oc-sub">acemusic.ai/acemusic-v1-flash/</span></span></a></div></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.40640" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.40640" target="_blank" rel="noopener">📑 PDF</a><a class="rsrc rsrc-proj" href="https://acemusic.ai/acemusic-v1-flash/" target="_blank" rel="noopener">🌐 项目主页</a><a class="rsrc rsrc-demo" href="https://acemusic.ai/acemusic-v1-flash/" target="_blank" rel="noopener">🔊 Demo</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出循环Transformer文本到歌曲模型，1.95B参数实现32层深度，并支持流式音频输出。
</div>

## 👥 作者与机构

**Junmin Gong** ¹ · Junyan Jiang · Shengyuan Xu · Sen Wang · Yulin Song · Wenxiao Zhao · Jing Guo · Ruibin Yuan

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合关注音乐生成、流式生成与高效Transformer架构的研究者阅读。建议重点看循环层复用机制与流式扩散渲染两节，以及WildSongBench上的对比表；若关注推理延迟，可先看RTX 3080 Ti上的首窗延迟实验。

## 🌍 研究背景

文本到歌曲生成此前多依赖大规模自回归或扩散模型，参数量大、难以在消费级设备部署，且通常需等整首歌生成完毕才能输出音频。现有开源基线在歌曲质量与推理效率间难以兼顾，流式生成能力也普遍缺失。本文旨在用循环Transformer压缩参数同时保持深度，并借助流式扩散渲染实现低延迟输出。

## 💡 核心创新

1. 循环Transformer复用8个中间层，1.95B参数执行32层
2. 学习循环次数分布，单checkpoint支持1/2/3次循环
3. 流式flow-matching扩散Transformer按重叠窗口渲染
4. speculative drafter缩短首窗等待时间

## 🏗️ 模型架构

输入为用户文本prompt，模型先生成歌曲计划、可选ABC记谱（旋律与和弦）及25 Hz语义音乐token。主干为循环Transformer，仅1.95B参数，通过复用8个中间层在默认深度下每token执行32层，训练时学习循环次数分布使单checkpoint可运行1至3次循环。随后由仅在整首歌上训练的flow-matching扩散Transformer对token流做重叠窗口渲染，配合speculative drafter加速首窗输出。

## 📚 数据集

- WildSongBench（评估，歌曲质量与流式延迟）

## 📊 实验结果

摘要称在WildSongBench上歌曲质量超过最强开源基线，并在RTX 3080 Ti或M5 Max笔记本上约7秒内开始流式输出音频。摘要未给出具体指标数值、消融实验或与其他基线的逐项对比，因此无法量化提升幅度。

## 🎯 结论与影响

本文最强结论是循环Transformer以1.95B参数实现32层深度并支持流式歌曲生成，首窗延迟约7秒。该工作为高效音乐生成与流式渲染提供了可复用范式，对消费级设备上的实时音乐生成落地有参考意义。

## ⚠️ 局限与未解决问题

摘要未报告客观指标数值与消融实验，循环次数对质量的影响缺乏量化；流式渲染与整曲训练的分布差异未讨论；仅提及WildSongBench，跨数据集泛化与推理延迟的完整数据缺失。

## 🔗 开源资源

- **项目主页**：<https://acemusic.ai/acemusic-v1-flash/>
- **Demo / 试听**：<https://acemusic.ai/acemusic-v1-flash/>

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-25/">← 返回 2026-12-25 速递</a></div>
