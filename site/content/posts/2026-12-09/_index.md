---
title: "语音/音频论文速递 2026-12-09"
date: 2026-12-09T09:00:00+08:00
draft: false
categories: ["每日速递"]
tags: []
summary: "今日 10 篇 · 重点领域 3 篇 · 最高分 8.8（#语音分离）"
ShowToc: false
---

<div class="daily-stats">
<div class="stat-card"><div class="stat-num">10</div><div class="stat-label">分析论文</div></div>
<div class="stat-card stat-focus"><div class="stat-num">3</div><div class="stat-label">重点领域</div></div>
<div class="stat-card stat-top"><div class="stat-num">8.8</div><div class="stat-label">最高分</div></div>
</div>

## ⚡ 今日方向分布

| 方向 | 数量 | 分布 |
| --- | --- | --- |
| #语音识别 | 4篇 | `██████████` |
| #音频生成 | 2篇 | `█████` |
| #语音分离 | 1篇 | `██` |
| #语音增强 | 1篇 | `██` |
| #双耳音频 | 1篇 | `██` |
| #语音对话系统 | 1篇 | `██` |

## 🎯 本站重点领域

> 语音增强 · 目标说话人提取 · 语音分离 · 双耳音频 · 乐器分离

### #语音增强

<div class="paper-card paper-card-focus">
<div class="card-rank">⭐</div>
<div class="card-body">
<a class="card-title" href="beyond-hard-transcripts-a-continuous-interface-to-pre-traine-2612-12745/">Beyond Hard Transcripts: A Continuous Interface to Pre-trained TTS for Dysarthric Speech Reconstruction</a>
<div class="card-meta">
<span class="card-score">8.8</span>
<span class="tag-pill">#语音增强</span>
</div>
<div class="card-tldr">用CTC对齐把构音障碍语音压成连续前缀，引导预训练TTS重建清晰语音，并用GRPO按ASR可懂度优化。</div>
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

<div class="paper-card paper-card-focus">
<div class="card-rank">⭐</div>
<div class="card-body">
<a class="card-title" href="conversation-fm-tuning-into-any-conversation-in-acoustic-spa-2612-12241/">Conversation FM: Tuning into Any Conversation in Acoustic Spaces</a>
<div class="card-meta">
<span class="card-score">8.8</span>
<span class="tag-pill">#语音分离</span>
</div>
<div class="card-tldr">用紧凑麦克风阵列分离车内多路并发对话，结合词级时间戳与小语言模型将说话人聚类成对话流。</div>
</div></div>

### #双耳音频

<div class="paper-card paper-card-focus">
<div class="card-rank">⭐</div>
<div class="card-body">
<a class="card-title" href="estimation-of-dense-pinna-landmarks-from-3d-head-meshes-2612-12910/">Estimation of Dense Pinna Landmarks from 3D Head Meshes</a>
<div class="card-meta">
<span class="card-score">8.8</span>
<span class="tag-pill">#双耳音频</span>
</div>
<div class="card-tldr">在3D头部网格上估计205点密集耳廓关键点，融合形状模型、DiffusionNet与多视角热图网络，达1.65mm误差。</div>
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
| 🥇 | [Conversation FM: Tuning into Any Conversation in Acoustic Sp…](conversation-fm-tuning-into-any-conversation-in-acoustic-spa-2612-12241/) 🎯 | **8.8** | #语音分离 |
| 🥈 | [Beyond Hard Transcripts: A Continuous Interface to Pre-train…](beyond-hard-transcripts-a-continuous-interface-to-pre-traine-2612-12745/) 🎯 | **8.8** | #语音增强 |
| 🥉 | [Estimation of Dense Pinna Landmarks from 3D Head Meshes](estimation-of-dense-pinna-landmarks-from-3d-head-meshes-2612-12910/) 🎯 | **8.8** | #双耳音频 |
| 4. | [Speak Early, Commit Late: An Anchor-Producer Architecture fo…](speak-early-commit-late-an-anchor-producer-architecture-for--2612-12517/) | **7.8** | #语音对话系统 |
| 5. | [StripeAttn: Continuous Temporal Stripes for Training-Free Sp…](stripeattn-continuous-temporal-stripes-for-training-free-spa-2612-12344/) | **7.2** | #音频生成 |
| 6. | [cbias: A Unified Toolkit for Benchmarking Contextual Biasing…](cbias-a-unified-toolkit-for-benchmarking-contextual-biasing--2612-12661/) | **7.2** | #语音识别 |
| 7. | [Listen, Look Up, Learn: Towards Recursively Self-Improving A…](listen-look-up-learn-towards-recursively-self-improving-auto-2612-12673/) | **7.2** | #语音识别 |
| 8. | [UpBeat: Learning to Move Without Looking Ahead for Streaming…](upbeat-learning-to-move-without-looking-ahead-for-streaming--2612-12298/) | **6.8** | #音频生成 |
| 9. | [Does Bias Jump at the Modality Boundary in LLM-based ASR?](does-bias-jump-at-the-modality-boundary-in-llm-based-asr-2612-12426/) | **6.8** | #语音识别 |
| 10. | [Which Mandarin Speakers Should Validate a Dialect Detector? …](which-mandarin-speakers-should-validate-a-dialect-detector-e-2612-12657/) | **6.8** | #语音识别 |

## 📋 论文卡片速览

<div class="paper-card">
<div class="card-rank">🥇</div>
<div class="card-body">
<a class="card-title" href="conversation-fm-tuning-into-any-conversation-in-acoustic-spa-2612-12241/">Conversation FM: Tuning into Any Conversation in Acoustic Spaces</a> <span class="focus-mark">🎯</span>
<div class="card-meta">
<span class="card-score">8.8</span>
<span class="tag-pill">#语音分离</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">用紧凑麦克风阵列分离车内多路并发对话，结合词级时间戳与小语言模型将说话人聚类成对话流。</div>
<div class="card-action">
<a href="conversation-fm-tuning-into-any-conversation-in-acoustic-spa-2612-12241/">详情 →</a> · <a href="https://arxiv.org/abs/2612.12241" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥈</div>
<div class="card-body">
<a class="card-title" href="beyond-hard-transcripts-a-continuous-interface-to-pre-traine-2612-12745/">Beyond Hard Transcripts: A Continuous Interface to Pre-trained TTS for Dysarthric Speech Reconstruction</a> <span class="focus-mark">🎯</span>
<div class="card-meta">
<span class="card-score">8.8</span>
<span class="tag-pill">#语音增强</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">用CTC对齐把构音障碍语音压成连续前缀，引导预训练TTS重建清晰语音，并用GRPO按ASR可懂度优化。</div>
<div class="card-action">
<a href="beyond-hard-transcripts-a-continuous-interface-to-pre-traine-2612-12745/">详情 →</a> · <a href="https://arxiv.org/abs/2612.12745" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥉</div>
<div class="card-body">
<a class="card-title" href="estimation-of-dense-pinna-landmarks-from-3d-head-meshes-2612-12910/">Estimation of Dense Pinna Landmarks from 3D Head Meshes</a> <span class="focus-mark">🎯</span>
<div class="card-meta">
<span class="card-score">8.8</span>
<span class="tag-pill">#双耳音频</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">在3D头部网格上估计205点密集耳廓关键点，融合形状模型、DiffusionNet与多视角热图网络，达1.65mm误差。</div>
<div class="card-action">
<a href="estimation-of-dense-pinna-landmarks-from-3d-head-meshes-2612-12910/">详情 →</a> · <a href="https://arxiv.org/abs/2612.12910" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">4.</div>
<div class="card-body">
<a class="card-title" href="speak-early-commit-late-an-anchor-producer-architecture-for--2612-12517/">Speak Early, Commit Late: An Anchor-Producer Architecture for Thinking While Speaking in a Full-Duplex Voice Model</a>
<div class="card-meta">
<span class="card-score">7.8</span>
<span class="tag-pill">#语音对话系统</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">提出锚点-制片人架构，让27B全双工语音模型边思考边说话，用承诺策略将口语答案准确率从83.1%提至97.6%。</div>
<div class="card-action">
<a href="speak-early-commit-late-an-anchor-producer-architecture-for--2612-12517/">详情 →</a> · <a href="https://arxiv.org/abs/2612.12517" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">5.</div>
<div class="card-body">
<a class="card-title" href="stripeattn-continuous-temporal-stripes-for-training-free-spa-2612-12344/">StripeAttn: Continuous Temporal Stripes for Training-Free Sparse Attention in Joint Audio-Video Generation</a>
<div class="card-meta">
<span class="card-score">7.2</span>
<span class="tag-pill">#音频生成</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">针对音视频联合扩散Transformer注意力开销大的问题，提出免训练稀疏注意力StripeAttn，仅稀疏化视频token注意力，实现1.767倍端到端加速且质量不降。</div>
<div class="card-action">
<a href="stripeattn-continuous-temporal-stripes-for-training-free-spa-2612-12344/">详情 →</a> · <a href="https://arxiv.org/abs/2612.12344" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">6.</div>
<div class="card-body">
<a class="card-title" href="cbias-a-unified-toolkit-for-benchmarking-contextual-biasing--2612-12661/">cbias: A Unified Toolkit for Benchmarking Contextual Biasing in ASR</a>
<div class="card-meta">
<span class="card-score">7.2</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">开源工具包 cbias 统一复现七种上下文偏置方法，在 Whisper 与 Parakeet 上跨 LibriSpeech 与 Earnings-22 做可复现对比。</div>
<div class="card-action">
<a href="cbias-a-unified-toolkit-for-benchmarking-contextual-biasing--2612-12661/">详情 →</a> · <a href="https://arxiv.org/abs/2612.12661" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">7.</div>
<div class="card-body">
<a class="card-title" href="listen-look-up-learn-towards-recursively-self-improving-auto-2612-12673/">Listen, Look Up, Learn: Towards Recursively Self-Improving Automatic Speech Recognition</a>
<div class="card-meta">
<span class="card-score">7.2</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">提出 RSI-ASR，利用域词典让 ASR 模型自我重解码纠正错误词，生成精炼伪标签迭代自训练，实现无外部模型的无监督递归自我提升。</div>
<div class="card-action">
<a href="listen-look-up-learn-towards-recursively-self-improving-auto-2612-12673/">详情 →</a> · <a href="https://arxiv.org/abs/2612.12673" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">8.</div>
<div class="card-body">
<a class="card-title" href="upbeat-learning-to-move-without-looking-ahead-for-streaming--2612-12298/">UpBeat: Learning to Move Without Looking Ahead for Streaming Co-Speech Motion Generation</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音频生成</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">提出零音频前瞻的流式语音驱动动作生成模型 UpBeat，并用审计方法揭示现有因果模型的未来信息泄漏。</div>
<div class="card-action">
<a href="upbeat-learning-to-move-without-looking-ahead-for-streaming--2612-12298/">详情 →</a> · <a href="https://arxiv.org/abs/2612.12298" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">9.</div>
<div class="card-body">
<a class="card-title" href="does-bias-jump-at-the-modality-boundary-in-llm-based-asr-2612-12426/">Does Bias Jump at the Modality Boundary in LLM-based ASR?</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">系统探测LLM-based ASR中编码器-投影器-语言模型各层表征，发现说话人群体差异并未在模态边界处一致放大。</div>
<div class="card-action">
<a href="does-bias-jump-at-the-modality-boundary-in-llm-based-asr-2612-12426/">详情 →</a> · <a href="https://arxiv.org/abs/2612.12426" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">10.</div>
<div class="card-body">
<a class="card-title" href="which-mandarin-speakers-should-validate-a-dialect-detector-e-2612-12657/">Which Mandarin Speakers Should Validate a Dialect Detector? Estimating Local False Alarms at a Fixed Recall</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">在固定召回率下用说话人分离协议量化汉语方言检测中的普通话误报，发现跨区域估计不可迁移。</div>
<div class="card-action">
<a href="which-mandarin-speakers-should-validate-a-dialect-detector-e-2612-12657/">详情 →</a> · <a href="https://arxiv.org/abs/2612.12657" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
