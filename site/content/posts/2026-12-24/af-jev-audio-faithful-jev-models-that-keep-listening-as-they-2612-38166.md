---
title: "AF-JEV: Audio-Faithful JEV Models That Keep Listening as They Learn New Skills"
date: 2026-12-24T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频理解"]
summary: "提出AF-JEV与Prosody-Contrast Replay，用韵律对比压力样本替代部分重放数据，使JEV模型在无回放增量学习中保持对音频的依赖。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音频理解</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#持续学习</span> <span class="tag-pill tag-pill-soft">#音频问答</span> <span class="tag-pill tag-pill-soft">#重放策略</span> <span class="tag-pill tag-pill-soft">#多模态大模型</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.38166</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-23</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.38166" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.38166" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出AF-JEV与Prosody-Contrast Replay，用韵律对比压力样本替代部分重放数据，使JEV模型在无回放增量学习中保持对音频的依赖。
</div>

## 👥 作者与机构

**Yang Liu** ¹ · Yifeng Fan · Li Wan · Yiteng Huang · Florian Pinel · Yong Xu · Jinxi Guo · Surya Appini · … 等 6 人

**机构**：Meta

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做音频大模型持续学习与灾难性遗忘的研究者阅读。建议重点看PCR的数据选择策略（压力样本构造与替换比例）以及53任务对比表；若关注工业部署，可先看同文本压力对实验与技能保持的权衡分析。

## 🌍 研究背景

JEV类模型用单次前向直接输出音频决策（谁在说、怎么说、在哪），避免自回归解码，适合低延迟场景。但用adapter增量加新技能且不做replay时，模型会逐渐忽略音频输入、退化为依赖文本先验，即“停止聆听”。已有工作多关注replay数量，未系统研究replay内容的选择；本文要解决的是在同等算力预算下如何挑选真正迫使模型听音频的重放数据。

## 💡 核心创新

1. Prosody-Contrast Replay：用韵律对比压力样本替换部分重放数据
2. Choice/Noul/Score三原语统一选择、二分类与打分任务
3. 同文本压力对评测协议，直接度量模型是否依赖音频
4. 在Qwen2-Audio上验证PCR的模型无关性

## 🏗️ 模型架构

基于开源权重Muse Spark Open构建AF-JEV，输入为音频与文本提示，经音频编码器与语言主干融合后，通过Choice（候选选择）、Noul（二元判断）、Score（打分）三个输出原语直接给出决策，无需解码生成。训练阶段采用adapter增量学习，并用PCR在固定重放预算内挑选答案依赖韵律强调的压力样本参与重放，以维持音频忠实性。摘要未给出参数量。

## 📚 数据集

- 53项音频决策任务集合（训练与评估，含选择/判断/打分）
- 同文本韵律压力对评测集（评估音频忠实性）
- Qwen2-Audio迁移实验任务（评估PCR模型无关性）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| 同文本压力对准确率 | 同文本韵律压力对 | 匹配重放（matched replay） | **AF-JEV + PCR** | +5.2 points |

摘要仅给出同文本压力对上的+5.2点提升，并称对其他技能无可检测的性能损失。扩展到53项任务后，AF-JEV在所有可直接对比的基准配置上持平或优于AudioJev、Qwen-Audio-Jev与Optio-Audio-Jev。Qwen2-Audio上的实验表明PCR可迁移到其他主干。摘要未报告消融细节、推理延迟或参数量。

## 🎯 结论与影响

最强结论是“重放什么而非重放多少”决定JEV模型是否持续聆听音频。该结论为音频大模型的无回放增量学习提供了数据选择视角，对需要低延迟音频决策的工业场景（如说话人/情绪/方位判断）有直接参考价值。

## ⚠️ 局限与未解决问题

摘要未给出压力样本构造细节、替换比例消融与推理开销；53任务对比仅称“可直接对比配置”，缺少完整数值表；压力对提升5.2点是否伴随其他任务微小退化未量化；未报告模型规模与延迟。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-24/">← 返回 2026-12-24 速递</a></div>
