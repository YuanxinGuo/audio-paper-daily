---
title: "Audio-NSP: Data-Centric Semi-Autoregressive Generation for Large Audio-Language Models"
date: 2026-12-18T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频生成"]
summary: "Audio-NSP 通过数据重构与模态感知动态截断，在预训练 LALM 上实现半自回归并行解码，最高 3.42 倍加速。"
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
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#大音频语言模型</span> <span class="tag-pill tag-pill-soft">#半自回归解码</span> <span class="tag-pill tag-pill-soft">#多token预测</span> <span class="tag-pill tag-pill-soft">#推理加速</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.28142</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-17</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.28142" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.28142" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>Audio-NSP 通过数据重构与模态感知动态截断，在预训练 LALM 上实现半自回归并行解码，最高 3.42 倍加速。
</div>

## 👥 作者与机构

**Liang Cao** ¹ · Xize Cheng · Dongjie Fu · Weihao Wu · Fuming You · Zhiyong Wu · Haifeng Hu

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做大音频语言模型推理加速与解码策略的研究者阅读。值得通读，重点看块状注意力序列重构的数据构造细节与模态感知动态截断的阈值设定，并对照表 2 中与 Multi-Token Prediction 基线的质量-速度权衡曲线。

## 🌍 研究背景

大音频语言模型（LALM）通常以自回归方式逐 token 解码长音频序列，推理延迟高，难以满足实时交互需求。已有的加速路线包括投机解码、多 token 预测（MTP）与半自回归解码，但多需改动模型结构或额外训练预测头。本文希望在不修改预训练 LALM 架构的前提下，仅通过数据中心的监督微调激活半自回归并行生成，并解决文本与音频 token 熵差异导致的解码退化问题。

## 💡 核心创新

1. 块状注意力重构训练序列，无需改架构即可并行预测多 token
2. 模态感知动态截断：文本严格阈值、音频宽松阈值
3. 纯数据中心 SFT 激活半自回归解码，兼容预训练 LALM

## 🏗️ 模型架构

输入为文本与音频 token 交错序列，经预训练 LALM 主干（摘要未指明具体模型）处理。核心改动在数据侧：将训练序列按块重排并施加块状注意力掩码，使同一块内多个 token 可并行预测；推理时采用模态感知动态截断，对文本 token 使用严格置信度阈值、对音频 token 使用宽松阈值，动态决定每步并行生成的 token 数，避免退化为单步解码。输出为并行生成的音频 token 序列。摘要未给出参数量。

## 📊 实验结果

摘要仅给出加速比最高 3.42x，并称在质量保持上显著优于 Multi-Token Prediction 基线，但未列出具体数据集、指标数值或消融结果，无法核对质量-速度权衡的定量细节。

## 🎯 结论与影响

最强结论是：仅靠数据重构与模态感知截断即可在预训练 LALM 上获得最高 3.42x 加速且质量优于 MTP 基线。这为 LALM 实时部署提供了一条低侵入的加速路径，也提示音频 token 高熵特性需要专门的解码策略。

## ⚠️ 局限与未解决问题

摘要未给出具体数据集、评测指标与数值，缺少消融与延迟/显存开销报告；3.42x 为最高值而非平均值；模态感知阈值需人工设定，跨模型与跨音频域的泛化性未验证。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-18/">← 返回 2026-12-18 速递</a></div>
