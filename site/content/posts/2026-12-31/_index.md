---
title: "语音/音频论文速递 2026-12-31"
date: 2026-12-31T09:00:00+08:00
draft: false
categories: ["每日速递"]
tags: []
summary: "今日 9 篇 · 重点领域 2 篇 · 最高分 8.8（#语音增强）"
ShowToc: false
---

<div class="daily-stats">
<div class="stat-card"><div class="stat-num">9</div><div class="stat-label">分析论文</div></div>
<div class="stat-card stat-focus"><div class="stat-num">2</div><div class="stat-label">重点领域</div></div>
<div class="stat-card stat-top"><div class="stat-num">8.8</div><div class="stat-label">最高分</div></div>
</div>

## ⚡ 今日方向分布

| 方向 | 数量 | 分布 |
| --- | --- | --- |
| #语音增强 | 2篇 | `██████████` |
| #语音伪造检测 | 1篇 | `█████` |
| #语音对话 | 1篇 | `█████` |
| #知识编辑 | 1篇 | `█████` |
| #语音识别 | 1篇 | `█████` |
| #多模态大模型 | 1篇 | `█████` |
| #音乐生成 | 1篇 | `█████` |
| #脑电语音解码 | 1篇 | `█████` |

## 🎯 本站重点领域

> 语音增强 · 目标说话人提取 · 语音分离 · 双耳音频 · 乐器分离

### #语音增强

<div class="paper-card paper-card-focus">
<div class="card-rank">⭐</div>
<div class="card-body">
<a class="card-title" href="savsen-multi-channel-audio-visual-speech-enhancement-for-spa-2612-48919/">SAVSEN: Multi-channel Audio-Visual Speech Enhancement for Spatial Audio with Wearable Arrays</a>
<div class="card-meta">
<span class="card-score">8.8</span>
<span class="tag-pill">#语音增强</span>
</div>
<div class="card-tldr">提出多通道音视频语音增强网络 SAVSEN，在可穿戴麦克风阵列上同时提升增强性能与空间线索保真度。</div>
</div></div>
<div class="paper-card paper-card-focus">
<div class="card-rank">⭐</div>
<div class="card-body">
<a class="card-title" href="evspeech-learning-to-reconstruct-speech-with-an-event-camera-2612-47419/">EvSpeech: Learning to Reconstruct Speech with an Event Camera</a>
<div class="card-meta">
<span class="card-score">7.8</span>
<span class="tag-pill">#语音增强</span>
</div>
<div class="card-tldr">首个用真实事件相机数据训练的视觉麦克风，将激光散斑事件流映射为 log-mel 频谱以重建语音。</div>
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
<a class="card-title" href="savsen-multi-channel-audio-visual-speech-enhancement-for-spa-2612-48919/">SAVSEN: Multi-channel Audio-Visual Speech Enhancement for Spatial Audio with Wearable Arrays</a>
<div class="card-meta">
<span class="card-score">8.8</span>
<span class="tag-pill">#语音增强</span>
</div>
<div class="card-tldr">提出多通道音视频语音增强网络 SAVSEN，在可穿戴麦克风阵列上同时提升增强性能与空间线索保真度。</div>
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
| 🥇 | [SAVSEN: Multi-channel Audio-Visual Speech Enhancement for Sp…](savsen-multi-channel-audio-visual-speech-enhancement-for-spa-2612-48919/) 🎯 | **8.8** | #语音增强 |
| 🥈 | [EvSpeech: Learning to Reconstruct Speech with an Event Camer…](evspeech-learning-to-reconstruct-speech-with-an-event-camera-2612-47419/) 🎯 | **7.8** | #语音增强 |
| 🥉 | [VocAxis: A Vocoder Axis for Speech Deepfake Detection Using …](vocaxis-a-vocoder-axis-for-speech-deepfake-detection-using-w-2612-47688/) | **7.8** | #语音伪造检测 |
| 4. | [Listen Deep, Speak Fast: Folding Looped Language Models for …](listen-deep-speak-fast-folding-looped-language-models-for-fu-2612-48807/) | **7.2** | #语音对话 |
| 5. | [Updated Facts Answer the Wrong Questions: Knowledge Editing …](updated-facts-answer-the-wrong-questions-knowledge-editing-a-2612-47343/) | **6.8** | #知识编辑 |
| 6. | [Prefix-Conditioned Acoustic Shortlist Reranking for Speculat…](prefix-conditioned-acoustic-shortlist-reranking-for-speculat-2612-48071/) | **6.8** | #语音识别 |
| 7. | [ProCal-Omni: Zero-Eviction Calibration for Duration-Driven M…](procal-omni-zero-eviction-calibration-for-duration-driven-mo-2612-48325/) | **6.8** | #多模态大模型 |
| 8. | [GroovaMusic: An End-to-End Music Generation Agent Built Arou…](groovamusic-an-end-to-end-music-generation-agent-built-aroun-2612-48515/) | **6.2** | #音乐生成 |
| 9. | [Spatio-Spectral Domain-Adversarial Learning for Cross-Sessio…](spatio-spectral-domain-adversarial-learning-for-cross-sessio-2612-47640/) | **5.8** | #脑电语音解码 |

## 📋 论文卡片速览

<div class="paper-card">
<div class="card-rank">🥇</div>
<div class="card-body">
<a class="card-title" href="savsen-multi-channel-audio-visual-speech-enhancement-for-spa-2612-48919/">SAVSEN: Multi-channel Audio-Visual Speech Enhancement for Spatial Audio with Wearable Arrays</a> <span class="focus-mark">🎯</span>
<div class="card-meta">
<span class="card-score">8.8</span>
<span class="tag-pill">#语音增强</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">提出多通道音视频语音增强网络 SAVSEN，在可穿戴麦克风阵列上同时提升增强性能与空间线索保真度。</div>
<div class="card-action">
<a href="savsen-multi-channel-audio-visual-speech-enhancement-for-spa-2612-48919/">详情 →</a> · <a href="https://arxiv.org/abs/2612.48919" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥈</div>
<div class="card-body">
<a class="card-title" href="evspeech-learning-to-reconstruct-speech-with-an-event-camera-2612-47419/">EvSpeech: Learning to Reconstruct Speech with an Event Camera</a> <span class="focus-mark">🎯</span>
<div class="card-meta">
<span class="card-score">7.8</span>
<span class="tag-pill">#语音增强</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">首个用真实事件相机数据训练的视觉麦克风，将激光散斑事件流映射为 log-mel 频谱以重建语音。</div>
<div class="card-action">
<a href="evspeech-learning-to-reconstruct-speech-with-an-event-camera-2612-47419/">详情 →</a> · <a href="https://arxiv.org/abs/2612.47419" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥉</div>
<div class="card-body">
<a class="card-title" href="vocaxis-a-vocoder-axis-for-speech-deepfake-detection-using-w-2612-47688/">VocAxis: A Vocoder Axis for Speech Deepfake Detection Using Whitened Representations from Frozen Self-Supervised Encoders</a>
<div class="card-meta">
<span class="card-score">7.8</span>
<span class="tag-pill">#语音伪造检测</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">利用冻结SSL编码器的白化表征估计声码器轴，实现零参数与轻量线性分类的跨域语音深伪检测。</div>
<div class="card-action">
<a href="vocaxis-a-vocoder-axis-for-speech-deepfake-detection-using-w-2612-47688/">详情 →</a> · <a href="https://arxiv.org/abs/2612.47688" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">4.</div>
<div class="card-body">
<a class="card-title" href="listen-deep-speak-fast-folding-looped-language-models-for-fu-2612-48807/">Listen Deep, Speak Fast: Folding Looped Language Models for Full-Duplex Spoken Dialogue</a>
<div class="card-meta">
<span class="card-score">7.2</span>
<span class="tag-pill">#语音对话</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">提出DuplexLoop，将循环语言模型的多层迭代折叠到更少的前向传播中，在保持全双工对话推理精度的同时，将逐token解码加速约2至4倍。</div>
<div class="card-action">
<a href="listen-deep-speak-fast-folding-looped-language-models-for-fu-2612-48807/">详情 →</a> · <a href="https://arxiv.org/abs/2612.48807" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">5.</div>
<div class="card-body">
<a class="card-title" href="updated-facts-answer-the-wrong-questions-knowledge-editing-a-2612-47343/">Updated Facts Answer the Wrong Questions: Knowledge Editing Across Text and Speech</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#知识编辑</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">系统分析文本与语音语言模型知识编辑的跨模态迁移、干扰与遗忘，并提出针对性监督信号。</div>
<div class="card-action">
<a href="updated-facts-answer-the-wrong-questions-knowledge-editing-a-2612-47343/">详情 →</a> · <a href="https://arxiv.org/abs/2612.47343" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">6.</div>
<div class="card-body">
<a class="card-title" href="prefix-conditioned-acoustic-shortlist-reranking-for-speculat-2612-48071/">Prefix-Conditioned Acoustic Shortlist Reranking for Speculative ASR</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">在CTC-Cond投机ASR中引入滚动top-64声学候选与3.32M参数历史重排器，修复纠错后位置1命中率骤降问题。</div>
<div class="card-action">
<a href="prefix-conditioned-acoustic-shortlist-reranking-for-speculat-2612-48071/">详情 →</a> · <a href="https://arxiv.org/abs/2612.48071" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">7.</div>
<div class="card-body">
<a class="card-title" href="procal-omni-zero-eviction-calibration-for-duration-driven-mo-2612-48325/">ProCal-Omni: Zero-Eviction Calibration for Duration-Driven Modality Starvation in Audio-Visual LLMs</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#多模态大模型</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">提出免训练单次解码控制器 ProCal-Omni，按音视频 token 数量平衡，校准短片段视觉过密与长视频音频过密造成的模态失衡。</div>
<div class="card-action">
<a href="procal-omni-zero-eviction-calibration-for-duration-driven-mo-2612-48325/">详情 →</a> · <a href="https://arxiv.org/abs/2612.48325" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">8.</div>
<div class="card-body">
<a class="card-title" href="groovamusic-an-end-to-end-music-generation-agent-built-aroun-2612-48515/">GroovaMusic: An End-to-End Music Generation Agent Built Around a Stable Autoregressive Text-to-Music Model with Continuous Representations</a>
<div class="card-meta">
<span class="card-score">6.2</span>
<span class="tag-pill">#音乐生成</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">提出端到端音乐生成智能体 GroovaMusic，含 Composer 与 Producer，用连续表示自回归生成音乐并缓解误差累积与崩溃。</div>
<div class="card-action">
<a href="groovamusic-an-end-to-end-music-generation-agent-built-aroun-2612-48515/">详情 →</a> · <a href="https://arxiv.org/abs/2612.48515" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">9.</div>
<div class="card-body">
<a class="card-title" href="spatio-spectral-domain-adversarial-learning-for-cross-sessio-2612-47640/">Spatio-Spectral Domain-Adversarial Learning for Cross-Session Semantic EEG Decoding</a>
<div class="card-meta">
<span class="card-score">5.8</span>
<span class="tag-pill">#脑电语音解码</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">用空谱域表示加域对抗学习，实现无需目标会话校准的跨会话脑电语义解码。</div>
<div class="card-action">
<a href="spatio-spectral-domain-adversarial-learning-for-cross-sessio-2612-47640/">详情 →</a> · <a href="https://arxiv.org/abs/2612.47640" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
