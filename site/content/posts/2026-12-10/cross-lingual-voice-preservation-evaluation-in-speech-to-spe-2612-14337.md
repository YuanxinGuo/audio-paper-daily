---
title: "Cross-Lingual Voice-Preservation Evaluation in Speech-to-Speech Translation"
date: 2026-12-10T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音翻译"]
summary: "提出两阶段跨语言音色保持评估框架，通过双语身份适配与排序蒸馏改进WavLM，并引入PairAcc指标。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">6.8</div>
<div class="score-stars">★★★☆☆</div>
<div class="score-tier">中等</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音翻译</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#说话人相似度评估</span> <span class="tag-pill tag-pill-soft">#跨语言</span> <span class="tag-pill tag-pill-soft">#WavLM</span> <span class="tag-pill tag-pill-soft">#语音到语音翻译</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.14337</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-09</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner"><div class="oc-headline"><span class="oc-pulse"></span><span class="oc-title">本论文已开源</span><span class="oc-hint">点击下方卡片直达对应资源</span></div><div class="oc-grid"><a class="oc-chip oc-chip-code" href="https://github.com/QwenAudio/FunResearch/tree/main/S2ST-VoiceEval" target="_blank" rel="noopener"><span class="oc-icon">💻</span><span class="oc-text"><span class="oc-label">代码仓库</span><span class="oc-sub">QwenAudio/FunResearch/tree/main/S2ST-VoiceEval</span></span></a></div></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.14337" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.14337" target="_blank" rel="noopener">📑 PDF</a><a class="rsrc rsrc-code" href="https://github.com/QwenAudio/FunResearch/tree/main/S2ST-VoiceEval" target="_blank" rel="noopener">💻 代码</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出两阶段跨语言音色保持评估框架，通过双语身份适配与排序蒸馏改进WavLM，并引入PairAcc指标。
</div>

## 👥 作者与机构

**Wenrui Liang** ¹ · Yuxiang Zhao · Zhiyun Fan · Yu Pu · Baiji Liu · Tianhong Zhou · Zhifu Gao · Xiangang Li

**机构**：阿里巴巴

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做S2ST系统评测、说话人验证与跨语言音色保持的研究者阅读。建议重点看§3的两阶段框架（双语身份适配+排序蒸馏）与§4的PairAcc定义及EMIME实验表，代码已开源可直接复现评估流程。

## 🌍 研究背景

语音到语音翻译（S2ST）需在翻译后保持说话人音色，但跨语言评测中语言失配会扭曲说话人相似度并导致输出排序反转。此前常用源语言参考或目标语言参考计算相似度，前者受语言失配影响，后者在实际中难以获得。本文要解决的是：在没有目标语言参考的实用条件下，如何让跨语言音色保持评估与人类判断更一致。

## 💡 核心创新

1. 两阶段框架：先做双语身份适配改善跨语言说话人表征
2. 将目标语言参考导出的排序偏好蒸馏到源参考打分中
3. 训练全程保留语言正则化以抑制语言失配
4. 提出PairAcc成对排序准确率评估指标

## 🏗️ 模型架构

以WavLM为骨干提取语音表征，第一阶段进行双语身份适配，用双语说话人数据微调使跨语言embedding对齐；第二阶段以目标语言参考构造的成对排序偏好为教师信号，蒸馏到仅用源语言参考的打分器中，训练中保留语言正则化损失。输出为成对相似度打分，用于判断哪路输出音色更接近参考。摘要未给出参数量。

## 📚 数据集

- EMIME中英双语数据集（评估，含人类与代理PairAcc评测）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| Human PairAcc | EMIME (Mandarin-English) | WavLM baseline | **78.53%** | +6.78 pp |
| Proxy PairAcc | EMIME (Mandarin-English) | WavLM baseline | **75.26%** | 未给出基线具体值 |

在EMIME中英数据上，适配后的WavLM评估器取得78.53% Human PairAcc与75.26% Proxy PairAcc，相对WavLM基线人类一致率提升6.78个百分点。摘要未报告消融细节、跨语言对扩展实验及推理开销，仅给出主指标对比。

## 🎯 结论与影响

最强结论是排序蒸馏加双语身份适配可显著提升跨语言音色保持评估与人类判断的一致性。该工作为S2ST评测提供了可复用的评估器与PairAcc指标，有望推动跨语言音色保持的标准化评测；工业上可用于S2ST系统上线前的自动音色保持质检。

## ⚠️ 局限与未解决问题

仅在中英EMIME一个语言对上验证，泛化性未知；Proxy PairAcc基线值未给出，提升幅度不完整；缺少两阶段各自贡献的消融与推理延迟报告；评估器本身依赖代理参考构造，存在偏差风险。

## 🔗 开源资源

- **代码**：<https://github.com/QwenAudio/FunResearch/tree/main/S2ST-VoiceEval>

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-10/">← 返回 2026-12-10 速递</a></div>
