---
title: "语音/音频论文速递 2026-12-02"
date: 2026-12-02T09:00:00+08:00
draft: false
categories: ["每日速递"]
tags: []
summary: "今日 10 篇 · 重点领域 1 篇 · 最高分 8.2（#音频生成）"
ShowToc: false
---

<div class="daily-stats">
<div class="stat-card"><div class="stat-num">10</div><div class="stat-label">分析论文</div></div>
<div class="stat-card stat-focus"><div class="stat-num">1</div><div class="stat-label">重点领域</div></div>
<div class="stat-card stat-top"><div class="stat-num">8.2</div><div class="stat-label">最高分</div></div>
</div>

## ⚡ 今日方向分布

| 方向 | 数量 | 分布 |
| --- | --- | --- |
| #说话人日志 | 2篇 | `██████████` |
| #音频生成 | 1篇 | `█████` |
| #语音增强 | 1篇 | `█████` |
| #音乐生成 | 1篇 | `█████` |
| #语音理解 | 1篇 | `█████` |
| #音乐转录 | 1篇 | `█████` |
| #语音合成 | 1篇 | `█████` |
| #语音识别 | 1篇 | `█████` |

## 🎯 本站重点领域

> 语音增强 · 目标说话人提取 · 语音分离 · 双耳音频 · 乐器分离

### #语音增强

<div class="paper-card paper-card-focus">
<div class="card-rank">⭐</div>
<div class="card-body">
<a class="card-title" href="noise-disentanglement-via-cross-reconstruction-for-noise-rob-2612-01910/">Noise Disentanglement via Cross-Reconstruction for Noise-Robust Speaker Verification</a>
<div class="card-meta">
<span class="card-score">8.2</span>
<span class="tag-pill">#语音增强</span>
</div>
<div class="card-tldr">提出交叉重建框架CRND，用两个轻量编码器分别编码含噪语音与注入噪声，通过跨视图重建与多视图对比损失实现噪声解耦，提升噪声鲁棒说话人确认。</div>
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
| 🥇 | [Mureka-Synth: Unified Zero-Shot Synthesis of Singing Voices …](mureka-synth-unified-zero-shot-synthesis-of-singing-voices-a-2612-01613/) | **8.2** | #音频生成 |
| 🥈 | [Noise Disentanglement via Cross-Reconstruction for Noise-Rob…](noise-disentanglement-via-cross-reconstruction-for-noise-rob-2612-01910/) 🎯 | **8.2** | #语音增强 |
| 🥉 | [MiguMusic V1.0: Full-Song Generation and Rearrangement via D…](migumusic-v1-0-full-song-generation-and-rearrangement-via-du-2612-01638/) | **7.8** | #音乐生成 |
| 4. | [Query-Oriented and Reasoning-Aware Perception for Versatile …](query-oriented-and-reasoning-aware-perception-for-versatile--2612-01740/) | **7.8** | #语音理解 |
| 5. | [STRAdi: Real-Time Violin Transcription for Score Following](stradi-real-time-violin-transcription-for-score-following-2612-01513/) | **7.2** | #音乐转录 |
| 6. | [Can a Voice Change Its Medium? A 0.1%-Parameter Bridge Betwe…](can-a-voice-change-its-medium-a-0-1-parameter-bridge-between-2612-01594/) | **7.2** | #语音合成 |
| 7. | [Xing-Audio4.0-ASR Technical Report](xing-audio4-0-asr-technical-report-2612-01575/) | **7.0** | #语音识别 |
| 8. | [DLF-EEND: Dynamic Layer Fusion for End-to-End Speaker Diariz…](dlf-eend-dynamic-layer-fusion-for-end-to-end-speaker-diariza-2612-01778/) | **6.8** | #说话人日志 |
| 9. | [Exploring Text-to-Speech as a Data Source for Speaker Diariz…](exploring-text-to-speech-as-a-data-source-for-speaker-diariz-2612-01804/) | **6.8** | #说话人日志 |
| 10. | [Sound radiation from an unflanged circular pipe: full-range …](sound-radiation-from-an-unflanged-circular-pipe-full-range-a-2612-01816/) | **5.5** | #声学模拟 |

## 📋 论文卡片速览

<div class="paper-card">
<div class="card-rank">🥇</div>
<div class="card-body">
<a class="card-title" href="mureka-synth-unified-zero-shot-synthesis-of-singing-voices-a-2612-01613/">Mureka-Synth: Unified Zero-Shot Synthesis of Singing Voices and Instruments</a>
<div class="card-meta">
<span class="card-score">8.2</span>
<span class="tag-pill">#音频生成</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">用1B参数DiT+flow matching统一歌声、语音与乐器零样本合成，共享VAE隐空间与F0接口，蒸馏至两步采样。</div>
<div class="card-action">
<a href="mureka-synth-unified-zero-shot-synthesis-of-singing-voices-a-2612-01613/">详情 →</a> · <a href="https://arxiv.org/abs/2612.01613" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥈</div>
<div class="card-body">
<a class="card-title" href="noise-disentanglement-via-cross-reconstruction-for-noise-rob-2612-01910/">Noise Disentanglement via Cross-Reconstruction for Noise-Robust Speaker Verification</a> <span class="focus-mark">🎯</span>
<div class="card-meta">
<span class="card-score">8.2</span>
<span class="tag-pill">#语音增强</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">提出交叉重建框架CRND，用两个轻量编码器分别编码含噪语音与注入噪声，通过跨视图重建与多视图对比损失实现噪声解耦，提升噪声鲁棒说话人确认。</div>
<div class="card-action">
<a href="noise-disentanglement-via-cross-reconstruction-for-noise-rob-2612-01910/">详情 →</a> · <a href="https://arxiv.org/abs/2612.01910" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥉</div>
<div class="card-body">
<a class="card-title" href="migumusic-v1-0-full-song-generation-and-rearrangement-via-du-2612-01638/">MiguMusic V1.0: Full-Song Generation and Rearrangement via Dual-Codebook Modeling and Cascaded Acoustic Refinement</a>
<div class="card-meta">
<span class="card-score">7.8</span>
<span class="tag-pill">#音乐生成</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">提出双码本音乐tokenizer DoMT与级联扩散Transformer，实现歌词+风格驱动的整曲立体声生成与重编排。</div>
<div class="card-action">
<a href="migumusic-v1-0-full-song-generation-and-rearrangement-via-du-2612-01638/">详情 →</a> · <a href="https://arxiv.org/abs/2612.01638" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">4.</div>
<div class="card-body">
<a class="card-title" href="query-oriented-and-reasoning-aware-perception-for-versatile--2612-01740/">Query-Oriented and Reasoning-Aware Perception for Versatile Speech Understanding</a>
<div class="card-meta">
<span class="card-score">7.8</span>
<span class="tag-pill">#语音理解</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">提出QRPO强化学习算法训练Perceiver按查询生成推理感知描述，配合任意LLM Reasoner构成PERE框架，在多个语音理解基准上取得显著提升。</div>
<div class="card-action">
<a href="query-oriented-and-reasoning-aware-perception-for-versatile--2612-01740/">详情 →</a> · <a href="https://arxiv.org/abs/2612.01740" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">5.</div>
<div class="card-body">
<a class="card-title" href="stradi-real-time-violin-transcription-for-score-following-2612-01513/">STRAdi: Real-Time Violin Transcription for Score Following</a>
<div class="card-meta">
<span class="card-score">7.2</span>
<span class="tag-pill">#音乐转录</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">提出全因果流式小提琴转录模型 STRAdi，配合符号跟踪器实现实时乐谱跟随，性能接近非因果离线版本。</div>
<div class="card-action">
<a href="stradi-real-time-violin-transcription-for-score-following-2612-01513/">详情 →</a> · <a href="https://arxiv.org/abs/2612.01513" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">6.</div>
<div class="card-body">
<a class="card-title" href="can-a-voice-change-its-medium-a-0-1-parameter-bridge-between-2612-01594/">Can a Voice Change Its Medium? A 0.1%-Parameter Bridge Between Frozen Speech Giants</a>
<div class="card-meta">
<span class="card-score">7.2</span>
<span class="tag-pill">#语音合成</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">用约0.1%参数的前馈时序桥接器，把冻结的语音生成器接到冻结的声学解码器上，实现跨帧率、跨编码流形的低成本拼接。</div>
<div class="card-action">
<a href="can-a-voice-change-its-medium-a-0-1-parameter-bridge-between-2612-01594/">详情 →</a> · <a href="https://arxiv.org/abs/2612.01594" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">7.</div>
<div class="card-body">
<a class="card-title" href="xing-audio4-0-asr-technical-report-2612-01575/">Xing-Audio4.0-ASR Technical Report</a>
<div class="card-meta">
<span class="card-score">7.0</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">提出生成式语音识别范式GSR与统一语音基座模型Xing-Audio4.0-ASR，含MoE适配器、CTC辅助分支与Domino推测解码加速。</div>
<div class="card-action">
<a href="xing-audio4-0-asr-technical-report-2612-01575/">详情 →</a> · <a href="https://arxiv.org/abs/2612.01575" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">8.</div>
<div class="card-body">
<a class="card-title" href="dlf-eend-dynamic-layer-fusion-for-end-to-end-speaker-diariza-2612-01778/">DLF-EEND: Dynamic Layer Fusion for End-to-End Speaker Diarization</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#说话人日志</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">提出DLF-EEND，训练时用动态路由辅助分支融合Transformer多层表示，推理仅用主分支，降低DER。</div>
<div class="card-action">
<a href="dlf-eend-dynamic-layer-fusion-for-end-to-end-speaker-diariza-2612-01778/">详情 →</a> · <a href="https://arxiv.org/abs/2612.01778" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">9.</div>
<div class="card-body">
<a class="card-title" href="exploring-text-to-speech-as-a-data-source-for-speaker-diariz-2612-01804/">Exploring Text-to-Speech as a Data Source for Speaker Diarization</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#说话人日志</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">系统比较三种TTS数据生成策略（直接音色克隆、跨语言克隆、目标域参考生成）对端到端说话人日志训练的影响。</div>
<div class="card-action">
<a href="exploring-text-to-speech-as-a-data-source-for-speaker-diariz-2612-01804/">详情 →</a> · <a href="https://arxiv.org/abs/2612.01804" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">10.</div>
<div class="card-body">
<a class="card-title" href="sound-radiation-from-an-unflanged-circular-pipe-full-range-a-2612-01816/">Sound radiation from an unflanged circular pipe: full-range approximations, benchmarks and comparison with other radiators</a>
<div class="card-meta">
<span class="card-score">5.5</span>
<span class="tag-pill">#声学模拟</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">给出无凸缘圆管声辐射在全ka范围的高精度有理/指数/平方根近似，并修正端修正系数为0.612701a。</div>
<div class="card-action">
<a href="sound-radiation-from-an-unflanged-circular-pipe-full-range-a-2612-01816/">详情 →</a> · <a href="https://arxiv.org/abs/2612.01816" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
