---
title: "How Synthetic Sounds Steer Chain-of-Thought in Large Audio-Language Models"
date: 2026-12-17T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频理解"]
summary: "合成非语音音频可诱导大音频语言模型生成思维链并提升准确率，机制与文本CoT指令共享隐状态方向。"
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
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#大音频语言模型</span> <span class="tag-pill tag-pill-soft">#思维链</span> <span class="tag-pill tag-pill-soft">#可解释性</span> <span class="tag-pill tag-pill-soft">#合成音频</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.25904</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-16</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.25904" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.25904" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>合成非语音音频可诱导大音频语言模型生成思维链并提升准确率，机制与文本CoT指令共享隐状态方向。
</div>

## 👥 作者与机构

**Xiutian Zhao** ¹ · Fengtong Du · Ismail Rasim Ulgen · Aurosweta Mahapatra · Philipp Koehn · Berrak Sisman

**机构**：约翰霍普金斯大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合研究大音频语言模型可解释性与提示工程的读者。建议通读，重点看隐状态方向分析与进化策略搜索部分，以及10个模型上的对比表；可复现其无梯度搜索流程用于自身模型的CoT触发实验。

## 🌍 研究背景

大音频语言模型（LALM）通常把无关音频视为干扰，认为它会降低文本推理性能。现有工作多关注语音/音频理解任务本身，对非语音音频如何影响模型内部推理过程缺乏机制性分析。本文要回答：非语音合成音频能否主动引导CoT生成，其作用是否通过可解释的隐状态方向实现，以及能否用无梯度方法稳定搜索出有效音频。

## 💡 核心创新

1. 发现1秒合成非语音音频可诱导或抑制LALM的CoT生成
2. 定位到首个响应token与晚期隐状态方向的关键作用
3. 证明有效音频与文本CoT指令共享跨模态隐状态方向
4. 提出基于该方向的梯度无关进化策略搜索有效音频

## 🏗️ 模型架构

输入为文本提示加前置1秒音频（静音或合成音），送入10个开源LALM（含音频编码器与语言模型主干）。分析流程：记录首个响应token概率与各层隐状态，提取文本CoT指令诱导的晚期层方向向量，计算音频对该方向的投影；干预实验沿该方向加减以复现或消除效应；搜索阶段用进化策略仅以该方向投影的前向得分作为适应度，迭代生成合成音频。

## 📚 数据集

- 10个开源LALM的推理评测集（评估，摘要未列具体名称）

## 📊 实验结果

摘要未给出具体数值指标。定性结果显示：前置1秒静音常抑制CoT，而选定的1秒合成音在多数设置下无需文本推理指令即可恢复或增强CoT并常提升准确率；隐状态干预可复现或消除大部分效应；进化策略在所有可搜索设置中均稳定找到诱导CoT的音频。

## 🎯 结论与影响

最强结论是无关非语音音频并非单纯干扰，而是可双向调控LALM显式推理的可解释通道。这为LALM提示工程与安全对齐提供了新视角，也提示工业部署中需警惕音频输入对推理行为的隐性操控。

## ⚠️ 局限与未解决问题

摘要未报告具体准确率提升幅度、模型规模与推理开销；合成音频搜索的计算成本与跨模型泛化性未说明；仅分析首个token与晚期层方向，是否覆盖多步推理链存疑；缺乏与文本CoT提示的定量对比。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-17/">← 返回 2026-12-17 速递</a></div>
