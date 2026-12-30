---
title: "UniDiar: Joint Diarization of Speakers and Anonymous Sound Events"
date: 2026-12-30T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#说话人日志"]
summary: "UniDiar 用共享解码器联合预测匿名说话人轨迹与匿名非语音事件轨迹，无需注册或预定义事件词表。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#说话人日志</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#说话人日志</span> <span class="tag-pill tag-pill-soft">#声音事件检测</span> <span class="tag-pill tag-pill-soft">#联合建模</span> <span class="tag-pill tag-pill-soft">#置换不变训练</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.46179</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-29</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.46179" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.46179" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>UniDiar 用共享解码器联合预测匿名说话人轨迹与匿名非语音事件轨迹，无需注册或预定义事件词表。
</div>

## 👥 作者与机构

**Zihao Quan** ¹ · Hang Chen · Jun Du · Qing Wang · Sabato Marco Siniscalchi · Ya Jiang · Boyuan Dong · Shuaipeng Zhang

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做说话人日志与声音事件检测联合建模的研究者阅读。值得通读，重点看 §3 共享解码器与查询交互设计、置换不变匹配损失，以及表 2 中与角色学习基线的对比；可先看合成混合实验的消融部分。

## 🌍 研究背景

说话人日志（diarization）与声音事件检测（SED）长期分开处理：前者依赖聚类或端到端 EEND，后者依赖预定义事件类别的分类头。二者在会议场景中相互干扰，且非语音事件往往没有固定词表、说话人也无注册信息。现有联合系统多依赖已知事件类别或查询角色先验，难以处理匿名、开放的事件集合。本文要解决的是在单通道音频上同时输出匿名说话人轨迹与匿名非语音事件轨迹的问题。

## 💡 核心创新

1. 共享解码器中说话人查询与事件查询交互
2. 说话人与事件分组各自独立输出头
3. 两组均采用置换不变匹配训练
4. 无需说话人注册与预定义事件词表

## 🏗️ 模型架构

输入为单通道音频特征，经编码器提取帧级表示后送入共享 Transformer 解码器。解码器同时接收说话人查询与事件查询两组可学习 query，二者在自注意力层中交互；随后分别经说话人输出头和事件输出头，预测每个 query 的活动区间与类别无关的匿名轨迹。训练时两组分别做置换不变匹配（匈牙利匹配）计算损失，推理时按阈值与重叠规则解码出说话人轨迹和非语音事件轨迹。摘要未给出参数量。

## 📚 数据集

- 三个会议语料（训练/评估，说话人日志）
- DESED（评估，声音事件检测）
- 合成混合数据（评估，说话人与非语音事件联合日志）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| macro-average speaker DER | 三个会议语料 | clean speaker-only baseline 13.06% | **13.30%** | +0.24 个百分点（略差） |
| audio DER | DESED | 未给出 | **38.31%** | — |
| speaker DER | 合成混合 | 未给出 | **16.34%** | — |
| non-speech event DER | 合成混合 | 未给出 | **28.68%** | — |
| event DER / speaker DER | 合成混合 | query-role 学习系统 | **event DER 降 1.94 个百分点，speaker DER 升 0.10 个百分点** | -1.94 / +0.10 个百分点 |

摘要给出：三会议语料 macro-average speaker DER 13.30%，仅比纯说话人基线 13.06% 高 0.24 个百分点，说明联合建模对说话人日志的干扰很小；DESED 上 audio DER 38.31%；合成混合上 speaker DER 16.34%、非语音事件 DER 28.68%。与学习查询角色的系统相比，事件 DER 降低 1.94 个百分点，说话人 DER 仅增加 0.10 个百分点。摘要未报告消融细节与推理效率。

## 🎯 结论与影响

最强结论是：在几乎不损失说话人日志性能的前提下，同一模型可输出匿名非语音事件轨迹，且优于显式学习查询角色的方案。这为会议场景下说话人与声音事件的统一日志提供了可行路径，对会议转写、音频检索等工业应用有参考价值，但事件 DER 仍偏高。

## ⚠️ 局限与未解决问题

事件 DER 在 DESED 上 38.31%、合成混合上 28.68%，绝对性能仍有限；联合建模使说话人 DER 略差于纯说话人基线；摘要未给出消融、推理延迟与参数量，也未说明真实会议语料中非语音事件的标注来源与评估方式，跨域泛化性存疑。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-30/">← 返回 2026-12-30 速递</a></div>
