---
title: "Listen, Look Up, Learn: Towards Recursively Self-Improving Automatic Speech Recognition"
date: 2026-12-09T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音识别"]
summary: "提出 RSI-ASR，利用域词典让 ASR 模型自我重解码纠正错误词，生成精炼伪标签迭代自训练，实现无外部模型的无监督递归自我提升。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音识别</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#自训练</span> <span class="tag-pill tag-pill-soft">#伪标签</span> <span class="tag-pill tag-pill-soft">#无监督域适应</span> <span class="tag-pill tag-pill-soft">#错误纠正</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.12673</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-08</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.12673" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.12673" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出 RSI-ASR，利用域词典让 ASR 模型自我重解码纠正错误词，生成精炼伪标签迭代自训练，实现无外部模型的无监督递归自我提升。
</div>

## 👥 作者与机构

**Donghang Wu** ¹ · Yizhou Peng · Aulia Adila · Kunat Pipatanakul · Anocha Sutaveephamochanon · Yixian Tan · Jonathan Heng · Eng-Siong Chng

**机构**：南洋理工大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做 ASR 域适应、自训练/伪标签、半监督的读者。值得通读，重点看 §3 的重解码与掩码损失设计，以及表 2/表 3 中四模型两域的一致性提升与推理时去词典的对比。可先看方法流程图再核对消融。

## 🌍 研究背景

ASR 在域外数据上性能下降，主流做法是用外部教师模型或强 LM 做伪标签筛选与自训练，依赖额外模型与算力。痛点在于：伪标签质量受限于外部监督源，且难以自我纠错。本文要回答：ASR 模型能否仅凭自身在无标注语音上递归自我改进，不借助外部模型做数据过滤或监督。

## 💡 核心创新

1. 用域词典候选让模型重解码并恢复初次误识词
2. 以高置信修正替换不确定词、掩码未解决词的训练损失
3. 多轮递归自训练，每轮模型检测并纠正上一轮错误
4. 推理时无需词典辅助仍优于词典解码基线

## 🏗️ 模型架构

输入为原始音频，经 ASR 主干（摘要未指明具体网络，实验覆盖四种 ASR 模型）编码解码得到首轮转写；对低置信/不确定词，从域词典取候选词，固定上下文重新解码原音频，得到高置信修正词替换原词，未解决词在训练损失中被 mask。精炼伪标签用于下一轮微调，形成递归闭环。摘要未给参数量。

## 📚 数据集

- 两个不同领域的无标注语音（训练/自训练，具体名称摘要未给出）
- 对应领域测试集（评估，具体名称摘要未给出）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| WER | 两个领域测试集（四模型） | 原模型 + 词典辅助解码 | **RSI-ASR（推理不用词典）** | -3.61~-10.24 个百分点 |

在四种 ASR 模型、两个不同领域上均取得一致 WER 下降，说明方法不依赖特定架构。关键结论是推理阶段去掉词典辅助后仍优于原模型的词典辅助解码，表明提升来自模型自身能力而非推理期外部信息。摘要未给逐模型数值、消融与效率指标。

## 🎯 结论与影响

最强结论：ASR 可仅凭自身与域词典在无标注语音上递归自我改进，推理时无需外部辅助。这为低成本域适应与自监督式迭代训练提供新思路，工业上可减少对教师模型和人工标注的依赖。

## ⚠️ 局限与未解决问题

依赖域词典质量与覆盖度，词典缺失领域可能失效；仅报 WER 相对提升，缺逐模型数值、轮数消融、计算开销与推理延迟；未与教师模型蒸馏等强自训练基线全面对比；两域选择可能带来偏差。

---

<div class="paper-footer"><span>评分：7.2</span><span>原始：7.2</span><a href="/audio-paper-daily/posts/2026-12-09/">← 返回 2026-12-09 速递</a></div>
