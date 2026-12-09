---
title: "StripeAttn: Continuous Temporal Stripes for Training-Free Sparse Attention in Joint Audio-Video Generation"
date: 2026-12-09T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频生成"]
summary: "针对音视频联合扩散Transformer注意力开销大的问题，提出免训练稀疏注意力StripeAttn，仅稀疏化视频token注意力，实现1.767倍端到端加速且质量不降。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">7.2</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音频生成</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#扩散模型加速</span> <span class="tag-pill tag-pill-soft">#稀疏注意力</span> <span class="tag-pill tag-pill-soft">#音视频联合生成</span> <span class="tag-pill tag-pill-soft">#多模态生成</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.12344</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-08</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.12344" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.12344" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>针对音视频联合扩散Transformer注意力开销大的问题，提出免训练稀疏注意力StripeAttn，仅稀疏化视频token注意力，实现1.767倍端到端加速且质量不降。
</div>

## 👥 作者与机构

**Qirui Chen** ¹ · Lunjie Zhu · Yumeng Zhang · Jun Zhang

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做扩散模型推理加速、音视频联合生成、稀疏注意力的研究者阅读。值得通读：重点看§3的时序条纹设计与多模态路由模块，以及§4的Paged FlashAttention-3零拷贝实现；实验部分先看表2的VBench 16维对比与加速比数据，再看消融验证各设计贡献。

## 🌍 研究背景

音视频联合扩散Transformer（如MiniMax-H3）生成质量高但计算昂贵，注意力占去噪时间66%，其中视频token占序列98%以上，是主要开销来源。已有稀疏注意力方法多针对纯视频或纯文本生成，忽略了音频在联合生成中的作用；现有音视频加速方案又需昂贵额外训练。本文要在免训练前提下，利用视频token注意力集中在自身空间条纹的实证规律，稀疏化视频token间注意力以降低开销。

## 💡 核心创新

1. 发现远帧注意力集中于自身空间条纹的规律，据此设计连续时序条纹稀疏模式
2. 多模态路由模块用文本/音频/视频query检索语义对齐的视频块补充空间上下文
3. 零拷贝Paged FlashAttention-3直接访问散列key，把理论稀疏转为实际加速
4. 仅稀疏视频token注意力，文本与音频注意力保持精确

## 🏗️ 模型架构

输入为文本、音频、视频三模态token序列，主干为联合音视频扩散Transformer（MiniMax-H3）。对视频token间注意力，按连续时序条纹加局部窗口构造稀疏掩码以保留局部运动与跨帧音画一致性；多模态路由模块以文本、音频、视频query检索语义对齐的视频块，补充远距离空间上下文；文本与音频注意力保持稠密精确。执行层采用零拷贝Paged FlashAttention-3直接访问散列key，避免gather开销，将稀疏性转化为实际wall-clock加速。摘要未给出参数量。

## 📚 数据集

- JavisBench-mini（评估，音视频同步与生成质量）
- VBench（评估，16维视频生成质量）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| 端到端加速比 | MiniMax-H3全去噪步 | 竞争加速方法 | **1.767x** | 优于所有对比方法 |
| VBench Total | VBench | 80.74% | **82.21%** | +1.47% |
| KVD / FAD | JavisBench-mini | 对比方法 | **最低** | 最优 |
| TV-IB / CLIP / CLAP | JavisBench-mini | 对比方法 | **最优** | 最优 |

在MiniMax-H3上逐去噪步评估，StripeAttn取得1.767倍端到端加速，超过所有对比方法。质量方面在JavisBench-mini上取得最低KVD与FAD、最佳TV-IB/CLIP/CLAP，并保持音画同步；VBench 16维中12维提升，Total从80.74%升至82.21%。摘要未给出各设计模块的消融数值与显存占用。

## 🎯 结论与影响

最强结论是免训练稀疏注意力可在不损甚至提升生成质量的前提下带来1.767倍实际加速。这为音视频联合扩散模型的推理加速提供了无需重训的实用路径，也提示多模态路由可反哺生成质量。工业落地可显著降低高分辨率音视频生成的推理成本。

## ⚠️ 局限与未解决问题

摘要未报告消融实验量化各模块贡献，也未给出显存占用与不同分辨率/时长下的加速稳定性；仅在MiniMax-H3单一模型上验证，泛化性未知；VBench提升是否源于稀疏正则化缺乏分析；与需训练的加速方法对比细节不足。

---

<div class="paper-footer"><span>评分：7.2</span><span>原始：7.2</span><a href="/audio-paper-daily/posts/2026-12-09/">← 返回 2026-12-09 速递</a></div>
