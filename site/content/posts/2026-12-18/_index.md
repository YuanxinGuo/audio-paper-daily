---
title: "语音/音频论文速递 2026-12-18"
date: 2026-12-18T09:00:00+08:00
draft: false
categories: ["每日速递"]
tags: []
summary: "今日 10 篇 · 重点领域 1 篇 · 最高分 9.2（#乐器分离）"
ShowToc: false
---

<div class="daily-stats">
<div class="stat-card"><div class="stat-num">10</div><div class="stat-label">分析论文</div></div>
<div class="stat-card stat-focus"><div class="stat-num">1</div><div class="stat-label">重点领域</div></div>
<div class="stat-card stat-top"><div class="stat-num">9.2</div><div class="stat-label">最高分</div></div>
</div>

## ⚡ 今日方向分布

| 方向 | 数量 | 分布 |
| --- | --- | --- |
| #音频处理 | 2篇 | `██████████` |
| #乐器分离 | 1篇 | `█████` |
| #音频深度伪造检测 | 1篇 | `█████` |
| #语音识别 | 1篇 | `█████` |
| #语音转换 | 1篇 | `█████` |
| #音频生成 | 1篇 | `█████` |
| #音乐转录 | 1篇 | `█████` |
| #音频理解 | 1篇 | `█████` |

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
<a class="card-title" href="stem-fission-source-separation-using-pre-learned-embeddings-2612-27694/">Stem Fission: Source Separation Using Pre-learned Embeddings</a>
<div class="card-meta">
<span class="card-score">9.2</span>
<span class="tag-pill">#乐器分离</span>
</div>
<div class="card-tldr">用自监督音乐基础模型 PupuM2D 的预学嵌入条件化分离器，在 MUSDB18-HQ 四轨上取得 14.97 dB 平均 cSDR 新 SOTA。</div>
</div></div>

## 📊 完整排行榜

| 排名 | 论文 | 评分 | 主任务 |
| --- | --- | --- | --- |
| 🥇 | [Stem Fission: Source Separation Using Pre-learned Embeddings](stem-fission-source-separation-using-pre-learned-embeddings-2612-27694/) 🎯 | **9.2** | #乐器分离 |
| 🥈 | [Ungrounded Spans and Unverified Claims: Auditing and Alignin…](ungrounded-spans-and-unverified-claims-auditing-and-aligning-2612-28147/) | **7.8** | #音频深度伪造检测 |
| 🥉 | [Streaming Contextual Biasing for On-Device Speech LLMs](streaming-contextual-biasing-for-on-device-speech-llms-2612-27663/) | **7.2** | #语音识别 |
| 4. | [Gemjev-EG2: Extensible Single-Pass Audio Decisions with Type…](gemjev-eg2-extensible-single-pass-audio-decisions-with-typed-2612-27526/) | **6.8** | #音频处理 |
| 5. | [Blind audio effects estimation with parameter-domain flow ma…](blind-audio-effects-estimation-with-parameter-domain-flow-ma-2612-27650/) | **6.8** | #音频处理 |
| 6. | [Improving Model Expressivity and Speaker Matching in Low-Lat…](improving-model-expressivity-and-speaker-matching-in-low-lat-2612-28111/) | **6.8** | #语音转换 |
| 7. | [Audio-NSP: Data-Centric Semi-Autoregressive Generation for L…](audio-nsp-data-centric-semi-autoregressive-generation-for-la-2612-28142/) | **6.8** | #音频生成 |
| 8. | [Complete audio-to-lead-sheet transcription using modular and…](complete-audio-to-lead-sheet-transcription-using-modular-and-2612-28192/) | **6.8** | #音乐转录 |
| 9. | [DECIDE Benchmark: Decision Evaluation in Calls](decide-benchmark-decision-evaluation-in-calls-2612-28106/) | **5.8** | #音频理解 |
| 10. | [A Comparative Study of Geminate Duration in Arabic: Mandarin…](a-comparative-study-of-geminate-duration-in-arabic-mandarin--2612-28169/) | **3.5** | #语音学 |

## 📋 论文卡片速览

<div class="paper-card">
<div class="card-rank">🥇</div>
<div class="card-body">
<a class="card-title" href="stem-fission-source-separation-using-pre-learned-embeddings-2612-27694/">Stem Fission: Source Separation Using Pre-learned Embeddings</a> <span class="focus-mark">🎯</span>
<div class="card-meta">
<span class="card-score">9.2</span>
<span class="tag-pill">#乐器分离</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">用自监督音乐基础模型 PupuM2D 的预学嵌入条件化分离器，在 MUSDB18-HQ 四轨上取得 14.97 dB 平均 cSDR 新 SOTA。</div>
<div class="card-action">
<a href="stem-fission-source-separation-using-pre-learned-embeddings-2612-27694/">详情 →</a> · <a href="https://arxiv.org/abs/2612.27694" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥈</div>
<div class="card-body">
<a class="card-title" href="ungrounded-spans-and-unverified-claims-auditing-and-aligning-2612-28147/">Ungrounded Spans and Unverified Claims: Auditing and Aligning Explain-then-Decide Models for Partial Audio Deepfake Detection</a>
<div class="card-meta">
<span class="card-score">7.8</span>
<span class="tag-pill">#音频深度伪造检测</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">审计解释-决策式音频语言模型的部分伪造检测，发现时间戳不可靠，并用GRPO与反事实监督对齐定位与验证。</div>
<div class="card-action">
<a href="ungrounded-spans-and-unverified-claims-auditing-and-aligning-2612-28147/">详情 →</a> · <a href="https://arxiv.org/abs/2612.28147" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥉</div>
<div class="card-body">
<a class="card-title" href="streaming-contextual-biasing-for-on-device-speech-llms-2612-27663/">Streaming Contextual Biasing for On-Device Speech LLMs</a>
<div class="card-meta">
<span class="card-score">7.2</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">前25%</span>
</div>
<div class="card-tldr">面向可穿戴端侧的小型流式语音LLM，用偏置SFT+RL与top-k检索实现千条列表上下文偏置，WER相对降10%。</div>
<div class="card-action">
<a href="streaming-contextual-biasing-for-on-device-speech-llms-2612-27663/">详情 →</a> · <a href="https://arxiv.org/abs/2612.27663" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">4.</div>
<div class="card-body">
<a class="card-title" href="gemjev-eg2-extensible-single-pass-audio-decisions-with-typed-2612-27526/">Gemjev-EG2: Extensible Single-Pass Audio Decisions with Typed Decision Tokens on EmbeddingGemma 2</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音频处理</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">Gemjev-EG2 用带类型决策 token 与决策掩码，在 EmbeddingGemma 2 单次前向中并行输出 17 项音频决策，并证明可扩展性。</div>
<div class="card-action">
<a href="gemjev-eg2-extensible-single-pass-audio-decisions-with-typed-2612-27526/">详情 →</a> · <a href="https://arxiv.org/abs/2612.27526" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">5.</div>
<div class="card-body">
<a class="card-title" href="blind-audio-effects-estimation-with-parameter-domain-flow-ma-2612-27650/">Blind audio effects estimation with parameter-domain flow matching</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音频处理</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">用置换等变流匹配在参数域盲估计音频效果链，无需干声参考，优于回归与推理时优化基线。</div>
<div class="card-action">
<a href="blind-audio-effects-estimation-with-parameter-domain-flow-ma-2612-27650/">详情 →</a> · <a href="https://arxiv.org/abs/2612.27650" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">6.</div>
<div class="card-body">
<a class="card-title" href="improving-model-expressivity-and-speaker-matching-in-low-lat-2612-28111/">Improving Model Expressivity and Speaker Matching in Low-Latency Voice Conversion</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#语音转换</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">提出低延迟实时语音转换框架，通过激励信号补回韵律、融合互补说话人信息并做信息扰动解耦，提升零样本说话人相似度。</div>
<div class="card-action">
<a href="improving-model-expressivity-and-speaker-matching-in-low-lat-2612-28111/">详情 →</a> · <a href="https://arxiv.org/abs/2612.28111" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">7.</div>
<div class="card-body">
<a class="card-title" href="audio-nsp-data-centric-semi-autoregressive-generation-for-la-2612-28142/">Audio-NSP: Data-Centric Semi-Autoregressive Generation for Large Audio-Language Models</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音频生成</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">Audio-NSP 通过数据重构与模态感知动态截断，在预训练 LALM 上实现半自回归并行解码，最高 3.42 倍加速。</div>
<div class="card-action">
<a href="audio-nsp-data-centric-semi-autoregressive-generation-for-la-2612-28142/">详情 →</a> · <a href="https://arxiv.org/abs/2612.28142" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">8.</div>
<div class="card-body">
<a class="card-title" href="complete-audio-to-lead-sheet-transcription-using-modular-and-2612-28192/">Complete audio-to-lead-sheet transcription using modular and end-to-end approaches on the new SheetSage-A2LS dataset</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音乐转录</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">提出音频到完整简谱（旋律、和弦、歌词）的A2LS任务，发布5919段数据集，并对比模块化与端到端两种方案。</div>
<div class="card-action">
<a href="complete-audio-to-lead-sheet-transcription-using-modular-and-2612-28192/">详情 →</a> · <a href="https://arxiv.org/abs/2612.28192" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">9.</div>
<div class="card-body">
<a class="card-title" href="decide-benchmark-decision-evaluation-in-calls-2612-28106/">DECIDE Benchmark: Decision Evaluation in Calls</a>
<div class="card-meta">
<span class="card-score">5.8</span>
<span class="tag-pill">#音频理解</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">提出 DECIDE 基准，用 570 段真实 AI-人类通话录音构建 4867 道音频决策题，评测音频决策模型。</div>
<div class="card-action">
<a href="decide-benchmark-decision-evaluation-in-calls-2612-28106/">详情 →</a> · <a href="https://arxiv.org/abs/2612.28106" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">10.</div>
<div class="card-body">
<a class="card-title" href="a-comparative-study-of-geminate-duration-in-arabic-mandarin--2612-28169/">A Comparative Study of Geminate Duration in Arabic: Mandarin Speakers' Production Patterns</a>
<div class="card-meta">
<span class="card-score">3.5</span>
<span class="tag-pill">#语音学</span>
<span class="card-tier">后50%</span>
</div>
<div class="card-tldr">比较汉语母语者与阿拉伯语母语者在阿拉伯语辅音长短（geminate）时长上的产出差异，发现汉语者未复现母语者的时长模式。</div>
<div class="card-action">
<a href="a-comparative-study-of-geminate-duration-in-arabic-mandarin--2612-28169/">详情 →</a> · <a href="https://arxiv.org/abs/2612.28169" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
