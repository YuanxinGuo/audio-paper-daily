---
title: "Where You Put It Matters: Characterizing Positional Sensitivity in Large Audio Language Models"
date: 2026-12-01T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频理解"]
summary: "系统量化大音频语言模型在多音频比较任务中的位置敏感性，发现5.8–13.8个百分点的显著位置效应。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音频理解</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#大音频语言模型</span> <span class="tag-pill tag-pill-soft">#位置偏差</span> <span class="tag-pill tag-pill-soft">#多音频推理</span> <span class="tag-pill tag-pill-soft">#评测基准</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2611.41267</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-11-30</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2611.41267" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2611.41267" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>系统量化大音频语言模型在多音频比较任务中的位置敏感性，发现5.8–13.8个百分点的显著位置效应。
</div>

## 👥 作者与机构

**Hui Wang** ¹ · Meng Gao · Yunfei Chu · Jin Xu · Yong Qin

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做大音频语言模型评测与基准构建的研究者阅读。值得通读，重点看实验设计（平衡排列）与位置效应随任务、目标、输入规模变化的分析章节，以及结论中对基准设计的建议。若只关心建模方法可略读。

## 🌍 研究背景

多音频推理要求大音频语言模型（LALM）对顺序呈现的录音进行比较，输入位置可能成为评测混淆因素。理想情况下模型判断应依赖声学内容而非录音出现的位置，但序列化必然改变位置与上下文。此前多音频基准通常只在单一输入排列下报告性能，未系统考察位置效应，本文要回答位置效应是否系统性存在、如何随任务与目标变化、以及随输入规模如何变化。

## 💡 核心创新

1. 用平衡排列固定比较问题与答案标识，隔离位置变量
2. 跨5个模型10个任务量化位置效应幅度
3. 分析位置效应随候选集规模（5→32）的变化
4. 指出聚合时位置效应可部分抵消的评测陷阱

## 🏗️ 模型架构

本文为分析型工作，不提出新网络。实验流程：构造多音频比较任务，将同一组录音以平衡排列（balanced permutations）序列化输入大音频语言模型，保持比较问题与正确选项标识不变；模型以音频编码器+语言主干的多模态架构处理序列化音频并输出选项判断；统计不同位置下的准确率差异，按任务、目标准则与候选集规模（5至32段录音）分层分析，覆盖五个模型与十个任务。

## 📚 数据集

- 十个多音频比较任务（评估，具体数据集名称摘要未给出）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| 准确率位置差距 | 十个多音频任务（5个模型） | 单一输入排列下的报告性能 | **位置效应达5.8–13.8个百分点** | 最大13.8 pp |

摘要报告五个模型十个任务上均存在显著位置效应，差距5.8–13.8个百分点；效应随任务与目标准则差异很大，聚合时可部分抵消。候选集从5增至32段录音时准确率一致下降，而相对位置效应的变化依模型与任务而异。摘要未给出逐任务数值与消融细节。

## 🎯 结论与影响

最强结论是多音频基准不能只依赖单一输入排列下的性能，位置敏感性会系统性扭曲评测。这提示后续多音频评测应引入排列平均或位置平衡协议，对工业界构建音频理解基准与模型选型有直接参考价值。

## ⚠️ 局限与未解决问题

摘要未说明具体数据集与模型名称，复现性受限；仅报告准确率差距，未分析位置效应的成因机制（如注意力衰减或序列长度偏差）；未给出推理成本或排列数量的敏感性分析。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-01/">← 返回 2026-12-01 速递</a></div>
