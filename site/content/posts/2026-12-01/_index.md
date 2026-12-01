---
title: "语音/音频论文速递 2026-12-01"
date: 2026-12-01T09:00:00+08:00
draft: false
categories: ["每日速递"]
tags: []
summary: "今日 7 篇 · 重点领域 2 篇 · 最高分 8.8（#双耳音频）"
ShowToc: false
---

<div class="daily-stats">
<div class="stat-card"><div class="stat-num">7</div><div class="stat-label">分析论文</div></div>
<div class="stat-card stat-focus"><div class="stat-num">2</div><div class="stat-label">重点领域</div></div>
<div class="stat-card stat-top"><div class="stat-num">8.8</div><div class="stat-label">最高分</div></div>
</div>

## ⚡ 今日方向分布

| 方向 | 数量 | 分布 |
| --- | --- | --- |
| #语音识别 | 2篇 | `██████████` |
| #双耳音频 | 1篇 | `█████` |
| #语音增强 | 1篇 | `█████` |
| #主动噪声控制 | 1篇 | `█████` |
| #音频理解 | 1篇 | `█████` |
| #音频理解评测 | 1篇 | `█████` |

## 🎯 本站重点领域

> 语音增强 · 目标说话人提取 · 语音分离 · 双耳音频 · 乐器分离

### #语音增强

<div class="paper-card paper-card-focus">
<div class="card-rank">⭐</div>
<div class="card-body">
<a class="card-title" href="miles-per-gallon-efficiency-metrics-preliminary-benchmarking-2611-40966/">Miles Per Gallon: Efficiency Metrics & Preliminary Benchmarking Results for Very Efficient Low Latency Speech Enhancement</a>
<div class="card-meta">
<span class="card-score">7.8</span>
<span class="tag-pill">#语音增强</span>
</div>
<div class="card-tldr">提出以参数量和延迟为分母的语音增强效率比值指标，并据此设计轻量低延迟模型 VELLSE，在 VoiceBank-DEMAND 上取得轻/重量级 SOTA。</div>
</div></div>

### #目标说话人提取

<p class="empty-hint">今日无新论文命中，推荐回顾该方向的经典工作：</p>
<div class="paper-card paper-card-classic">
<div class="card-rank">📚</div>
<div class="card-body">
<a class="card-title" href="https://arxiv.org/abs/1810.04826" target="_blank" rel="noopener">VoiceFilter: Targeted Voice Separation by Speaker-Conditioned Spectrogram Masking</a> <span class="classic-badge">经典</span>
<div class="card-meta">
<span class="card-venue">Interspeech 2019</span>
<span class="tag-pill tag-pill-soft">#目标说话人提取</span>
</div>
<div class="card-tldr">基于 d-vector 条件化的时频域目标说话人提取代表作，TSE 领域绕不开的基线。</div>
<div class="card-authors">Quan Wang, Hannah Muckenhirn, Kevin Wilson, et al.</div>
</div></div>
<div class="paper-card paper-card-classic">
<div class="card-rank">📚</div>
<div class="card-body">
<a class="card-title" href="https://arxiv.org/abs/2005.04686" target="_blank" rel="noopener">SpEx+: A Complete Time Domain Speaker Extraction Network</a> <span class="classic-badge">经典</span>
<div class="card-meta">
<span class="card-venue">Interspeech 2020</span>
<span class="tag-pill tag-pill-soft">#目标说话人提取</span>
</div>
<div class="card-tldr">时域 TSE 系列里程碑，多尺度编码器 + 共享说话人编码器，长期占据 SOTA。</div>
<div class="card-authors">Meng Ge, Chenglin Xu, Longbiao Wang, Eng Siong Chng, Jianwu Dang, Haizhou Li</div>
</div></div>

### #语音分离

<p class="empty-hint">今日无新论文命中，推荐回顾该方向的经典工作：</p>
<div class="paper-card paper-card-classic">
<div class="card-rank">📚</div>
<div class="card-body">
<a class="card-title" href="https://arxiv.org/abs/1508.04306" target="_blank" rel="noopener">Deep Clustering: Discriminative Embeddings for Segmentation and Separation</a> <span class="classic-badge">经典</span>
<div class="card-meta">
<span class="card-venue">ICASSP 2016</span>
<span class="tag-pill tag-pill-soft">#语音分离</span>
</div>
<div class="card-tldr">用嵌入聚类绕开 permutation 问题的开山之作，SS 领域必读。</div>
<div class="card-authors">John R. Hershey, Zhuo Chen, Jonathan Le Roux, Shinji Watanabe</div>
</div></div>
<div class="paper-card paper-card-classic">
<div class="card-rank">📚</div>
<div class="card-body">
<a class="card-title" href="https://arxiv.org/abs/1607.00325" target="_blank" rel="noopener">Permutation Invariant Training of Deep Models for Speaker-Independent Multi-talker Speech Separation</a> <span class="classic-badge">经典</span>
<div class="card-meta">
<span class="card-venue">ICASSP 2017</span>
<span class="tag-pill tag-pill-soft">#语音分离</span>
</div>
<div class="card-tldr">PIT 提出，至今仍是大多数分离/TSE 工作的训练目标。</div>
<div class="card-authors">Dong Yu, Morten Kolbæk, Zheng-Hua Tan, Jesper Jensen</div>
</div></div>

### #双耳音频

<div class="paper-card paper-card-focus">
<div class="card-rank">⭐</div>
<div class="card-body">
<a class="card-title" href="v2sa-bench-a-source-aware-benchmark-for-video-to-spatial-aud-2611-40630/">V2SA-Bench: A Source-Aware Benchmark for Video-to-Spatial Audio Generation</a>
<div class="card-meta">
<span class="card-score">8.8</span>
<span class="tag-pill">#双耳音频</span>
</div>
<div class="card-tldr">提出源感知的视频到空间音频基准 V2SA-Bench，含1274段人工标注视频与12个无参考指标，评测13个基线。</div>
</div></div>

### #乐器分离

<p class="empty-hint">今日无新论文命中，推荐回顾该方向的经典工作：</p>
<div class="paper-card paper-card-classic">
<div class="card-rank">📚</div>
<div class="card-body">
<a class="card-title" href="https://archives.ismir.net/ismir2017/paper/000171.pdf" target="_blank" rel="noopener">Singing Voice Separation with Deep U-Net Convolutional Networks</a> <span class="classic-badge">经典</span>
<div class="card-meta">
<span class="card-venue">ISMIR 2017</span>
<span class="tag-pill tag-pill-soft">#乐器分离</span>
</div>
<div class="card-tldr">Spotify 的 U-Net 人声分离，奠定频域 MSS 主流框架。</div>
<div class="card-authors">Andreas Jansson, Eric Humphrey, Nicola Montecchio, et al.</div>
</div></div>
<div class="paper-card paper-card-classic">
<div class="card-rank">📚</div>
<div class="card-body">
<a class="card-title" href="https://arxiv.org/abs/1906.04032" target="_blank" rel="noopener">Open-Unmix - A Reference Implementation for Music Source Separation</a> <span class="classic-badge">经典</span>
<div class="card-meta">
<span class="card-venue">JOSS 2019</span>
<span class="tag-pill tag-pill-soft">#乐器分离</span>
</div>
<div class="card-tldr">MUSDB18 上最常被引的开源基线，BLSTM 频域分离的「教科书」实现。</div>
<div class="card-authors">Fabian-Robert Stöter, Stefan Uhlich, Antoine Liutkus, Yuki Mitsufuji</div>
</div></div>

## 📊 完整排行榜

| 排名 | 论文 | 评分 | 主任务 |
| --- | --- | --- | --- |
| 🥇 | [V2SA-Bench: A Source-Aware Benchmark for Video-to-Spatial Au…](v2sa-bench-a-source-aware-benchmark-for-video-to-spatial-aud-2611-40630/) 🎯 | **8.8** | #双耳音频 |
| 🥈 | [Miles Per Gallon: Efficiency Metrics & Preliminary Benchmark…](miles-per-gallon-efficiency-metrics-preliminary-benchmarking-2611-40966/) 🎯 | **7.8** | #语音增强 |
| 🥉 | [VISAI OpenSpeech: An Encoder-Decoder ASR Model with Adjustab…](visai-openspeech-an-encoder-decoder-asr-model-with-adjustabl-2611-41102/) | **7.0** | #语音识别 |
| 4. | [Robust Nonlinear Functional Link Minimum Total Error Entropy…](robust-nonlinear-functional-link-minimum-total-error-entropy-2611-40658/) | **6.8** | #主动噪声控制 |
| 5. | [Where You Put It Matters: Characterizing Positional Sensitiv…](where-you-put-it-matters-characterizing-positional-sensitivi-2611-41267/) | **6.8** | #音频理解 |
| 6. | [When Does Fine-Tuning Hurt? Cross-Domain Generalization in L…](when-does-fine-tuning-hurt-cross-domain-generalization-in-lo-2611-41510/) | **6.8** | #语音识别 |
| 7. | [ProactiveAudioBench: Evaluating Condition-Driven Responses i…](proactiveaudiobench-evaluating-condition-driven-responses-in-2611-41621/) | **6.8** | #音频理解评测 |

## 📋 论文卡片速览

<div class="paper-card">
<div class="card-rank">🥇</div>
<div class="card-body">
<a class="card-title" href="v2sa-bench-a-source-aware-benchmark-for-video-to-spatial-aud-2611-40630/">V2SA-Bench: A Source-Aware Benchmark for Video-to-Spatial Audio Generation</a> <span class="focus-mark">🎯</span>
<div class="card-meta">
<span class="card-score">8.8</span>
<span class="tag-pill">#双耳音频</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">提出源感知的视频到空间音频基准 V2SA-Bench，含1274段人工标注视频与12个无参考指标，评测13个基线。</div>
<div class="card-action">
<a href="v2sa-bench-a-source-aware-benchmark-for-video-to-spatial-aud-2611-40630/">详情 →</a> · <a href="https://arxiv.org/abs/2611.40630" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥈</div>
<div class="card-body">
<a class="card-title" href="miles-per-gallon-efficiency-metrics-preliminary-benchmarking-2611-40966/">Miles Per Gallon: Efficiency Metrics & Preliminary Benchmarking Results for Very Efficient Low Latency Speech Enhancement</a> <span class="focus-mark">🎯</span>
<div class="card-meta">
<span class="card-score">7.8</span>
<span class="tag-pill">#语音增强</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">提出以参数量和延迟为分母的语音增强效率比值指标，并据此设计轻量低延迟模型 VELLSE，在 VoiceBank-DEMAND 上取得轻/重量级 SOTA。</div>
<div class="card-action">
<a href="miles-per-gallon-efficiency-metrics-preliminary-benchmarking-2611-40966/">详情 →</a> · <a href="https://arxiv.org/abs/2611.40966" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥉</div>
<div class="card-body">
<a class="card-title" href="visai-openspeech-an-encoder-decoder-asr-model-with-adjustabl-2611-41102/">VISAI OpenSpeech: An Encoder-Decoder ASR Model with Adjustable Inference Cost</a>
<div class="card-meta">
<span class="card-score">7.0</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">发布337M参数泰英中三语ASR模型，FastConformer编码器配CTC与注意力解码器，单权重支持三种解码模式并开源ONNX服务。</div>
<div class="card-action">
<a href="visai-openspeech-an-encoder-decoder-asr-model-with-adjustabl-2611-41102/">详情 →</a> · <a href="https://arxiv.org/abs/2611.41102" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">4.</div>
<div class="card-body">
<a class="card-title" href="robust-nonlinear-functional-link-minimum-total-error-entropy-2611-40658/">Robust Nonlinear Functional Link Minimum Total Error Entropy Adaptive Filtering Algorithm for Nonlinear Active Noise Control</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#主动噪声控制</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">提出最小总误差熵(MTEE)准则并构建FLANN非线性ANC算法，含量化版本QMTEE-FLANN，在EIV模型非高斯噪声下优于TLS与MEE类方法。</div>
<div class="card-action">
<a href="robust-nonlinear-functional-link-minimum-total-error-entropy-2611-40658/">详情 →</a> · <a href="https://arxiv.org/abs/2611.40658" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">5.</div>
<div class="card-body">
<a class="card-title" href="where-you-put-it-matters-characterizing-positional-sensitivi-2611-41267/">Where You Put It Matters: Characterizing Positional Sensitivity in Large Audio Language Models</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音频理解</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">系统量化大音频语言模型在多音频比较任务中的位置敏感性，发现5.8–13.8个百分点的显著位置效应。</div>
<div class="card-action">
<a href="where-you-put-it-matters-characterizing-positional-sensitivi-2611-41267/">详情 →</a> · <a href="https://arxiv.org/abs/2611.41267" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">6.</div>
<div class="card-body">
<a class="card-title" href="when-does-fine-tuning-hurt-cross-domain-generalization-in-lo-2611-41510/">When Does Fine-Tuning Hurt? Cross-Domain Generalization in Low-Resource Cantonese ASR</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">系统研究粤语低资源微调中域内提升与对话域退化的权衡，发现强零样本模型微调反而损害跨域泛化。</div>
<div class="card-action">
<a href="when-does-fine-tuning-hurt-cross-domain-generalization-in-lo-2611-41510/">详情 →</a> · <a href="https://arxiv.org/abs/2611.41510" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">7.</div>
<div class="card-body">
<a class="card-title" href="proactiveaudiobench-evaluating-condition-driven-responses-in-2611-41621/">ProactiveAudioBench: Evaluating Condition-Driven Responses in Audio Streams</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音频理解评测</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">提出 ProactiveAudioBench，含 4 类任务 22 子任务共 1999 条监听请求，评测音频模型在流式场景下按条件主动通知的能力。</div>
<div class="card-action">
<a href="proactiveaudiobench-evaluating-condition-driven-responses-in-2611-41621/">详情 →</a> · <a href="https://arxiv.org/abs/2611.41621" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
