---
title: "语音/音频论文速递 2026-12-23"
date: 2026-12-23T09:00:00+08:00
draft: false
categories: ["每日速递"]
tags: []
summary: "今日 10 篇 · 重点领域 2 篇 · 最高分 8.8（#语音增强）"
ShowToc: false
---

<div class="daily-stats">
<div class="stat-card"><div class="stat-num">10</div><div class="stat-label">分析论文</div></div>
<div class="stat-card stat-focus"><div class="stat-num">2</div><div class="stat-label">重点领域</div></div>
<div class="stat-card stat-top"><div class="stat-num">8.8</div><div class="stat-label">最高分</div></div>
</div>

## ⚡ 今日方向分布

| 方向 | 数量 | 分布 |
| --- | --- | --- |
| #语音增强 | 2篇 | `██████████` |
| #音频编码 | 1篇 | `█████` |
| #音乐生成 | 1篇 | `█████` |
| #语音伪造检测 | 1篇 | `█████` |
| #音频生成 | 1篇 | `█████` |
| #语音识别 | 1篇 | `█████` |
| #语音数据集 | 1篇 | `█████` |
| #语音理解 | 1篇 | `█████` |

## 🎯 本站重点领域

> 语音增强 · 目标说话人提取 · 语音分离 · 双耳音频 · 乐器分离

### #语音增强

<div class="paper-card paper-card-focus">
<div class="card-rank">⭐</div>
<div class="card-body">
<a class="card-title" href="anyenhance2-controlling-generative-freedom-for-faithful-and--2612-37562/">AnyEnhance2: Controlling Generative Freedom for Faithful and Universal Audio Restoration</a>
<div class="card-meta">
<span class="card-score">8.8</span>
<span class="tag-pill">#语音增强</span>
</div>
<div class="card-tldr">提出 AnyEnhance2，用 Headroom-Anchored RL 与 Condition-Swap Guidance 控制生成自由度，实现语音、歌声、音乐的通用音频修复。</div>
</div></div>
<div class="paper-card paper-card-focus">
<div class="card-rank">⭐</div>
<div class="card-body">
<a class="card-title" href="leveraging-anonymized-domain-specific-data-to-improve-denois-2612-37452/">Leveraging Anonymized Domain Specific Data To Improve Denoising in Spontaneous Speech</a>
<div class="card-meta">
<span class="card-score">7.0</span>
<span class="tag-pill">#语音增强</span>
</div>
<div class="card-tldr">利用匿名用户采集的领域特定数据微调现有语音降噪模型，缓解自发语音中笑声、喊叫被误删的问题。</div>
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
| 🥇 | [AnyEnhance2: Controlling Generative Freedom for Faithful and…](anyenhance2-controlling-generative-freedom-for-faithful-and--2612-37562/) 🎯 | **8.8** | #语音增强 |
| 🥈 | [Leveraging Anonymized Domain Specific Data To Improve Denois…](leveraging-anonymized-domain-specific-data-to-improve-denois-2612-37452/) 🎯 | **7.0** | #语音增强 |
| 🥉 | [Baseline Systems for the Second Low-Resource Audio Codec Cha…](baseline-systems-for-the-second-low-resource-audio-codec-cha-2612-35814/) | **6.8** | #音频编码 |
| 4. | [MusicMorpher: Music Morphing via Style Tokens](musicmorpher-music-morphing-via-style-tokens-2612-35949/) | **6.8** | #音乐生成 |
| 5. | [One Free Knob: Sampling Temperature as an Untested Axis in S…](one-free-knob-sampling-temperature-as-an-untested-axis-in-sp-2612-35993/) | **6.8** | #语音伪造检测 |
| 6. | [Sound Follows Contact: Streaming Audio-Visual Generation wit…](sound-follows-contact-streaming-audio-visual-generation-with-2612-36346/) | **6.8** | #音频生成 |
| 7. | [ThinkVoice-Santral: A Turkish Call Center ASR Evaluation Set](thinkvoice-santral-a-turkish-call-center-asr-evaluation-set-2612-36347/) | **6.8** | #语音识别 |
| 8. | [CROWS: A Multilingual Speech Corpus and a Curation Framework…](crows-a-multilingual-speech-corpus-and-a-curation-framework--2612-36307/) | **6.0** | #语音数据集 |
| 9. | [SpeechDecisionBench: Evaluating Structured Decisions from Sp…](speechdecisionbench-evaluating-structured-decisions-from-spe-2612-36113/) | **5.8** | #语音理解 |
| 10. | [CK-Red: Red-Teaming Voice Agents with Spoken Multi-Turn Atta…](ck-red-red-teaming-voice-agents-with-spoken-multi-turn-attac-2612-36128/) | **5.8** | #语音安全 |

## 📋 论文卡片速览

<div class="paper-card">
<div class="card-rank">🥇</div>
<div class="card-body">
<a class="card-title" href="anyenhance2-controlling-generative-freedom-for-faithful-and--2612-37562/">AnyEnhance2: Controlling Generative Freedom for Faithful and Universal Audio Restoration</a> <span class="focus-mark">🎯</span>
<div class="card-meta">
<span class="card-score">8.8</span>
<span class="tag-pill">#语音增强</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">提出 AnyEnhance2，用 Headroom-Anchored RL 与 Condition-Swap Guidance 控制生成自由度，实现语音、歌声、音乐的通用音频修复。</div>
<div class="card-action">
<a href="anyenhance2-controlling-generative-freedom-for-faithful-and--2612-37562/">详情 →</a> · <a href="https://arxiv.org/abs/2612.37562" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥈</div>
<div class="card-body">
<a class="card-title" href="leveraging-anonymized-domain-specific-data-to-improve-denois-2612-37452/">Leveraging Anonymized Domain Specific Data To Improve Denoising in Spontaneous Speech</a> <span class="focus-mark">🎯</span>
<div class="card-meta">
<span class="card-score">7.0</span>
<span class="tag-pill">#语音增强</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">利用匿名用户采集的领域特定数据微调现有语音降噪模型，缓解自发语音中笑声、喊叫被误删的问题。</div>
<div class="card-action">
<a href="leveraging-anonymized-domain-specific-data-to-improve-denois-2612-37452/">详情 →</a> · <a href="https://arxiv.org/abs/2612.37452" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥉</div>
<div class="card-body">
<a class="card-title" href="baseline-systems-for-the-second-low-resource-audio-codec-cha-2612-35814/">Baseline Systems for the Second Low-Resource Audio Codec Challenge (LRAC 2.0)</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音频编码</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">LRAC 2.0 官方基线：基于 VoCodec 的时频编解码器，加入有界因果自注意力与 24 层 RVQ，并分析码率模式与输入电平影响。</div>
<div class="card-action">
<a href="baseline-systems-for-the-second-low-resource-audio-codec-cha-2612-35814/">详情 →</a> · <a href="https://arxiv.org/abs/2612.35814" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">4.</div>
<div class="card-body">
<a class="card-title" href="musicmorpher-music-morphing-via-style-tokens-2612-35949/">MusicMorpher: Music Morphing via Style Tokens</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音乐生成</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">提出 MusicMorpher，用逐曲风格 token 调制与连续插值实现音乐形态渐变，并做节拍对齐。</div>
<div class="card-action">
<a href="musicmorpher-music-morphing-via-style-tokens-2612-35949/">详情 →</a> · <a href="https://arxiv.org/abs/2612.35949" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">5.</div>
<div class="card-body">
<a class="card-title" href="one-free-knob-sampling-temperature-as-an-untested-axis-in-sp-2612-35993/">One Free Knob: Sampling Temperature as an Untested Axis in Speech Deepfake Detection</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#语音伪造检测</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">构建GenVariSpoof数据集，系统考察TTS采样温度对深度伪造检测器EER的影响，揭示低温伪造可致检测器失效。</div>
<div class="card-action">
<a href="one-free-knob-sampling-temperature-as-an-untested-axis-in-sp-2612-35993/">详情 →</a> · <a href="https://arxiv.org/abs/2612.35993" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">6.</div>
<div class="card-body">
<a class="card-title" href="sound-follows-contact-streaming-audio-visual-generation-with-2612-36346/">Sound Follows Contact: Streaming Audio-Visual Generation with Contact-Aware State Grounding</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音频生成</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">提出Tora-live，用接触感知混合状态约束流式音视频生成，缓解长时程接触相位漂移。</div>
<div class="card-action">
<a href="sound-follows-contact-streaming-audio-visual-generation-with-2612-36346/">详情 →</a> · <a href="https://arxiv.org/abs/2612.36346" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">7.</div>
<div class="card-body">
<a class="card-title" href="thinkvoice-santral-a-turkish-call-center-asr-evaluation-set-2612-36347/">ThinkVoice-Santral: A Turkish Call Center ASR Evaluation Set</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">发布土耳其语呼叫中心ASR评测集，含2.45小时人工校验语音，揭示噪声与口语条件下错误率显著上升。</div>
<div class="card-action">
<a href="thinkvoice-santral-a-turkish-call-center-asr-evaluation-set-2612-36347/">详情 →</a> · <a href="https://arxiv.org/abs/2612.36347" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">8.</div>
<div class="card-body">
<a class="card-title" href="crows-a-multilingual-speech-corpus-and-a-curation-framework--2612-36307/">CROWS: A Multilingual Speech Corpus and a Curation Framework for Adversarially Incentivized Crowdsourcing</a>
<div class="card-meta">
<span class="card-score">6.0</span>
<span class="tag-pill">#语音数据集</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">发布16语种、约821k条（8k小时）众包语音数据集CROWS，并提出奖励激励下的数据审核与筛选框架。</div>
<div class="card-action">
<a href="crows-a-multilingual-speech-corpus-and-a-curation-framework--2612-36307/">详情 →</a> · <a href="https://arxiv.org/abs/2612.36307" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">9.</div>
<div class="card-body">
<a class="card-title" href="speechdecisionbench-evaluating-structured-decisions-from-spe-2612-36113/">SpeechDecisionBench: Evaluating Structured Decisions from Speech</a>
<div class="card-meta">
<span class="card-score">5.8</span>
<span class="tag-pill">#语音理解</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">提出全合成语音到决策基准，用配置化生成与难度硬化评估音频语言模型的二元、多选与序数决策能力。</div>
<div class="card-action">
<a href="speechdecisionbench-evaluating-structured-decisions-from-spe-2612-36113/">详情 →</a> · <a href="https://arxiv.org/abs/2612.36113" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">10.</div>
<div class="card-body">
<a class="card-title" href="ck-red-red-teaming-voice-agents-with-spoken-multi-turn-attac-2612-36128/">CK-Red: Red-Teaming Voice Agents with Spoken Multi-Turn Attacks</a>
<div class="card-meta">
<span class="card-score">5.8</span>
<span class="tag-pill">#语音安全</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">用多轮语音红队攻击测试12个语音智能体，发现数据泄露是最常见失效模式。</div>
<div class="card-action">
<a href="ck-red-red-teaming-voice-agents-with-spoken-multi-turn-attac-2612-36128/">详情 →</a> · <a href="https://arxiv.org/abs/2612.36128" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
