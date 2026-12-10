---
title: "IntentSep: Semantic Intent-Guided Speech Separation with Contrastive Alignment"
date: 2026-12-10T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音分离"]
summary: "用LLM从转写推断说话人交际意图，经FiLM注入SepFormer，并加音频-文本对比对齐，Libri2Mix上SI-SDRi较SepFormer提升0.60 dB。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero hero-focus">
<div class="hero-score">
<div class="score-num">7.8</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前50%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音分离</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音分离</span> <span class="tag-pill tag-pill-soft">#多模态语义引导</span> <span class="tag-pill tag-pill-soft">#对比学习</span> <span class="tag-pill tag-pill-soft">#FiLM</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.14316</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-09</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.14316" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.14316" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>用LLM从转写推断说话人交际意图，经FiLM注入SepFormer，并加音频-文本对比对齐，Libri2Mix上SI-SDRi较SepFormer提升0.60 dB。
</div>

## 👥 作者与机构

**Sk Ahammad Fahad** ¹ · Akshita Abrol · Yu Haotong · Rajesh Gupta · Wen Shan · Zhengkui Wang

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做语音分离与语义/多模态引导方向的研究者阅读。值得通读，重点看§3的意图推断与FiLM注入方式、§4的对比对齐损失设计，以及表2的SI-SDRi与参数量对比；同时留意意图标签的获取方式与推理时是否依赖转写，这决定落地可行性。

## 🌍 研究背景

现有语音分离系统主要依赖说话人身份、音高、音色等低层声学线索，主流方法如SepFormer、Conv-TasNet在WSJ0-2mix、Libri2Mix上已较强，但在说话人音色相近或需按交际角色区分的真实对话中易失效。本文试图引入LLM推断的高层交际意图作为额外监督信号，弥补纯声学线索的不足。

## 💡 核心创新

1. 用LLM从转写推断说话人交际意图并编码为语义嵌入
2. 通过FiLM将意图嵌入注入SepFormer主干
3. 引入音频-文本对比对齐损失联合优化声学保真与语义判别

## 🏗️ 模型架构

输入为混合语音波形，经SepFormer（Transformer掩码分离主干）得到多路分离语音；同时将转写送入LLM推断每个说话人的意图描述，经文本编码器得到语义嵌入，通过Feature-wise Linear Modulation（FiLM）对SepFormer中间特征做逐通道仿射调制；训练时联合SI-SDR重建损失与音频-文本对比对齐损失，使分离语音与对应意图语义一致。摘要称仅带来少量额外参数。

## 📚 数据集

- Libri2Mix（训练与评估）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| SI-SDRi | Libri2Mix | SepFormer | **SepFormer + IntentSep** | +0.60 dB |

摘要仅报告Libri2Mix上相对SepFormer的0.60 dB SI-SDRi提升，并强调额外参数很少。未给出PESQ、SDR、WER等指标，也未提供消融（如去掉对比损失或FiLM的对比）、跨数据集泛化与推理开销数据，实验信息较为单薄。

## 🎯 结论与影响

最强结论是高层语义意图先验可为声学特征提供互补信息，带来可测的分离增益。这为语义引导语音分离开辟方向，若意图线索可靠，或可服务于医疗、教育等按角色区分的对话场景；但增益幅度有限，工业落地仍需验证意图获取成本。

## ⚠️ 局限与未解决问题

增益仅0.60 dB且只在Libri2Mix单一数据集验证；意图依赖LLM从转写推断，推理时需ASR转写，引入延迟与误差传播；缺少消融、对比损失权重敏感性、参数量与推理延迟报告，也未与语义/多模态引导类基线对比。

---

<div class="paper-footer"><span>评分：7.8</span><span>原始：6.8</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-10/">← 返回 2026-12-10 速递</a></div>
