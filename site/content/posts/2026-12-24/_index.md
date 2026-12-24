---
title: "语音/音频论文速递 2026-12-24"
date: 2026-12-24T09:00:00+08:00
draft: false
categories: ["每日速递"]
tags: []
summary: "今日 10 篇 · 重点领域 0 篇 · 最高分 7.8（#语音合成）"
ShowToc: false
---

<div class="daily-stats">
<div class="stat-card"><div class="stat-num">10</div><div class="stat-label">分析论文</div></div>
<div class="stat-card stat-focus"><div class="stat-num">0</div><div class="stat-label">重点领域</div></div>
<div class="stat-card stat-top"><div class="stat-num">7.8</div><div class="stat-label">最高分</div></div>
</div>

## ⚡ 今日方向分布

| 方向 | 数量 | 分布 |
| --- | --- | --- |
| #语音编码 | 2篇 | `██████████` |
| #语音合成 | 1篇 | `█████` |
| #音频数据集 | 1篇 | `█████` |
| #音频理解 | 1篇 | `█████` |
| #音频生成 | 1篇 | `█████` |
| #多模态交互 | 1篇 | `█████` |
| #语音匿名化 | 1篇 | `█████` |
| #说话人确认 | 1篇 | `█████` |

## 🎯 本站重点领域

> 语音增强 · 目标说话人提取 · 语音分离 · 双耳音频 · 乐器分离

### #语音增强

<p class="empty-hint">今日无新论文命中，推荐回顾该方向的经典工作：</p>
<div class="paper-card paper-card-classic">
<div class="card-rank">📚</div>
<div class="card-body">
<a class="card-title" href="https://ieeexplore.ieee.org/document/6932438" target="_blank" rel="noopener">A Regression Approach to Speech Enhancement Based on Deep Neural Networks</a> <span class="classic-badge">经典</span>
<div class="card-meta">
<span class="card-venue">TASLP 2015</span>
<span class="tag-pill tag-pill-soft">#语音增强</span>
</div>
<div class="card-tldr">首次系统验证 DNN 直接回归对数功率谱的语音增强范式，奠定后续大量 mask / mapping 方法的基础。</div>
<div class="card-authors">Yong Xu, Jun Du, Li-Rong Dai, Chin-Hui Lee</div>
</div></div>
<div class="paper-card paper-card-classic">
<div class="card-rank">📚</div>
<div class="card-body">
<a class="card-title" href="https://arxiv.org/abs/1809.07454" target="_blank" rel="noopener">Conv-TasNet: Surpassing Ideal Time-Frequency Magnitude Masking</a> <span class="classic-badge">经典</span>
<div class="card-meta">
<span class="card-venue">TASLP 2019</span>
<span class="tag-pill tag-pill-soft">#语音增强</span>
</div>
<div class="card-tldr">时域端到端分离/增强里程碑，证明 1D 卷积可超越 STFT 域 IRM/IBM 上限。</div>
<div class="card-authors">Yi Luo, Nima Mesgarani</div>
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

<p class="empty-hint">今日无新论文命中，推荐回顾该方向的经典工作：</p>
<div class="paper-card paper-card-classic">
<div class="card-rank">📚</div>
<div class="card-body">
<a class="card-title" href="https://arxiv.org/abs/2111.10882" target="_blank" rel="noopener">Binaural Audio Generation via Multi-task Learning</a> <span class="classic-badge">经典</span>
<div class="card-meta">
<span class="card-venue">ACM TOG 2021</span>
<span class="tag-pill tag-pill-soft">#双耳音频</span>
</div>
<div class="card-tldr">联合 mono-to-binaural 与几何信息预测，提升合成空间感。</div>
<div class="card-authors">Sijia Li, Sagar Vaze, et al.</div>
</div></div>
<div class="paper-card paper-card-classic">
<div class="card-rank">📚</div>
<div class="card-body">
<a class="card-title" href="https://arxiv.org/abs/1812.04204" target="_blank" rel="noopener">2.5D Visual Sound</a> <span class="classic-badge">经典</span>
<div class="card-meta">
<span class="card-venue">CVPR 2019</span>
<span class="tag-pill tag-pill-soft">#双耳音频</span>
</div>
<div class="card-tldr">用单视频引导 mono → binaural，视听双耳音频合成开创性工作。</div>
<div class="card-authors">Ruohan Gao, Kristen Grauman</div>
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
| 🥇 | [ExpCritic: A Human-Aligned Judge Model for Speech Expressive…](expcritic-a-human-aligned-judge-model-for-speech-expressiven-2612-38581/) | **7.8** | #语音合成 |
| 🥈 | [A Narrowband, Low-Delay Radio Autoencoder for Speech over HF…](a-narrowband-low-delay-radio-autoencoder-for-speech-over-hf--2612-38097/) | **7.2** | #语音编码 |
| 🥉 | [SIMAP: A Large-Scale Sample-Based Instrument Dataset](simap-a-large-scale-sample-based-instrument-dataset-2612-37858/) | **6.8** | #音频数据集 |
| 4. | [AF-JEV: Audio-Faithful JEV Models That Keep Listening as The…](af-jev-audio-faithful-jev-models-that-keep-listening-as-they-2612-38166/) | **6.8** | #音频理解 |
| 5. | [ReSpecMo: Retrieval Spec-Motion guided for Piano Hand Motion…](respecmo-retrieval-spec-motion-guided-for-piano-hand-motion--2612-38242/) | **6.8** | #音频生成 |
| 6. | [Agreeing on Allocation: Shared-Prefix Selective Adaptation f…](agreeing-on-allocation-shared-prefix-selective-adaptation-fo-2612-38256/) | **6.8** | #语音编码 |
| 7. | [Imagining: Text-Only Training for Streaming Omni-Modal Inter…](imagining-text-only-training-for-streaming-omni-modal-intera-2612-38500/) | **6.8** | #多模态交互 |
| 8. | [The VoicePrivacy 2026 Challenge: Advancing Privacy and Utili…](the-voiceprivacy-2026-challenge-advancing-privacy-and-utilit-2612-38528/) | **6.8** | #语音匿名化 |
| 9. | [Interpretable Speaker Verification via a Structured Speaker …](interpretable-speaker-verification-via-a-structured-speaker--2612-39660/) | **6.8** | #说话人确认 |
| 10. | [Adapting Pretrained ASR Models for Brain-to-Text Decoding](adapting-pretrained-asr-models-for-brain-to-text-decoding-2612-37829/) | **6.0** | #语音识别 |

## 📋 论文卡片速览

<div class="paper-card">
<div class="card-rank">🥇</div>
<div class="card-body">
<a class="card-title" href="expcritic-a-human-aligned-judge-model-for-speech-expressiven-2612-38581/">ExpCritic: A Human-Aligned Judge Model for Speech Expressiveness via Bidirectional Synthetic Preference Augmentation</a>
<div class="card-meta">
<span class="card-score">7.8</span>
<span class="tag-pill">#语音合成</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">提出双向合成偏好增强训练表现力评判模型 ExpCritic，并作为 GRPO 奖励模型提升 TTS 表现力。</div>
<div class="card-action">
<a href="expcritic-a-human-aligned-judge-model-for-speech-expressiven-2612-38581/">详情 →</a> · <a href="https://arxiv.org/abs/2612.38581" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥈</div>
<div class="card-body">
<a class="card-title" href="a-narrowband-low-delay-radio-autoencoder-for-speech-over-hf--2612-38097/">A Narrowband, Low-Delay Radio Autoencoder for Speech over HF Radio with Emergent Pilots</a>
<div class="card-meta">
<span class="card-score">7.2</span>
<span class="tag-pill">#语音编码</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">RADE V2 将均衡、同步与频偏补偿并入神经编解码器，在 820 Hz 窄带内实现 40 ms 低延迟 HF 语音传输。</div>
<div class="card-action">
<a href="a-narrowband-low-delay-radio-autoencoder-for-speech-over-hf--2612-38097/">详情 →</a> · <a href="https://arxiv.org/abs/2612.38097" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥉</div>
<div class="card-body">
<a class="card-title" href="simap-a-large-scale-sample-based-instrument-dataset-2612-37858/">SIMAP: A Large-Scale Sample-Based Instrument Dataset</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音频数据集</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">发布97,494个基于采样的MIDI可控乐器数据集SIMAP，含快速渲染接口，并验证其训练乐器识别模型的泛化性。</div>
<div class="card-action">
<a href="simap-a-large-scale-sample-based-instrument-dataset-2612-37858/">详情 →</a> · <a href="https://arxiv.org/abs/2612.37858" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">4.</div>
<div class="card-body">
<a class="card-title" href="af-jev-audio-faithful-jev-models-that-keep-listening-as-they-2612-38166/">AF-JEV: Audio-Faithful JEV Models That Keep Listening as They Learn New Skills</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音频理解</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">提出AF-JEV与Prosody-Contrast Replay，用韵律对比压力样本替代部分重放数据，使JEV模型在无回放增量学习中保持对音频的依赖。</div>
<div class="card-action">
<a href="af-jev-audio-faithful-jev-models-that-keep-listening-as-they-2612-38166/">详情 →</a> · <a href="https://arxiv.org/abs/2612.38166" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">5.</div>
<div class="card-body">
<a class="card-title" href="respecmo-retrieval-spec-motion-guided-for-piano-hand-motion--2612-38242/">ReSpecMo: Retrieval Spec-Motion guided for Piano Hand Motion Generation</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音频生成</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">提出检索增强的音频到钢琴手部动作生成框架，用帧级频谱-动作检索为扩散生成器提供时间对齐引导。</div>
<div class="card-action">
<a href="respecmo-retrieval-spec-motion-guided-for-piano-hand-motion--2612-38242/">详情 →</a> · <a href="https://arxiv.org/abs/2612.38242" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">6.</div>
<div class="card-body">
<a class="card-title" href="agreeing-on-allocation-shared-prefix-selective-adaptation-fo-2612-38256/">Agreeing on Allocation: Shared-Prefix Selective Adaptation for Frozen Speech Codecs</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#语音编码</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">提出一种离线后处理方法，在冻结神经语音编解码器上按帧自适应分配固定码率预算，并用选择性部署控制质量风险。</div>
<div class="card-action">
<a href="agreeing-on-allocation-shared-prefix-selective-adaptation-fo-2612-38256/">详情 →</a> · <a href="https://arxiv.org/abs/2612.38256" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">7.</div>
<div class="card-body">
<a class="card-title" href="imagining-text-only-training-for-streaming-omni-modal-intera-2612-38500/">Imagining: Text-Only Training for Streaming Omni-Modal Interaction</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#多模态交互</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">提出 Imagining：仅用文本描述模拟多模态流，训练流式全模态交互模型决定回复或沉默。</div>
<div class="card-action">
<a href="imagining-text-only-training-for-streaming-omni-modal-intera-2612-38500/">详情 →</a> · <a href="https://arxiv.org/abs/2612.38500" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">8.</div>
<div class="card-body">
<a class="card-title" href="the-voiceprivacy-2026-challenge-advancing-privacy-and-utilit-2612-38528/">The VoicePrivacy 2026 Challenge: Advancing Privacy and Utility in Multilingual Voice Anonymization</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#语音匿名化</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">VoicePrivacy 2026 挑战赛新增多语言赛道，用更强攻击者评估 23 个匿名化系统的隐私-效用权衡。</div>
<div class="card-action">
<a href="the-voiceprivacy-2026-challenge-advancing-privacy-and-utilit-2612-38528/">详情 →</a> · <a href="https://arxiv.org/abs/2612.38528" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">9.</div>
<div class="card-body">
<a class="card-title" href="interpretable-speaker-verification-via-a-structured-speaker--2612-39660/">Interpretable Speaker Verification via a Structured Speaker World Model</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#说话人确认</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">用结构化说话人世界模型将WavLM特征解耦为说话人、内容、环境隐状态，并以受控对目标提升SV与零样本SCD。</div>
<div class="card-action">
<a href="interpretable-speaker-verification-via-a-structured-speaker--2612-39660/">详情 →</a> · <a href="https://arxiv.org/abs/2612.39660" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">10.</div>
<div class="card-body">
<a class="card-title" href="adapting-pretrained-asr-models-for-brain-to-text-decoding-2612-37829/">Adapting Pretrained ASR Models for Brain-to-Text Decoding</a>
<div class="card-meta">
<span class="card-score">6.0</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">将预训练 Whisper 编码器-解码器适配到皮层神经信号，实现不依赖音素中间层的端到端脑到文本解码。</div>
<div class="card-action">
<a href="adapting-pretrained-asr-models-for-brain-to-text-decoding-2612-37829/">详情 →</a> · <a href="https://arxiv.org/abs/2612.37829" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
