---
title: "FD-ToolBench: Benchmarking Full-Duplex Voice Agents Across Live Tool Calling and Asynchronous Result Delivery"
date: 2027-01-01T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音对话系统"]
summary: "提出FD-ToolBench，含1420个实时对话场景，联合评测全双工语音智能体的工具调用正确性与交互时序。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音对话系统</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#全双工语音交互</span> <span class="tag-pill tag-pill-soft">#工具调用</span> <span class="tag-pill tag-pill-soft">#基准评测</span> <span class="tag-pill tag-pill-soft">#语音智能体</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.50110</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-31</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner"><div class="oc-headline"><span class="oc-pulse"></span><span class="oc-title">本论文已开源</span><span class="oc-hint">点击下方卡片直达对应资源</span></div><div class="oc-grid"><a class="oc-chip oc-chip-code" href="https://github.com/RoyZYWei/FD-ToolBench" target="_blank" rel="noopener"><span class="oc-icon">💻</span><span class="oc-text"><span class="oc-label">代码仓库</span><span class="oc-sub">RoyZYWei/FD-ToolBench</span></span></a></div></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.50110" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.50110" target="_blank" rel="noopener">📑 PDF</a><a class="rsrc rsrc-code" href="https://github.com/RoyZYWei/FD-ToolBench" target="_blank" rel="noopener">💻 代码</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出FD-ToolBench，含1420个实时对话场景，联合评测全双工语音智能体的工具调用正确性与交互时序。
</div>

## 👥 作者与机构

**Yewei Zhou** ¹ · Xinru Wang · Yihua Teng · Xudong Xie · Linpeng Chen · Hao Chen · Shaojun Zhang · Guoliang Fan · … 等 3 人

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做语音智能体、全双工对话系统与工具调用评测的研究者阅读。建议通读，重点看场景构建与七类决策定义、时序评测指标设计，以及十一款商业/开源智能体的失败模式分析表；可据此复现评测流程并定位自身系统的时序短板。

## 🌍 研究背景

全双工语音智能体已能在持续对话中调用外部工具，但现有基准多只评测单一环节：或测工具调用正确性，或测打断/轮次切换等交互能力，缺少对“实时发起调用—异步结果返回—结果播报”全生命周期的联合评测。这导致系统在任务正确性与交互时序上的真实短板被掩盖，也难以比较不同架构智能体的失败模式。本文要解决的是构建统一基准，同时度量各阶段的任务正确性与交互时序。

## 💡 核心创新

1. 构建1420个实时对话场景的统一全双工工具调用基准
2. 覆盖工具调用与异步结果交付全生命周期的七类核心决策
3. 联合评测任务正确性与交互时序的评估框架
4. 对11个商业与开源智能体做跨架构失败模式分析

## 🏗️ 模型架构

本文为基准与评测框架而非单一模型。输入为实时对话场景脚本，包含用户语音流、工具调用触发点与异步结果返回时刻；评测框架在对话进行中按七个决策点（是否调用、调用时机、参数、结果等待、播报时机等）记录智能体行为，并分别计算任务正确性与交互时序指标，最终按阶段与架构汇总失败模式。摘要未给出模型参数量。

## 📚 数据集

- FD-ToolBench（自建基准，1420个实时对话场景，用于评测）

## 📊 实验结果

摘要未给出具体数值指标，仅报告对11个商业与开源智能体的评测结论：工具调用阶段与异步结果交付阶段之间存在明显能力差距，且不同智能体架构呈现不同的失败模式。具体分数、指标定义与消融需查阅论文正文与开源评测代码。

## 🎯 结论与影响

最强结论是：全双工语音智能体在工具调用与异步结果交付两阶段存在系统性能力落差，仅评测单环节会高估系统能力。该基准为后续全双工智能体研究提供了统一评测口径，也提示工业落地需重点打磨结果返回与播报的时序控制。

## ⚠️ 局限与未解决问题

基准场景为人工构建，真实分布覆盖与标注一致性未在摘要中说明；未报告评测的推理延迟与成本开销；对商业智能体只能黑盒评测，难以定位内部原因；七类决策的时序指标权重与敏感性分析缺失。

## 🔗 开源资源

- **代码**：<https://github.com/RoyZYWei/FD-ToolBench>

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2027-01-01/">← 返回 2027-01-01 速递</a></div>
