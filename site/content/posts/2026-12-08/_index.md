---
title: "语音/音频论文速递 2026-12-08"
date: 2026-12-08T09:00:00+08:00
draft: false
categories: ["每日速递"]
tags: []
summary: "今日 10 篇 · 重点领域 2 篇 · 最高分 8.2（#双耳音频）"
ShowToc: false
---

<div class="daily-stats">
<div class="stat-card"><div class="stat-num">10</div><div class="stat-label">分析论文</div></div>
<div class="stat-card stat-focus"><div class="stat-num">2</div><div class="stat-label">重点领域</div></div>
<div class="stat-card stat-top"><div class="stat-num">8.2</div><div class="stat-label">最高分</div></div>
</div>

## ⚡ 今日方向分布

| 方向 | 数量 | 分布 |
| --- | --- | --- |
| #语音识别 | 3篇 | `██████████` |
| #双耳音频 | 1篇 | `███` |
| #音频生成 | 1篇 | `███` |
| #语音增强 | 1篇 | `███` |
| #音乐生成 | 1篇 | `███` |
| #音频取证 | 1篇 | `███` |
| #音频对抗攻击 | 1篇 | `███` |
| #语音韵律分析 | 1篇 | `███` |

## 🎯 本站重点领域

> 语音增强 · 目标说话人提取 · 语音分离 · 双耳音频 · 乐器分离

### #语音增强

<div class="paper-card paper-card-focus">
<div class="card-rank">⭐</div>
<div class="card-body">
<a class="card-title" href="omni-h3-av-scaling-universal-audio-video-restoration-to-infi-2612-10365/">Omni-H3-AV: Scaling Universal Audio-Video Restoration to Infinite Horizons</a>
<div class="card-meta">
<span class="card-score">7.0</span>
<span class="tag-pill">#语音增强</span>
</div>
<div class="card-tldr">提出 Omni-H3-AV，用解耦视觉/声学轨迹与门控路由，统一处理现代视频与百年档案影片的音视频修复。</div>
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
<a class="card-title" href="sonatine-spatial-audio-understanding-via-tool-integrated-rea-2612-10637/">SONATINE: Spatial Audio Understanding via Tool-Integrated Reasoning in Audio LLMs</a>
<div class="card-meta">
<span class="card-score">8.2</span>
<span class="tag-pill">#双耳音频</span>
</div>
<div class="card-tldr">将空间测量外化为工具调用，Audio LLM 仅凭单声道与问题自适应选择时间窗，实现 FOA 空间音频理解。</div>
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
| 🥇 | [SONATINE: Spatial Audio Understanding via Tool-Integrated Re…](sonatine-spatial-audio-understanding-via-tool-integrated-rea-2612-10637/) 🎯 | **8.2** | #双耳音频 |
| 🥈 | [One Voice, Unlimited Singing: Zero-Shot Speech-Based Singing…](one-voice-unlimited-singing-zero-shot-speech-based-singing-v-2612-10275/) | **7.2** | #音频生成 |
| 🥉 | [Continual Multilingual Automatic Speech Recognition Expansio…](continual-multilingual-automatic-speech-recognition-expansio-2612-10498/) | **7.2** | #语音识别 |
| 4. | [Omni-H3-AV: Scaling Universal Audio-Video Restoration to Inf…](omni-h3-av-scaling-universal-audio-video-restoration-to-infi-2612-10365/) 🎯 | **7.0** | #语音增强 |
| 5. | [Roger? Probabilistic Certificates for Safety-Critical ATC Sp…](roger-probabilistic-certificates-for-safety-critical-atc-spe-2612-10157/) | **6.8** | #语音识别 |
| 6. | [Plan, Then Dance: Editable Energy Allocation for Music-Drive…](plan-then-dance-editable-energy-allocation-for-music-driven--2612-10289/) | **6.8** | #音乐生成 |
| 7. | [Lightweight Structured Chain-of-Thought Learning for Low-Res…](lightweight-structured-chain-of-thought-learning-for-low-res-2612-10578/) | **6.8** | #语音识别 |
| 8. | [Who Is AI Singing As? Singer-Timbre Misuse Detection in AI M…](who-is-ai-singing-as-singer-timbre-misuse-detection-in-ai-mu-2612-10455/) | **6.5** | #音频取证 |
| 9. | [Cloak: Acoustic Jailbreak Beats Test-Time Defenses in Large …](cloak-acoustic-jailbreak-beats-test-time-defenses-in-large-a-2612-10316/) | **6.0** | #音频对抗攻击 |
| 10. | [Do Vowels Last Longer in Older Speakers? A Cross-Sectional S…](do-vowels-last-longer-in-older-speakers-a-cross-sectional-st-2612-10371/) | **5.5** | #语音韵律分析 |

## 📋 论文卡片速览

<div class="paper-card">
<div class="card-rank">🥇</div>
<div class="card-body">
<a class="card-title" href="sonatine-spatial-audio-understanding-via-tool-integrated-rea-2612-10637/">SONATINE: Spatial Audio Understanding via Tool-Integrated Reasoning in Audio LLMs</a> <span class="focus-mark">🎯</span>
<div class="card-meta">
<span class="card-score">8.2</span>
<span class="tag-pill">#双耳音频</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">将空间测量外化为工具调用，Audio LLM 仅凭单声道与问题自适应选择时间窗，实现 FOA 空间音频理解。</div>
<div class="card-action">
<a href="sonatine-spatial-audio-understanding-via-tool-integrated-rea-2612-10637/">详情 →</a> · <a href="https://arxiv.org/abs/2612.10637" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥈</div>
<div class="card-body">
<a class="card-title" href="one-voice-unlimited-singing-zero-shot-speech-based-singing-v-2612-10275/">One Voice, Unlimited Singing: Zero-Shot Speech-Based Singing Voice Cloning</a>
<div class="card-meta">
<span class="card-score">7.2</span>
<span class="tag-pill">#音频生成</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">提出免训练框架R²Sing，用短语音参考、歌词与风格描述驱动预训练音乐生成模型合成目标音色的歌声。</div>
<div class="card-action">
<a href="one-voice-unlimited-singing-zero-shot-speech-based-singing-v-2612-10275/">详情 →</a> · <a href="https://arxiv.org/abs/2612.10275" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥉</div>
<div class="card-body">
<a class="card-title" href="continual-multilingual-automatic-speech-recognition-expansio-2612-10498/">Continual Multilingual Automatic Speech Recognition Expansion via Identity-Guided Acoustic Modulation</a>
<div class="card-meta">
<span class="card-score">7.2</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">冻结编码器，用双尺度注意力路由做语言识别，并以语言特定声学残差调制缓解编码器-解码器失配，实现持续多语言ASR扩展。</div>
<div class="card-action">
<a href="continual-multilingual-automatic-speech-recognition-expansio-2612-10498/">详情 →</a> · <a href="https://arxiv.org/abs/2612.10498" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">4.</div>
<div class="card-body">
<a class="card-title" href="omni-h3-av-scaling-universal-audio-video-restoration-to-infi-2612-10365/">Omni-H3-AV: Scaling Universal Audio-Video Restoration to Infinite Horizons</a> <span class="focus-mark">🎯</span>
<div class="card-meta">
<span class="card-score">7.0</span>
<span class="tag-pill">#语音增强</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">提出 Omni-H3-AV，用解耦视觉/声学轨迹与门控路由，统一处理现代视频与百年档案影片的音视频修复。</div>
<div class="card-action">
<a href="omni-h3-av-scaling-universal-audio-video-restoration-to-infi-2612-10365/">详情 →</a> · <a href="https://arxiv.org/abs/2612.10365" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">5.</div>
<div class="card-body">
<a class="card-title" href="roger-probabilistic-certificates-for-safety-critical-atc-spe-2612-10157/">Roger? Probabilistic Certificates for Safety-Critical ATC Speech Recognition</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">为每条ATC指令给出分布无关的噪声鲁棒性证书，用1000次噪声采样与精确二项上界量化解码翻转概率。</div>
<div class="card-action">
<a href="roger-probabilistic-certificates-for-safety-critical-atc-spe-2612-10157/">详情 →</a> · <a href="https://arxiv.org/abs/2612.10157" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">6.</div>
<div class="card-body">
<a class="card-title" href="plan-then-dance-editable-energy-allocation-for-music-driven--2612-10289/">Plan, Then Dance: Editable Energy Allocation for Music-Driven Dance Generation</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音乐生成</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">提出EnergyDance，先采样可编辑的能量计划再生成舞蹈动作，使能量分配更接近真实舞蹈且支持用户按身体部位与时间段编辑。</div>
<div class="card-action">
<a href="plan-then-dance-editable-energy-allocation-for-music-driven--2612-10289/">详情 →</a> · <a href="https://arxiv.org/abs/2612.10289" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">7.</div>
<div class="card-body">
<a class="card-title" href="lightweight-structured-chain-of-thought-learning-for-low-res-2612-10578/">Lightweight Structured Chain-of-Thought Learning for Low-Resource Taiwanese Hokkien ASR</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">用确定性规则从转写生成结构化前缀（领域/长度/语码转换），替代LLM生成CoT，微调Qwen3-ASR-0.6B做台湾闽南语ASR，CER 12.48%。</div>
<div class="card-action">
<a href="lightweight-structured-chain-of-thought-learning-for-low-res-2612-10578/">详情 →</a> · <a href="https://arxiv.org/abs/2612.10578" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">8.</div>
<div class="card-body">
<a class="card-title" href="who-is-ai-singing-as-singer-timbre-misuse-detection-in-ai-mu-2612-10455/">Who Is AI Singing As? Singer-Timbre Misuse Detection in AI Music</a>
<div class="card-meta">
<span class="card-score">6.5</span>
<span class="tag-pill">#音频取证</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">研究AI翻唱中歌手音色冒用问题，提出真实-合成歌手验证任务与TIMBRETRACE方法，用混合监督缩小身份鸿沟。</div>
<div class="card-action">
<a href="who-is-ai-singing-as-singer-timbre-misuse-detection-in-ai-mu-2612-10455/">详情 →</a> · <a href="https://arxiv.org/abs/2612.10455" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">9.</div>
<div class="card-body">
<a class="card-title" href="cloak-acoustic-jailbreak-beats-test-time-defenses-in-large-a-2612-10316/">Cloak: Acoustic Jailbreak Beats Test-Time Defenses in Large Audio-Language Models</a>
<div class="card-meta">
<span class="card-score">6.0</span>
<span class="tag-pill">#音频对抗攻击</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">提出行为声学斗篷 Cloak，用目标续写损失与行为损失优化对抗扰动，在四种测试时防御下对三个 LALM 保持较高攻击成功率。</div>
<div class="card-action">
<a href="cloak-acoustic-jailbreak-beats-test-time-defenses-in-large-a-2612-10316/">详情 →</a> · <a href="https://arxiv.org/abs/2612.10316" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">10.</div>
<div class="card-body">
<a class="card-title" href="do-vowels-last-longer-in-older-speakers-a-cross-sectional-st-2612-10371/">Do Vowels Last Longer in Older Speakers? A Cross-Sectional Study Across Languages</a>
<div class="card-meta">
<span class="card-score">5.5</span>
<span class="tag-pill">#语音韵律分析</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">用 Common Voice 五语种数据与 BFA/MFA 强制对齐，比较 20 岁与 50 岁说话人元音时长，跨语言估计 50 岁组元音长 6.36%。</div>
<div class="card-action">
<a href="do-vowels-last-longer-in-older-speakers-a-cross-sectional-st-2612-10371/">详情 →</a> · <a href="https://arxiv.org/abs/2612.10371" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
