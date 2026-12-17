---
title: "语音/音频论文速递 2026-12-17"
date: 2026-12-17T09:00:00+08:00
draft: false
categories: ["每日速递"]
tags: []
summary: "今日 10 篇 · 重点领域 1 篇 · 最高分 8.8（#乐器分离）"
ShowToc: false
---

<div class="daily-stats">
<div class="stat-card"><div class="stat-num">10</div><div class="stat-label">分析论文</div></div>
<div class="stat-card stat-focus"><div class="stat-num">1</div><div class="stat-label">重点领域</div></div>
<div class="stat-card stat-top"><div class="stat-num">8.8</div><div class="stat-label">最高分</div></div>
</div>

## ⚡ 今日方向分布

| 方向 | 数量 | 分布 |
| --- | --- | --- |
| #音频理解 | 3篇 | `██████████` |
| #语音识别 | 2篇 | `███████` |
| #乐器分离 | 1篇 | `███` |
| #语音伪造检测 | 1篇 | `███` |
| #语音对话 | 1篇 | `███` |
| #说话人日志 | 1篇 | `███` |
| #音频驱动数字人 | 1篇 | `███` |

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

<div class="paper-card paper-card-focus">
<div class="card-rank">⭐</div>
<div class="card-body">
<a class="card-title" href="deformer-latent-based-music-source-separation-beyond-four-st-2612-27220/">DeFormer: Latent-Based Music Source Separation Beyond Four Stems</a>
<div class="card-meta">
<span class="card-score">8.8</span>
<span class="tag-pill">#乐器分离</span>
</div>
<div class="card-tldr">DeFormer 将音乐源分离从 4 轨扩展到 12 个乐器组，用跨源交互架构与稀疏监督训练配方，在留出集上取得 6.59 dB 平均 cSDR。</div>
</div></div>

## 📊 完整排行榜

| 排名 | 论文 | 评分 | 主任务 |
| --- | --- | --- | --- |
| 🥇 | [DeFormer: Latent-Based Music Source Separation Beyond Four S…](deformer-latent-based-music-source-separation-beyond-four-st-2612-27220/) 🎯 | **8.8** | #乐器分离 |
| 🥈 | [Hearing Notes, Missing Melodies: Why Frontier Audio Models N…](hearing-notes-missing-melodies-why-frontier-audio-models-nee-2612-25128/) | **7.8** | #音频理解 |
| 🥉 | [Deepfake Speech Detection in German: The Effects of Bona Fid…](deepfake-speech-detection-in-german-the-effects-of-bona-fide-2612-25574/) | **6.8** | #语音伪造检测 |
| 4. | [Internalizing the Unspoken: Test-Time Self-Distillation for …](internalizing-the-unspoken-test-time-self-distillation-for-i-2612-25816/) | **6.8** | #语音对话 |
| 5. | [How Synthetic Sounds Steer Chain-of-Thought in Large Audio-L…](how-synthetic-sounds-steer-chain-of-thought-in-large-audio-l-2612-25904/) | **6.8** | #音频理解 |
| 6. | [Structured Cross-Modal Bottleneck for Robust Active Speaker …](structured-cross-modal-bottleneck-for-robust-active-speaker--2612-26002/) | **6.8** | #说话人日志 |
| 7. | [SyDH: An Audiovisual Speech Corpus of Audio-Driven Digital H…](sydh-an-audiovisual-speech-corpus-of-audio-driven-digital-hu-2612-26353/) | **6.0** | #音频驱动数字人 |
| 8. | [Better Selection, Worse Recognition? Joint Relative and Abso…](better-selection-worse-recognition-joint-relative-and-absolu-2612-26096/) | **5.8** | #语音识别 |
| 9. | [One Gate, Two Channels: Separating Prefix Support from Word …](one-gate-two-channels-separating-prefix-support-from-word-re-2612-26099/) | **5.8** | #语音识别 |
| 10. | [AcousticCompass: Matched Representations Reveal Gain Directi…](acousticcompass-matched-representations-reveal-gain-directio-2612-26262/) | **5.8** | #音频理解 |

## 📋 论文卡片速览

<div class="paper-card">
<div class="card-rank">🥇</div>
<div class="card-body">
<a class="card-title" href="deformer-latent-based-music-source-separation-beyond-four-st-2612-27220/">DeFormer: Latent-Based Music Source Separation Beyond Four Stems</a> <span class="focus-mark">🎯</span>
<div class="card-meta">
<span class="card-score">8.8</span>
<span class="tag-pill">#乐器分离</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">DeFormer 将音乐源分离从 4 轨扩展到 12 个乐器组，用跨源交互架构与稀疏监督训练配方，在留出集上取得 6.59 dB 平均 cSDR。</div>
<div class="card-action">
<a href="deformer-latent-based-music-source-separation-beyond-four-st-2612-27220/">详情 →</a> · <a href="https://arxiv.org/abs/2612.27220" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥈</div>
<div class="card-body">
<a class="card-title" href="hearing-notes-missing-melodies-why-frontier-audio-models-nee-2612-25128/">Hearing Notes, Missing Melodies: Why Frontier Audio Models Need Relational Pitch Geometry</a>
<div class="card-meta">
<span class="card-score">7.8</span>
<span class="tag-pill">#音频理解</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">提出 Pitch-RoPE 侧流，用对数频率旋转位置编码与三阶色度双谱，让音频语言模型获得移调不变与和弦区分能力。</div>
<div class="card-action">
<a href="hearing-notes-missing-melodies-why-frontier-audio-models-nee-2612-25128/">详情 →</a> · <a href="https://arxiv.org/abs/2612.25128" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥉</div>
<div class="card-body">
<a class="card-title" href="deepfake-speech-detection-in-german-the-effects-of-bona-fide-2612-25574/">Deepfake Speech Detection in German: The Effects of Bona Fide Speech Sources and Synthesis Methods</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#语音伪造检测</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">系统比较德语深度伪造语音检测基准中真实语音来源与合成方法差异，提出基于WavLM-Large的检测器并给出泛化训练与阈值选择建议。</div>
<div class="card-action">
<a href="deepfake-speech-detection-in-german-the-effects-of-bona-fide-2612-25574/">详情 →</a> · <a href="https://arxiv.org/abs/2612.25574" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">4.</div>
<div class="card-body">
<a class="card-title" href="internalizing-the-unspoken-test-time-self-distillation-for-i-2612-25816/">Internalizing the Unspoken: Test-Time Self-Distillation for Implicit Response Control in Speech Language Models</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#语音对话</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">提出 SOFT，用测试时自蒸馏把长对话中的隐式状态压缩进少量 fast weights，实现情感、韵律与长程偏好控制。</div>
<div class="card-action">
<a href="internalizing-the-unspoken-test-time-self-distillation-for-i-2612-25816/">详情 →</a> · <a href="https://arxiv.org/abs/2612.25816" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">5.</div>
<div class="card-body">
<a class="card-title" href="how-synthetic-sounds-steer-chain-of-thought-in-large-audio-l-2612-25904/">How Synthetic Sounds Steer Chain-of-Thought in Large Audio-Language Models</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音频理解</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">合成非语音音频可诱导大音频语言模型生成思维链并提升准确率，机制与文本CoT指令共享隐状态方向。</div>
<div class="card-action">
<a href="how-synthetic-sounds-steer-chain-of-thought-in-large-audio-l-2612-25904/">详情 →</a> · <a href="https://arxiv.org/abs/2612.25904" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">6.</div>
<div class="card-body">
<a class="card-title" href="structured-cross-modal-bottleneck-for-robust-active-speaker--2612-26002/">Structured Cross-Modal Bottleneck for Robust Active Speaker Detection</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#说话人日志</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">用信息瓶颈将视觉表征解耦为说话人相关与无关分量，抑制唇部捷径，提升遮挡场景下的主动说话人检测鲁棒性。</div>
<div class="card-action">
<a href="structured-cross-modal-bottleneck-for-robust-active-speaker--2612-26002/">详情 →</a> · <a href="https://arxiv.org/abs/2612.26002" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">7.</div>
<div class="card-body">
<a class="card-title" href="sydh-an-audiovisual-speech-corpus-of-audio-driven-digital-hu-2612-26353/">SyDH: An Audiovisual Speech Corpus of Audio-Driven Digital Humans</a>
<div class="card-meta">
<span class="card-score">6.0</span>
<span class="tag-pill">#音频驱动数字人</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">发布 SyDH 语料库：12 个音频驱动数字人、27,200 段视频（22.6 小时），并验证噪声下视听语音识别增益。</div>
<div class="card-action">
<a href="sydh-an-audiovisual-speech-corpus-of-audio-driven-digital-hu-2612-26353/">详情 →</a> · <a href="https://arxiv.org/abs/2612.26353" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">8.</div>
<div class="card-body">
<a class="card-title" href="better-selection-worse-recognition-joint-relative-and-absolu-2612-26096/">Better Selection, Worse Recognition? Joint Relative and Absolute Supervision for N-Best ASR Distillation</a>
<div class="card-meta">
<span class="card-score">5.8</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">分析N-best列表KL蒸馏提升重排序却恶化自由解码的现象，提出联合相对与绝对监督缓解严重删除错误。</div>
<div class="card-action">
<a href="better-selection-worse-recognition-joint-relative-and-absolu-2612-26096/">详情 →</a> · <a href="https://arxiv.org/abs/2612.26096" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">9.</div>
<div class="card-body">
<a class="card-title" href="one-gate-two-channels-separating-prefix-support-from-word-re-2612-26099/">One Gate, Two Channels: Separating Prefix Support from Word Rewards in Acoustic Hotword Filtering</a>
<div class="card-meta">
<span class="card-score">5.8</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">在基于图的束搜索中，将声学热词过滤器的前缀支持与完整词奖励解耦，并验证前缀支持单独即可显著改变转写结果。</div>
<div class="card-action">
<a href="one-gate-two-channels-separating-prefix-support-from-word-re-2612-26099/">详情 →</a> · <a href="https://arxiv.org/abs/2612.26099" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">10.</div>
<div class="card-body">
<a class="card-title" href="acousticcompass-matched-representations-reveal-gain-directio-2612-26262/">AcousticCompass: Matched Representations Reveal Gain Direction in Audio Language Models</a>
<div class="card-meta">
<span class="card-score">5.8</span>
<span class="tag-pill">#音频理解</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">提出 AcousticCompass，用配对录音的差分或有序配对表征探测音频语言模型中的增益方向，探针准确率显著高于单状态探针。</div>
<div class="card-action">
<a href="acousticcompass-matched-representations-reveal-gain-directio-2612-26262/">详情 →</a> · <a href="https://arxiv.org/abs/2612.26262" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
