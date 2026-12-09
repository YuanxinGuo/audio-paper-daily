---
title: "Does Bias Jump at the Modality Boundary in LLM-based ASR?"
date: 2026-12-09T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音识别"]
summary: "系统探测LLM-based ASR中编码器-投影器-语言模型各层表征，发现说话人群体差异并未在模态边界处一致放大。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音识别</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#公平性分析</span> <span class="tag-pill tag-pill-soft">#LLM-based ASR</span> <span class="tag-pill tag-pill-soft">#表征探测</span> <span class="tag-pill tag-pill-soft">#可解释性</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.12426</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-08</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.12426" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.12426" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>系统探测LLM-based ASR中编码器-投影器-语言模型各层表征，发现说话人群体差异并未在模态边界处一致放大。
</div>

## 👥 作者与机构

**Bo Su** ¹ · Ziyao Chen · Ruiyang Xu · Shimeng Dai · Xinyu Qiu · Chuhong Xu · Zhe-chen Guo

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做ASR公平性、多模态表征分析的研究者阅读。值得通读，重点看§3的探测实验设计与§4的说话人级分析；若只关心结论，读摘要与讨论即可。可复现其探测流程用于自建模型审计。

## 🌍 研究背景

ASR在不同说话人群体上性能不均已被广泛记录，但多数工作停留在端到端WER对比。LLM-based ASR引入冻结语音编码器、可训练投影器与冻结语言模型的拼接结构，使“语音表征进入语言模型”这一模态边界成为新的分析对象。此前缺乏对投影器前后表征差异如何演化的受控研究，本文要回答群体差异是否在模态边界处跳变。

## 💡 核心创新

1. 逐层探测编码器→投影器→LLM的表征差异
2. 控制时间分辨率、探测容量与特征宽度
3. 以未训练投影器作参照基线
4. 按识别错误归一化差异指标
5. 说话人级分析拆解插入错误来源

## 🏗️ 模型架构

输入语音经冻结语音编码器得到帧级表征，再经可训练投影器映射到语言模型嵌入空间，送入冻结LLM解码。作者在编码器各层、投影器输出与LLM内部层分别接线性/轻量探测头，控制探测容量与特征宽度，并用最近词表token查找检验投影器输出是否接近可读文本；同时以随机初始化未训练投影器作为对照，隔离训练带来的影响。

## 📚 数据集

- LLM-based ASR评测集（评估，摘要未具名）

## 📊 实验结果

摘要未给出具体指标数值。作者报告识别性能沿编码器逐层提升，但群体差异经投影器后并无一致增大；投影器输出在最近token查找下不呈现可读文本；插入错误上的群体差异主要由个别说话人驱动，而非系统性群体效应。

## 🎯 结论与影响

最强结论是：群体差异并未在模态边界处一致跳变，将偏差归因于投影器缺乏证据。这提示后续公平性研究需采用匹配探测与说话人级分析，避免把个体效应误读为群体效应；对工业ASR审计流程也有方法学参考价值。

## ⚠️ 局限与未解决问题

摘要未给出具体数据集、指标数值与置信区间，探测结论的统计稳健性难以判断；仅分析单一编码器-投影器-LLM组合，未覆盖多模型与多语言；未报告推理开销与探测头超参敏感性。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-09/">← 返回 2026-12-09 速递</a></div>
