---
title: "Adapting Speech Foundation Models for Target-Speaker ASR via Prefix-Based Enrollment-Mixture Attention"
date: 2026-12-11T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#目标说话人提取"]
summary: "提出 FAME 框架，用前缀式注册-混合注意力（PEMA）将语音基础模型适配为目标说话人条件化表示，配合冻结 LLM 解码器完成 TS-ASR。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero hero-focus">
<div class="hero-score">
<div class="score-num">8.8</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#目标说话人提取</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#目标说话人提取</span> <span class="tag-pill tag-pill-soft">#语音识别</span> <span class="tag-pill tag-pill-soft">#语音基础模型</span> <span class="tag-pill tag-pill-soft">#前缀注意力</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.17066</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-10</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">🔥 强烈推荐通读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.17066" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.17066" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出 FAME 框架，用前缀式注册-混合注意力（PEMA）将语音基础模型适配为目标说话人条件化表示，配合冻结 LLM 解码器完成 TS-ASR。
</div>

## 👥 作者与机构

**Yushi Wang** ¹ · Xiaobin Rong · Zeyan Song · Jun Gao · Jing Lu

**机构**：南京大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做 TS-ASR、语音基础模型适配与说话人条件化的研究者阅读。建议通读：重点看 §3 中 PEMA 如何把注册帧前置并复用自注意力实现双向跨序列交互，以及 §4 四个骨干（HuBERT/WavLM/Whisper/AuT）的对比与 probing 实验。表 2 的六种测试条件与 SER 定义值得细看。

## 🌍 研究背景

TS-ASR 要求在混合语音中锁定指定说话人并转写其内容。此前主流做法是在 SFM 上外挂复杂条件模块（如 FiLM、交叉注意力适配器），或依赖说话人嵌入拼接，参数量与设计复杂度不断上升。但这些工作很少回答一个根本问题：什么样的预训练 SFM 本身更适合 TS-ASR？同时，冻结表征能否直接胜任目标说话人选择也缺乏系统验证。本文正是从这一角度切入，提出无需新增参数的适配框架并系统比较四类 SFM。

## 💡 核心创新

1. PEMA：将注册帧前置到混合帧，复用预训练自注意力做双向跨序列交互，零新增参数
2. 系统对比声学自监督（HuBERT/WavLM）与文本监督（Whisper/AuT）四类 SFM 的适配性
3. 发现 WavLM 在多种条件方法下稳定优于 Whisper 等骨干
4. 提出基于转写的说话人错误率 SER，补充 WER 评估目标说话人选择

## 🏗️ 模型架构

输入为注册语音帧与混合语音帧，二者拼接后前置注册帧形成统一序列，送入冻结或可适配的 SFM 主干（HuBERT / WavLM / Whisper / AuT 编码器）。核心 PEMA 模块不引入新参数，直接复用主干已有的自注意力层，使注册帧与混合帧之间形成双向跨序列交互，从而在混合表征中注入目标说话人线索。主干输出目标说话人条件化表征后，接入冻结的大语言模型解码器完成转写。整体为编码器适配 + 冻结 LLM 解码的两段式结构。

## 📚 数据集

- LibriMix（训练 / 评估，双说话人混合）
- LibriSpeechMix（评估）
- AMI-SDM（评估，真实会议）
- NOTSOFAR-1（评估，真实会议）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| WER | LibriMix / LibriSpeechMix | 其他对比系统（六种测试条件中非最优） | **4.64%** | 六种测试条件下均为最低 WER |
| SER | LibriMix / LibriSpeechMix | — | **0.45%** | 提出新指标，无直接基线数值 |

FAME-WavLM 在 LibriMix 与 LibriSpeechMix 上取得 4.64% 总体 WER 与 0.45% SER，六种测试条件下 WER 均为所评估系统中最低。跨骨干对比显示 WavLM 稳定优于 HuBERT、Whisper 与 AuT。Probing 与适配实验表明冻结表征效果明显较差，说明必须对预训练语音建模能力做任务适配。AMI-SDM 与 NOTSOFAR-1 上表现具备竞争力，但摘要未给出具体数值与推理开销。

## 🎯 结论与影响

最强结论是：TS-ASR 的适配关键在于复用预训练自注意力的跨序列交互能力，而非堆叠新条件模块，且 WavLM 类声学自监督骨干比 Whisper 更适合该任务。这为 SFM 选型与零参数适配提供了可复用的分析范式，对工业界在会议转写中落地目标说话人 ASR 有直接参考价值。

## ⚠️ 局限与未解决问题

摘要未报告参数量、推理延迟与显存开销；SER 为新指标，缺乏与其他说话人选择度量（如 tcpWER、SA-WER）的对比；真实会议数据集仅称有竞争力而未给数值；四骨干对比主要在 LibriMix 类仿真数据上完成，真实场景泛化证据偏少。

---

<div class="paper-footer"><span>评分：8.8</span><span>原始：7.8</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-11/">← 返回 2026-12-11 速递</a></div>
