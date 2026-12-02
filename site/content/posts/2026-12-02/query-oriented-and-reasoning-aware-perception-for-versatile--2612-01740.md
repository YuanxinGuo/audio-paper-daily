---
title: "Query-Oriented and Reasoning-Aware Perception for Versatile Speech Understanding"
date: 2026-12-02T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音理解"]
summary: "提出QRPO强化学习算法训练Perceiver按查询生成推理感知描述，配合任意LLM Reasoner构成PERE框架，在多个语音理解基准上取得显著提升。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">7.8</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音理解</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音理解</span> <span class="tag-pill tag-pill-soft">#强化学习</span> <span class="tag-pill tag-pill-soft">#多模态大模型</span> <span class="tag-pill tag-pill-soft">#语音描述生成</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.01740</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-01</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.01740" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.01740" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出QRPO强化学习算法训练Perceiver按查询生成推理感知描述，配合任意LLM Reasoner构成PERE框架，在多个语音理解基准上取得显著提升。
</div>

## 👥 作者与机构

**Weidong Chen** ¹ · Yayue Deng · Rongjie Huang · Jiankun Zhao · Yuanyuan Wang · Helen M. Meng · Xixin Wu

**机构**：香港中文大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做语音大模型、语音-语言联合推理的研究者阅读。建议通读，重点看§3的QRPO奖励设计与§4的开放式评测设置；先看表2与开放式结果表，再回看Perceiver描述生成的具体实现细节。

## 🌍 研究背景

现有语音理解系统要么采用隐式语音感知（端到端语音LLM），要么采用与查询无关的语音感知（先转写/描述再推理），二者都未建模感知与推理之间的相互依赖关系。前者难以解释且对复杂查询泛化差，后者生成的描述与下游问题不匹配，导致Reasoner缺乏关键信息。本文要解决的核心问题是：如何让感知模块根据查询动态决定'该感知什么'，并生成最有利于下游推理的描述。

## 💡 核心创新

1. QRPO强化学习算法，用答案正确性作奖励优化Perceiver描述
2. 查询导向的感知：Perceiver先判断查询需要哪些语音信息
3. 推理感知描述生成，替代传统ASR转写作为中间表示
4. Perceiver-Reasoner解耦框架，Reasoner可换任意现成LLM

## 🏗️ 模型架构

输入为原始语音与用户查询文本。Perceiver（语音理解模型）先根据查询定位需感知的语音片段与属性，生成一段推理感知的自然语言描述；该描述与查询一起送入Reasoner（任意off-the-shelf LLM，如Qwen/GPT系列）完成下游推理并输出答案。训练分两阶段：先用监督数据微调Perceiver生成描述，再用QRPO强化学习，以最终答案正确性为奖励信号回传优化Perceiver的描述策略。摘要未给出参数量。

## 📚 数据集

- MMAU（评估，语音理解基准）
- MMSU（评估，语音理解基准）
- MMAR（评估，语音理解基准）
- AIR-Bench（评估，音频/语音理解基准）

## 📊 实验结果

摘要仅说明在MMAU、MMSU、MMAR、AIR-Bench四个基准上取得显著提升，并在仅提供语音与查询、无候选答案的开放式设置下达到state-of-the-art，但未给出具体指标数值，无法列表对比。

## 🎯 结论与影响

最强结论是：将感知模块用下游推理正确性作为奖励进行强化学习优化，可显著提升语音理解性能，且在更真实的开放式设置下取得SOTA。这为语音-语言联合建模提供了'感知服务于推理'的新范式，对工业界构建可插拔LLM的语音助手有参考价值。

## ⚠️ 局限与未解决问题

摘要未报告具体指标数值、消融实验与推理延迟；Perceiver描述生成与Reasoner之间的误差传播未分析；强化学习训练稳定性与奖励稀疏性问题未讨论；开放式设置下的对比基线未明确列出。

---

<div class="paper-footer"><span>评分：7.8</span><span>原始：7.8</span><a href="/audio-paper-daily/posts/2026-12-02/">← 返回 2026-12-02 速递</a></div>
