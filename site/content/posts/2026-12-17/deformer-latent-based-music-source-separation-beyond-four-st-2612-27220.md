---
title: "DeFormer: Latent-Based Music Source Separation Beyond Four Stems"
date: 2026-12-17T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#乐器分离"]
summary: "DeFormer 将音乐源分离从 4 轨扩展到 12 个乐器组，用跨源交互架构与稀疏监督训练配方，在留出集上取得 6.59 dB 平均 cSDR。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#乐器分离</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#乐器分离</span> <span class="tag-pill tag-pill-soft">#音乐源分离</span> <span class="tag-pill tag-pill-soft">#多源分离</span> <span class="tag-pill tag-pill-soft">#主观评测</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.27220</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-16</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.27220" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.27220" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>DeFormer 将音乐源分离从 4 轨扩展到 12 个乐器组，用跨源交互架构与稀疏监督训练配方，在留出集上取得 6.59 dB 平均 cSDR。
</div>

## 👥 作者与机构

**Or Tal** ¹ · Yossi Adi

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做音乐源分离与多源分离的研究者阅读。建议通读，重点看架构中跨源交互模块的设计（§3）与稀疏/偏斜监督的训练配方（§4），并核对表 1 的 12 轨 cSDR 对比与人类听测结果；若关注工程落地，可先看推理开销与 12 轨输出的后处理细节。

## 🌍 研究背景

音乐源分离长期以 4 轨约定（drums/bass/vocals/other）为主，Demucs、BSRNN 等系统在该设定下已接近饱和，但 other 轨把大量乐器混在一起，限制了混音、重混与下游编辑应用。扩展到 12 个乐器组后，目标分布更稀疏、频谱与音色纠缠更严重，现有 4 轨模型直接迁移会因类别不平衡与细粒度区分不足而性能下降。本文要解决的是如何在稀疏且偏斜的监督下，让模型对 12 个乐器组做出稳定分离。

## 💡 核心创新

1. 将分离目标从 4 轨扩展到 12 个乐器组 stem
2. 扩展跨源交互的分离架构，增强源间信息交换
3. 面向稀疏与偏斜监督的训练配方（重加权/采样策略）
4. 领域专家参与的主观听测，评估音质与相邻源串扰

## 🏗️ 模型架构

摘要未给出完整网络细节。整体为基于 latent 的分离模型：输入立体声混音，经编码器映射到 latent 表示，主干在分离过程中扩展跨源交互（cross-source interaction），使各源分支在 latent 空间相互交换信息以区分细粒度乐器组，再解码输出 12 路乐器组 stem。训练侧采用适配稀疏、偏斜监督的配方，缓解部分乐器组样本稀少导致的优化失衡。摘要未报告参数量与具体主干网络名。

## 📚 数据集

- 未在摘要中说明的训练数据集（训练）
- 作者自建的 held-out 评估集（评估，12 个乐器组目标）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| mean cSDR (12 targets) | held-out set | 四个重训练基线中最优者 5.53 | **6.59** | +1.06 dB |

摘要仅给出留出集上 12 目标平均 cSDR 为 6.59 dB，比同目标数下重训练的四个基线中最优者高 1.06 dB。另有人类主观听测，由具备专业音乐制作背景的领域专家标注，在整体音质与相邻源串扰两项上均显示明显差距。摘要未给出消融实验、推理效率或跨数据集泛化结果。

## 🎯 结论与影响

最强结论是：在 12 轨细粒度设定下，跨源交互架构加稀疏监督训练配方可稳定超越同目标数重训练的基线，且主观听测同样占优。这为超出 4 轨约定的音乐源分离提供了可复用的任务设定与训练思路，对混音、重混与乐器级音频编辑等工业场景有直接意义。

## ⚠️ 局限与未解决问题

摘要未说明训练数据来源与 12 个乐器组的具体划分，也未报告参数量、推理延迟与消融实验，无法判断增益来自架构还是训练配方。基线均为作者自行重训练，缺少与公开 12 轨系统的对比；主观听测的样本量、评分协议与显著性检验未在摘要中给出。

---

<div class="paper-footer"><span>评分：8.8</span><span>原始：7.8</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-17/">← 返回 2026-12-17 速递</a></div>
