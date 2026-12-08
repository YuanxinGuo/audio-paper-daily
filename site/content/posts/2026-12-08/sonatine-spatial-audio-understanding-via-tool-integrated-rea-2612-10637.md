---
title: "SONATINE: Spatial Audio Understanding via Tool-Integrated Reasoning in Audio LLMs"
date: 2026-12-08T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#双耳音频"]
summary: "将空间测量外化为工具调用，Audio LLM 仅凭单声道与问题自适应选择时间窗，实现 FOA 空间音频理解。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero hero-focus">
<div class="hero-score">
<div class="score-num">8.2</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#双耳音频</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#空间音频理解</span> <span class="tag-pill tag-pill-soft">#音频大语言模型</span> <span class="tag-pill tag-pill-soft">#工具调用推理</span> <span class="tag-pill tag-pill-soft">#GRPO</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.10637</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-07</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.10637" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.10637" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>将空间测量外化为工具调用，Audio LLM 仅凭单声道与问题自适应选择时间窗，实现 FOA 空间音频理解。
</div>

## 👥 作者与机构

**Donghun Kang** ¹ · Che Hyun Lee · Sangkwon Park · Youngho Cho · Jiheum Yeom · Junho Kim · Heeseung Kim · Sungroh Yoon

**机构**：首尔大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做 Audio LLM、空间音频理解与 tool-use 推理的研究者阅读。值得通读，重点看 §3 的 tool-integrated reasoning 框架与时间窗选择机制、§4 的 SONATINE-15k 构建流程，以及 SO-Bench 上重叠场景的结果表与 GRPO 消融。

## 🌍 研究背景

现有通用 Audio LLM 多为单通道输入，无法利用通道间空间线索。已有空间音频理解工作把 FOA 多通道稠密特征直接喂入模型做 internalization，可能损害通用音频理解能力，且需大量空间 QA 数据。本文提出将空间测量外化：由信号处理估计器从 FOA 直接计算声源方向等量，再交给未改动的 Audio LLM，核心难点是估计器需在目标清晰、重叠有限的时间窗上运行。

## 💡 核心创新

1. 空间估计器作为工具，LLM 以时间窗为参数调用
2. 仅输入问题与单声道，自适应选择目标信息窗
3. 构建 SONATINE-15k 工具使用轨迹数据集
4. SFT 后接 GRPO 强化学习训练工具调用
5. 换工具实现即可从 FOA 迁移到六通道

## 🏗️ 模型架构

输入为单声道音频与文本问题，Audio LLM 主干（7B）不接收多通道稠密特征，而是输出工具调用，指定时间窗参数；外部信号处理估计器在 FOA 录音的该窗口上计算声源方向等空间量，结果以文本形式回填给 LLM，由其继续推理并给出答案。训练分两阶段：先在 SONATINE-15k（14,990 条工具使用轨迹）上做 SFT，再用 GRPO 优化窗口选择与工具使用策略。

## 📚 数据集

- SONATINE-15k（训练，14,990 条工具使用轨迹）
- SO-Bench（评估，空间音频理解基准）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| 空间 QA 准确率 | SO-Bench | internalized 空间基线（具体值摘要未给出） | **7B SONATINE 模型** | 超过所有评估的 internalized 基线，重叠加叠场景优势最大 |

摘要称 7B 模型在 SO-Bench 上超过所有评估的 internalized 空间基线，且使用的空间 QA 样本远少于对方，在声源严重重叠时优势最大。此外外化测量使闭源模型仅靠 prompting 即可获得空间理解能力，并有助于保留通用音频理解；更换工具实现即可零训练迁移到六通道格式。摘要未给出具体数值与消融细节。

## 🎯 结论与影响

最强结论是外化空间测量可在少得多的空间 QA 数据下超过 internalization 基线，且重叠加叠时更稳健。这为 Audio LLM 接入空间感知提供了模块化范式，工具可替换、可迁移通道格式。工业上意味着无需重训大模型即可为闭源或现有模型加装空间能力。

## ⚠️ 局限与未解决问题

摘要未报告推理延迟与工具调用开销，也未给出具体指标数值和完整消融；时间窗选择依赖估计器在窗口内的可靠性，强重叠或混响下可能失效；与 internalized 基线的对比范围与数据规模未说明，泛化性需更多验证。

---

<div class="paper-footer"><span>评分：8.2</span><span>原始：7.2</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-08/">← 返回 2026-12-08 速递</a></div>
