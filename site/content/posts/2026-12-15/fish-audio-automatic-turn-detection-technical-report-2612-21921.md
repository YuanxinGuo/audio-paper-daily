---
title: "Fish Audio Automatic Turn Detection Technical Report"
date: 2026-12-15T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音对话轮次检测"]
summary: "提出开源多语言流式轮次检测器ATD，用因果音频编码器加4B混合语言模型，在320ms块上预测轮次token。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音对话轮次检测</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音对话</span> <span class="tag-pill tag-pill-soft">#流式推理</span> <span class="tag-pill tag-pill-soft">#语音语言模型</span> <span class="tag-pill tag-pill-soft">#语音事件检测</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.21921</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-14</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner"><div class="oc-headline"><span class="oc-pulse"></span><span class="oc-title">本论文已开源</span><span class="oc-hint">点击下方卡片直达对应资源</span></div><div class="oc-grid"><a class="oc-chip oc-chip-hf" href="https://huggingface.co/fishaudio/realtime1-mini-atd" target="_blank" rel="noopener"><span class="oc-icon">🤗</span><span class="oc-text"><span class="oc-label">HuggingFace</span><span class="oc-sub">🤗 fishaudio/realtime1-mini-atd</span></span></a><a class="oc-chip oc-chip-proj" href="https://fish.ai" target="_blank" rel="noopener"><span class="oc-icon">🌐</span><span class="oc-text"><span class="oc-label">项目主页</span><span class="oc-sub">fish.ai</span></span></a></div></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.21921" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.21921" target="_blank" rel="noopener">📑 PDF</a><a class="rsrc rsrc-hf" href="https://huggingface.co/fishaudio/realtime1-mini-atd" target="_blank" rel="noopener">🤗 HuggingFace</a><a class="rsrc rsrc-proj" href="https://fish.ai" target="_blank" rel="noopener">🌐 项目主页</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出开源多语言流式轮次检测器ATD，用因果音频编码器加4B混合语言模型，在320ms块上预测轮次token。
</div>

## 👥 作者与机构

**Yifan Cheng** ¹ · Shijia Liao · Jiahua Liu · Qingzheng Wang · Chang Zeng · Haoyang Zhang · Xiangyu Zhang · Xin Chen · … 等 7 人

**机构**：Fish Audio

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做语音Agent、全双工对话与流式语音理解的研究者。值得通读，重点看§3的因果音频编码器与4B混合LM骨干设计、320ms分块与assistant-state token的输入构造，以及服务延迟与并发实验部分；可先看模型架构图与延迟表，再回看训练数据构造。

## 🌍 研究背景

语音Agent需要判断用户何时说完、何时应等待，以及助手播放时哪些是附和声、哪些是真正打断。此前方案多依赖VAD静音阈值或基于文本的轮次分类器，前者无法利用语义与韵律，后者需等ASR输出、延迟高且丢失声学线索；同时第三方人声与背景声易被误判为打断。本文要解决的是在流式条件下、多语言场景中，结合语义、韵律与对话上下文做可撤销的轮次预测。

## 💡 核心创新

1. 因果音频编码器与4B混合语言模型骨干联合建模语义与韵律
2. 320ms分块流式输入，单次前向逐块预测turn token
3. 引入二元assistant-state token区分附和声与真实打断
4. 支持语义完整后触发可撤销的推测式回复草稿
5. 开源权重并提供多会话服务引擎延迟数据

## 🏗️ 模型架构

输入为用户流式音频，按320ms分块送入因果音频编码器提取声学表示，同时拼接一个二元assistant-state token指示助手是否正在播放；声学表示与文本/状态token一同进入4B参数混合语言模型骨干，在单次前向中对每个音频块输出一个turn token，用于判断是否应开始回复、继续等待或让出话轮。整体为端到端流式结构，无需等待完整ASR文本，可在语义完整处触发可撤销的推测式回复草稿。

## 📚 数据集

- 内部多语言多会话对话数据（训练/评估，规模未披露）
- 内部多会话服务引擎压测（评估延迟与并发）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| 单会话每块中位延迟 | 内部多会话服务引擎（NVIDIA H200） | 未给出基线 | **7.5 ms** | — |
| 640并发实时会话P99延迟 | 内部多会话服务引擎（NVIDIA H200） | 未给出基线 | **53.3 ms** | — |

摘要仅报告了服务侧效率指标：单会话每块中位延迟7.5 ms，640并发实时会话下P99为53.3 ms，均在单张H200上测得。未给出轮次检测准确率、误打断率、附和声识别等任务级指标，也未与VAD阈值或文本轮次分类器等基线对比，因此无法评估检测质量本身。

## 🎯 结论与影响

最强结论是ATD能在320ms流式分块下以单次前向完成轮次预测，并在640并发会话下维持53.3 ms的P99延迟，具备工程可用性。其assistant-state token与可撤销推测回复的设计对全双工语音Agent的打断处理有参考价值；开源权重降低了工业落地门槛，但缺少任务级评测使其影响受限。

## ⚠️ 局限与未解决问题

摘要未报告任何轮次检测准确率、误打断率或附和声分类指标，也无与VAD/文本分类基线的对比；训练数据为内部数据且规模未披露，多语言覆盖与泛化性无法验证；4B骨干的显存与部署成本较高；延迟数据依赖自研服务引擎，可复现性存疑。

## 🔗 开源资源

- **HuggingFace**：<https://huggingface.co/fishaudio/realtime1-mini-atd>
- **项目主页**：<https://fish.ai>

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-15/">← 返回 2026-12-15 速递</a></div>
