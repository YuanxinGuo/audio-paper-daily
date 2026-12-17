---
title: "AcousticCompass: Matched Representations Reveal Gain Direction in Audio Language Models"
date: 2026-12-17T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频理解"]
summary: "提出 AcousticCompass，用配对录音的差分或有序配对表征探测音频语言模型中的增益方向，探针准确率显著高于单状态探针。"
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
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#音频语言模型</span> <span class="tag-pill tag-pill-soft">#表征分析</span> <span class="tag-pill tag-pill-soft">#增益方向</span> <span class="tag-pill tag-pill-soft">#探针分析</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.26262</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-16</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.26262" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.26262" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出 AcousticCompass，用配对录音的差分或有序配对表征探测音频语言模型中的增益方向，探针准确率显著高于单状态探针。
</div>

## 👥 作者与机构

**Jiaming Li** ¹ · Zilu Zong · Xin Deng

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合研究音频语言模型内部表征与可解释性的读者。值得通读，重点看探针构造（独立状态差分与有序配对表征）及表 1 的准确率对比；若关注下游增益控制，需注意模型原生 A/B 响度判断仍接近随机。

## 🌍 研究背景

增益方向是相对于源录音定义的属性，但现有声学探针通常只使用单个隐藏状态，难以刻画“相对变化”。在音频语言模型中，这类单状态探针可能混淆绝对响度与增益方向，导致表征探测结果与模型实际行为脱节。本文要解决的是：如何用配对录音构造探针，可靠地读出模型隐藏状态中的增益方向信息，并检验这种信息是否转化为模型的原生判断能力。

## 💡 核心创新

1. 提出 AcousticCompass 配对探针框架
2. 独立状态差分与有序配对表征两种构造
3. 尺度校正的类内方差比评估表征稳定性
4. 揭示探针准确率与原生 A/B 判断的脱节

## 🏗️ 模型架构

输入为成对匹配录音（同一源的不同增益版本），分别送入两个冻结的音频语言模型提取隐藏状态。AcousticCompass 提供两条路径：一是对两个独立状态做差分，二是构造对顺序敏感的有序配对表征。随后训练线性探针预测增益方向，并用尺度校正的类内方差比衡量配对表征的类内一致性。摘要未给出具体网络结构与参数量。

## 📚 数据集

- 两个语音语料库（评估，摘要未具名）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| 探针准确率 | 两个语音语料库 | 单状态探针 53.36–64.05% | **配对探针 82.79–97.71%** | +18.7 至 +44.4 个百分点 |
| 尺度校正类内方差比 | 两个语音语料库 | 未报告 | **0.80–1.07%** | 未报告 |

摘要报告配对探针在两个冻结音频语言模型和两个语音语料库上达到 82.79–97.71% 准确率，显著高于单状态探针的 53.36–64.05%；有序配对表征的尺度校正类内方差比为 0.80–1.07%。但模型原生 A/B 响度判断仍接近随机，说明探针可读出的信息未转化为模型行为。摘要未给出消融与效率数据。

## 🎯 结论与影响

最强结论是：增益方向信息在音频语言模型隐藏状态中可被配对探针高准确率读出，但模型自身并不具备相应的 A/B 响度判断能力。这对音频语言模型表征可解释性研究有提示意义，也提醒工业落地时不能假设探针可读即模型可用。

## ⚠️ 局限与未解决问题

仅覆盖两个模型与两个语料库，未具名数据集削弱可复现性；缺少探针类型消融与推理开销报告；未解释探针高准确率与原生判断接近随机之间的机制差异；未与更多基线探针方法对比。

---

<div class="paper-footer"><span>评分：5.8</span><span>原始：5.8</span><a href="/audio-paper-daily/posts/2026-12-17/">← 返回 2026-12-17 速递</a></div>
