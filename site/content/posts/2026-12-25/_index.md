---
title: "语音/音频论文速递 2026-12-25"
date: 2026-12-25T09:00:00+08:00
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
| #语音识别 | 2篇 | `██████████` |
| #音频生成 | 1篇 | `█████` |
| #语音合成 | 1篇 | `█████` |
| #音频理解 | 1篇 | `█████` |
| #音频水印 | 1篇 | `█████` |
| #阿尔茨海默病检测 | 1篇 | `█████` |
| #音乐生成 | 1篇 | `█████` |
| #音频聚类 | 1篇 | `█████` |

## 🎯 本站重点领域

> 语音增强 · 目标说话人提取 · 语音分离 · 双耳音频 · 乐器分离

### #语音增强

<div class="paper-card paper-card-focus">
<div class="card-rank">⭐</div>
<div class="card-body">
<a class="card-title" href="from-zero-shot-to-fine-tuned-speech-in-noise-intelligibility-2612-40385/">From Zero-Shot to Fine-Tuned: Speech-in-Noise Intelligibility Benefits Across Open-Source Voice-Cloning Systems</a>
<div class="card-meta">
<span class="card-score">7.8</span>
<span class="tag-pill">#语音合成</span>
</div>
<div class="card-tldr">比较四个开源语音克隆系统在噪声下的可懂度收益，发现零样本克隆普遍优于原声，微调效果因预训练规模而异。</div>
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
| 🥇 | [SpeechReader: Text LLMs Understand, Edit, and Generate Speec…](speechreader-text-llms-understand-edit-and-generate-speech-w-2612-39974/) | **8.2** | #音频生成 |
| 🥈 | [From Zero-Shot to Fine-Tuned: Speech-in-Noise Intelligibilit…](from-zero-shot-to-fine-tuned-speech-in-noise-intelligibility-2612-40385/) 🎯 | **7.8** | #语音合成 |
| 🥉 | [AAC-BENCH: Benchmarking Audio as Context for Proactive Voice…](aac-bench-benchmarking-audio-as-context-for-proactive-voice--2612-40235/) | **6.8** | #音频理解 |
| 4. | [LatentAttack: A Black-Box Framework for Audio Watermark Remo…](latentattack-a-black-box-framework-for-audio-watermark-remov-2612-40493/) | **6.8** | #音频水印 |
| 5. | [Pretraining Objective, Not Input Representation, Shapes Item…](pretraining-objective-not-input-representation-shapes-item-l-2612-40546/) | **6.8** | #语音识别 |
| 6. | [Detecting Alzheimer's Disease from Speech with Whisper: Dual…](detecting-alzheimer-s-disease-from-speech-with-whisper-dual--2612-40611/) | **6.8** | #阿尔茨海默病检测 |
| 7. | [RoboHEARD: An Audio-Visual Dataset for Multi-Speaker Speech …](roboheard-an-audio-visual-dataset-for-multi-speaker-speech-r-2612-40614/) | **6.8** | #语音识别 |
| 8. | [ACE Music v1 Flash: Loop Is All You Need for SOTA Music Gene…](ace-music-v1-flash-loop-is-all-you-need-for-sota-music-gener-2612-40640/) | **6.8** | #音乐生成 |
| 9. | [Shared State Hierarchical Hidden Markov Mixtures for Cluster…](shared-state-hierarchical-hidden-markov-mixtures-for-cluster-2612-40024/) | **5.8** | #音频聚类 |
| 10. | [Modeling Emotion in German Ordinary Speech](modeling-emotion-in-german-ordinary-speech-2612-40726/) | **5.8** | #情感识别 |

## 📋 论文卡片速览

<div class="paper-card">
<div class="card-rank">🥇</div>
<div class="card-body">
<a class="card-title" href="speechreader-text-llms-understand-edit-and-generate-speech-w-2612-39974/">SpeechReader: Text LLMs Understand, Edit, and Generate Speech without Ever Hearing It</a>
<div class="card-meta">
<span class="card-score">8.2</span>
<span class="tag-pill">#音频生成</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">用纯文本SpectroText表示语音，使冻结文本LLM无需听音频即可理解、编辑与生成语音。</div>
<div class="card-action">
<a href="speechreader-text-llms-understand-edit-and-generate-speech-w-2612-39974/">详情 →</a> · <a href="https://arxiv.org/abs/2612.39974" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥈</div>
<div class="card-body">
<a class="card-title" href="from-zero-shot-to-fine-tuned-speech-in-noise-intelligibility-2612-40385/">From Zero-Shot to Fine-Tuned: Speech-in-Noise Intelligibility Benefits Across Open-Source Voice-Cloning Systems</a> <span class="focus-mark">🎯</span>
<div class="card-meta">
<span class="card-score">7.8</span>
<span class="tag-pill">#语音合成</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">比较四个开源语音克隆系统在噪声下的可懂度收益，发现零样本克隆普遍优于原声，微调效果因预训练规模而异。</div>
<div class="card-action">
<a href="from-zero-shot-to-fine-tuned-speech-in-noise-intelligibility-2612-40385/">详情 →</a> · <a href="https://arxiv.org/abs/2612.40385" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥉</div>
<div class="card-body">
<a class="card-title" href="aac-bench-benchmarking-audio-as-context-for-proactive-voice--2612-40235/">AAC-BENCH: Benchmarking Audio as Context for Proactive Voice Agents</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音频理解</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">提出 AAC-Bench，评测 LALM 能否把环境音频当作上下文来调整行为，而非仅作识别对象。</div>
<div class="card-action">
<a href="aac-bench-benchmarking-audio-as-context-for-proactive-voice--2612-40235/">详情 →</a> · <a href="https://arxiv.org/abs/2612.40235" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">4.</div>
<div class="card-body">
<a class="card-title" href="latentattack-a-black-box-framework-for-audio-watermark-remov-2612-40493/">LatentAttack: A Black-Box Framework for Audio Watermark Removal in Neural Codec Latent Spaces</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音频水印</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">提出 LatentAttack，在神经音频编解码器潜空间预测并减去水印残差，黑盒移除七种 SOTA 语音水印。</div>
<div class="card-action">
<a href="latentattack-a-black-box-framework-for-audio-watermark-remov-2612-40493/">详情 →</a> · <a href="https://arxiv.org/abs/2612.40493" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">5.</div>
<div class="card-body">
<a class="card-title" href="pretraining-objective-not-input-representation-shapes-item-l-2612-40546/">Pretraining Objective, Not Input Representation, Shapes Item-Level Severity Classification of Korean Articulation Disorders from Few Speakers</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">固定数据与分类器，仅换输入表征，发现预训练目标而非表征决定韩语构音障碍条目级严重度分类性能。</div>
<div class="card-action">
<a href="pretraining-objective-not-input-representation-shapes-item-l-2612-40546/">详情 →</a> · <a href="https://arxiv.org/abs/2612.40546" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">6.</div>
<div class="card-body">
<a class="card-title" href="detecting-alzheimer-s-disease-from-speech-with-whisper-dual--2612-40611/">Detecting Alzheimer's Disease from Speech with Whisper: Dual Acoustic-Linguistic Analysis and Contextual Coherence via Full-Transcript Prompting</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#阿尔茨海默病检测</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">用 Whisper 双模态特征与全文提示策略做阿尔茨海默病语音检测，ADReSSo 达 85.92% 准确率。</div>
<div class="card-action">
<a href="detecting-alzheimer-s-disease-from-speech-with-whisper-dual--2612-40611/">详情 →</a> · <a href="https://arxiv.org/abs/2612.40611" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">7.</div>
<div class="card-body">
<a class="card-title" href="roboheard-an-audio-visual-dataset-for-multi-speaker-speech-r-2612-40614/">RoboHEARD: An Audio-Visual Dataset for Multi-Speaker Speech Recognition in Real-World Human-Robot Interaction</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">发布RoboHEARD：真实服务机器人场景下62.75小时多说话人音视频中文语音识别数据集，含说话人身份与时间戳。</div>
<div class="card-action">
<a href="roboheard-an-audio-visual-dataset-for-multi-speaker-speech-r-2612-40614/">详情 →</a> · <a href="https://arxiv.org/abs/2612.40614" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">8.</div>
<div class="card-body">
<a class="card-title" href="ace-music-v1-flash-loop-is-all-you-need-for-sota-music-gener-2612-40640/">ACE Music v1 Flash: Loop Is All You Need for SOTA Music Generation</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音乐生成</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">提出循环Transformer文本到歌曲模型，1.95B参数实现32层深度，并支持流式音频输出。</div>
<div class="card-action">
<a href="ace-music-v1-flash-loop-is-all-you-need-for-sota-music-gener-2612-40640/">详情 →</a> · <a href="https://arxiv.org/abs/2612.40640" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">9.</div>
<div class="card-body">
<a class="card-title" href="shared-state-hierarchical-hidden-markov-mixtures-for-cluster-2612-40024/">Shared State Hierarchical Hidden Markov Mixtures for Clustering Full Opera Audio Data</a>
<div class="card-meta">
<span class="card-score">5.8</span>
<span class="tag-pill">#音频聚类</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">提出共享状态三层层次隐马尔可夫混合模型，对整部歌剧音频做层次聚类，并用结构化变分推断高效拟合。</div>
<div class="card-action">
<a href="shared-state-hierarchical-hidden-markov-mixtures-for-cluster-2612-40024/">详情 →</a> · <a href="https://arxiv.org/abs/2612.40024" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">10.</div>
<div class="card-body">
<a class="card-title" href="modeling-emotion-in-german-ordinary-speech-2612-40726/">Modeling Emotion in German Ordinary Speech</a>
<div class="card-meta">
<span class="card-score">5.8</span>
<span class="tag-pill">#情感识别</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">用声学与语言模型在德语自然语音七类任务上输出概率化情感画像，发现模态影响远大于任务。</div>
<div class="card-action">
<a href="modeling-emotion-in-german-ordinary-speech-2612-40726/">详情 →</a> · <a href="https://arxiv.org/abs/2612.40726" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
