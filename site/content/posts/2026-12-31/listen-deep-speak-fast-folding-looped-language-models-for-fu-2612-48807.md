---
title: "Listen Deep, Speak Fast: Folding Looped Language Models for Full-Duplex Spoken Dialogue"
date: 2026-12-31T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音对话"]
summary: "提出DuplexLoop，将循环语言模型的多层迭代折叠到更少的前向传播中，在保持全双工对话推理精度的同时，将逐token解码加速约2至4倍。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音对话</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#全双工对话</span> <span class="tag-pill tag-pill-soft">#循环语言模型</span> <span class="tag-pill tag-pill-soft">#LoRA</span> <span class="tag-pill tag-pill-soft">#推理加速</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.48807</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-30</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.48807" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.48807" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出DuplexLoop，将循环语言模型的多层迭代折叠到更少的前向传播中，在保持全双工对话推理精度的同时，将逐token解码加速约2至4倍。
</div>

## 👥 作者与机构

**Shuxin Zhuang** ¹ · Wenpeng Zhang · Changyi Ma · Runsheng Yu

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合研究全双工语音对话、循环语言模型与推理加速的读者。建议通读，重点看Fold-LoRA的折叠机制与fused replay如何恢复跨轮对话历史，以及表1中1.4B/2.6B骨干在单循环与双循环折叠下的延迟与精度权衡。

## 🌍 研究背景

全双工语音对话模型支持自然实时交互，但在复杂推理任务上表现不足。循环语言模型通过共享层重复计算来加深隐式推理，是提升推理能力的可行路径，但直接用于实时对话会带来显著延迟。作者观察到额外循环的延迟代价在听与说之间不对称：听端音频嵌入可在chunk内并行处理，而自回归解码需为每个生成token付出全部循环代价；简单减少说话端循环深度又会严重损失推理精度。本文要解决的是如何在保持深度迭代推理的同时加速解码。

## 💡 核心创新

1. 提出听/说不对称的循环折叠框架DuplexLoop
2. Fold-LoRA将多循环计算压缩为更少说话端前向传播
3. 复用深层音频KV状态以保留听觉上下文
4. fused replay跨轮恢复全深度对话历史

## 🏗️ 模型架构

输入为分块音频嵌入与对话历史。听端保留完整四循环深度迭代，在chunk内并行处理音频嵌入并缓存深层音频KV状态；说话端引入Fold-LoRA，将原本多循环的共享层计算折叠为单次或两次前向传播，并复用听端缓存的深层音频KV状态；跨轮通过fused replay重建全深度对话历史。骨干为1.4B与2.6B循环语言模型，输出为自回归生成的语音token，配合轮次转换行为。

## 📚 数据集

- Spoken GSM8K（评估，域内推理准确率）
- 域外推理基准（评估，摘要未具名）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| 逐token解码加速比 | 1.4B/2.6B骨干 | 原生四循环推理 1× | **单循环折叠约4×，双循环折叠约2×** | +4× / +2× |
| 域内推理准确率差距 | Spoken GSM8K | 原生四循环推理 | **单循环折叠差距≤4.4pp，双循环折叠≤0.4pp** | -4.4pp / -0.4pp |
| chunk到达至首音频时间 | 全双工对话 | 原生四循环推理 | **单循环折叠减半以上** | >50% 降低 |

摘要给出：在1.4B与2.6B骨干上，单循环与双循环折叠分别将逐token解码加速约4倍与2倍；单循环折叠将chunk到达至首音频时间减半以上，域内推理准确率与原生四循环差距在4.4个百分点内，双循环折叠缩小至0.4个百分点内；在紧延迟预算下，单循环折叠在Spoken GSM8K上甚至超过四循环推理。轮次转换行为接近原生四循环。摘要未给出具体消融与域外数据数值。

## 🎯 结论与影响

最强结论是听端保留深度循环、说端折叠循环的不对称设计可在几乎不损失推理精度的前提下获得数倍解码加速。该思路为循环语言模型在实时语音对话中的部署提供了可行路径，对全双工对话系统的延迟优化有直接参考价值，也提示推理深度可按模态与阶段差异化分配。

## ⚠️ 局限与未解决问题

摘要未报告参数量增量、显存占用与端到端延迟分解；域外推理基准未具名，泛化性证据有限；轮次转换仅称接近原生四循环，缺少客观指标；Fold-LoRA与fused replay的消融细节未在摘要中给出。

---

<div class="paper-footer"><span>评分：7.2</span><span>原始：7.2</span><a href="/audio-paper-daily/posts/2026-12-31/">← 返回 2026-12-31 速递</a></div>
