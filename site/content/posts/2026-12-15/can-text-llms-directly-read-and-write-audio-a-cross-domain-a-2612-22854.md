---
title: "Can Text-LLMs Directly Read and Write Audio? A Cross-Domain Auditory Check-up for Frontier Models"
date: 2026-12-15T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频理解与生成评测"]
summary: "提出 AudioGram 基准，用纯文本接口让 LLM 读谱图并写程序合成声音，评测 23 个前沿模型。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音频理解与生成评测</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#音频理解</span> <span class="tag-pill tag-pill-soft">#音频生成</span> <span class="tag-pill tag-pill-soft">#多模态LLM</span> <span class="tag-pill tag-pill-soft">#基准评测</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.22854</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-14</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.22854" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.22854" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出 AudioGram 基准，用纯文本接口让 LLM 读谱图并写程序合成声音，评测 23 个前沿模型。
</div>

## 👥 作者与机构

**Changhao Pan** ¹ · Xueyi Pu · Yifu Chen · Ruiqi Li · Yu Zhang · Tianxiang Li · Chun Wang · Shengpeng Ji · … 等 3 人

**机构**：浙江大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做多模态 LLM 音频能力评测与音频生成的研究者。建议通读，重点看 §3 的 12 任务设计与 §4 的读写不对称分析，以及谱图分辨率与原生音频的对比实验；可复现其评测流程用于自家模型体检。

## 🌍 研究背景

前沿 LLM 已具备丰富声学知识，但能否真正“读”和“写”声音仍不清楚。现有音频评测多依赖专用音频模型或端到端多模态接口，难以区分模型自身的声学建模能力与外部编码器的贡献；同时理解与生成能力常被分开评估，缺乏统一、可比的跨域诊断。本文提出 AudioGram，用纯文本接口（读谱图、写可执行合成程序）在语音、通用音频、音乐三域上系统检验 LLM 的听觉读写能力。

## 💡 核心创新

1. AudioGram 基准：618 例、12 任务、三域统一文本接口
2. 读谱图 + 写可执行合成程序的双向读写评测范式
3. 专家音频评估器与 rubric 判分分离感知质量与指令遵循
4. 揭示读写不对称、谱图分辨率与原生音频的权衡

## 🏗️ 模型架构

评测框架而非单一网络：输入为文本化谱图（数值谱图或高分辨率谱图图像）或原生音频，经统一 text-only 接口送入 LLM；理解任务输出标注，生成任务输出可执行合成程序，由专用渲染器合成音频。评估端用人工校验标注评理解，用专家音频评估器加 rubric 判分分别衡量感知质量与指令遵循。摘要未给出参数量。

## 📚 数据集

- AudioGram（618 例、12 任务，覆盖语音/通用音频/音乐，评测）

## 📊 实验结果

摘要未给出具体数值指标，仅报告定性结论：23 个前沿 LLM 中 GPT~6.3 Astra 在生成与理解上均领先；多数模型语音合成优于语音转写，音乐域趋势相反；专用渲染器提升声学质量但可能损害内容保真；高分辨率谱图图像反而不如数值谱图；原生音频改善语音感知但削弱细粒度声学敏感性。

## 🎯 结论与影响

最强结论是 LLM 具备可观的声学建模能力，但语义内容恢复仍是短板，且读写能力存在域相关不对称。该基准为多模态 LLM 听觉智能提供了统一诊断工具，提示后续研究需兼顾感知质量与内容保真；对工业落地而言，纯文本接口的音频读写尚不足以替代专用音频模型。

## ⚠️ 局限与未解决问题

基准规模仅 618 例，任务覆盖与统计功效有限；依赖 rubric 判分与专家评估器，主观性与评估器偏差未充分量化；未报告推理延迟与成本；模型对比仅限前沿闭源 LLM，缺少与专用音频模型的系统对照。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-15/">← 返回 2026-12-15 速递</a></div>
