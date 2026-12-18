---
title: "DECIDE Benchmark: Decision Evaluation in Calls"
date: 2026-12-18T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频理解"]
summary: "提出 DECIDE 基准，用 570 段真实 AI-人类通话录音构建 4867 道音频决策题，评测音频决策模型。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">5.8</div>
<div class="score-stars">★★★☆☆</div>
<div class="score-tier">中等</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音频理解</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音理解</span> <span class="tag-pill tag-pill-soft">#基准评测</span> <span class="tag-pill tag-pill-soft">#大语言模型</span> <span class="tag-pill tag-pill-soft">#语音属性</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.28106</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-17</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.28106" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.28106" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出 DECIDE 基准，用 570 段真实 AI-人类通话录音构建 4867 道音频决策题，评测音频决策模型。
</div>

## 👥 作者与机构

**Harsh Pare** ¹ · Naman Jain · Jayakrishna Sahit Patnala · Sachin Kumar Singh · Siddharth Batra

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做语音 AI 系统、音频 LLM 评测与工业通话场景的研究者。值得通读，重点看任务分类体系与数据构建流程（§3 与数据统计表），以及音频决策模型与级联 ASR 基线的对比实验；可据此判断是否将 DECIDE 纳入自家评测。

## 🌍 研究背景

语音 AI 通话系统正从脚本化 IVR 转向类人对话，广泛用于银行、金融与医疗客服。主流系统采用 ASR 转写 + 文本决策的级联架构，丢弃了韵律等声学线索；而 LALM 虽可直接处理音频，但成本与延迟过高。本文要回答：能否用更轻量的音频决策模型直接利用声学信号完成业务意图、路由、工具选择等接地任务，并为此提供可复现的评测基准。

## 💡 核心创新

1. 基于 570 段真实 AI-人类通话录音构建 4867 道决策题
2. 覆盖业务意图、意图路由、工具选择、轮次转换、声音属性五类任务
3. clip 时长 3~25 秒，贴近真实通话片段长度分布
4. 面向音频决策模型与级联 ASR 架构的对比评测设定

## 🏗️ 模型架构

摘要未给出具体模型架构。基准以真实 AI-人类通话录音为源，切分为 3~25 秒的音频片段，并围绕片段标注 4867 道问题，任务涵盖 business intent、intent routing、tool selection、turn-taking 与 voice properties。评测对象为直接消费音频信号的音频决策模型，与 ASR 转写后文本决策的级联架构形成对照；摘要未披露输入特征、主干网络或参数量。

## 📚 数据集

- DECIDE（570 段生产环境 AI-人类通话录音，4867 道问题，用于评测）

## 📊 实验结果

摘要未给出任何具体指标数值或基线对比结果，仅说明基准由 570 段生产通话录音生成 4867 道问题，覆盖五类任务，clip 时长 3~25 秒。因此无法从摘要判断音频决策模型相对级联 ASR 架构的实际增益，需查阅正文实验表。

## 🎯 结论与影响

本文最强结论是提供了一个基于真实生产通话录音、覆盖多类接地决策任务的音频决策评测基准。若该基准被社区采纳，可推动语音 AI 从纯文本决策转向直接利用声学线索的轻量模型，对客服、金融等低延迟工业场景有直接参考价值。

## ⚠️ 局限与未解决问题

摘要未说明数据来源领域分布、标注一致性（是否多人标注、IAA 数值）与任务难度分层；未给出任何基线数值，难以判断基准区分度；真实通话录音涉及隐私与合规，数据是否公开、可复现性存疑；也未讨论音频决策模型与 LALM 的成本/延迟量化对比。

---

<div class="paper-footer"><span>评分：5.8</span><span>原始：5.8</span><a href="/audio-paper-daily/posts/2026-12-18/">← 返回 2026-12-18 速递</a></div>
