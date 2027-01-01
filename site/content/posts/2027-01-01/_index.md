---
title: "语音/音频论文速递 2027-01-01"
date: 2027-01-01T09:00:00+08:00
draft: false
categories: ["每日速递"]
tags: []
summary: "今日 10 篇 · 重点领域 2 篇 · 最高分 7.8（#语音识别）"
ShowToc: false
---

<div class="daily-stats">
<div class="stat-card"><div class="stat-num">10</div><div class="stat-label">分析论文</div></div>
<div class="stat-card stat-focus"><div class="stat-num">2</div><div class="stat-label">重点领域</div></div>
<div class="stat-card stat-top"><div class="stat-num">7.8</div><div class="stat-label">最高分</div></div>
</div>

## ⚡ 今日方向分布

| 方向 | 数量 | 分布 |
| --- | --- | --- |
| #语音识别 | 3篇 | `██████████` |
| #音频处理 | 2篇 | `███████` |
| #音频伪造检测 | 1篇 | `███` |
| #语音分离 | 1篇 | `███` |
| #语音对话系统 | 1篇 | `███` |
| #视频时刻检索 | 1篇 | `███` |
| #异常声音检测 | 1篇 | `███` |

## 🎯 本站重点领域

> 语音增强 · 目标说话人提取 · 语音分离 · 双耳音频 · 乐器分离

### #语音增强

<div class="paper-card paper-card-focus">
<div class="card-rank">⭐</div>
<div class="card-body">
<a class="card-title" href="robust-streaming-asr-with-decoupled-separation-and-recogniti-2612-49410/">Robust Streaming ASR with Decoupled Separation and Recognition</a>
<div class="card-meta">
<span class="card-score">7.8</span>
<span class="tag-pill">#语音识别</span>
</div>
<div class="card-tldr">提出解耦的在线分离前端与仅用干净语音训练的流式ASR后端，在LibriSpeech、CHiME-4、LibriCSS上优于多条件训练基线。</div>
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
<a class="card-title" href="robust-streaming-asr-with-decoupled-separation-and-recogniti-2612-49410/">Robust Streaming ASR with Decoupled Separation and Recognition</a>
<div class="card-meta">
<span class="card-score">7.8</span>
<span class="tag-pill">#语音识别</span>
</div>
<div class="card-tldr">提出解耦的在线分离前端与仅用干净语音训练的流式ASR后端，在LibriSpeech、CHiME-4、LibriCSS上优于多条件训练基线。</div>
</div></div>
<div class="paper-card paper-card-focus">
<div class="card-rank">⭐</div>
<div class="card-body">
<a class="card-title" href="who-gets-to-interrupt-a-measured-latency-diagnostic-study-of-2612-49881/">Who Gets to Interrupt? A Measured-Latency Diagnostic Study of Simulated Audio-Visual Manipulation</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#语音分离</span>
</div>
<div class="card-tldr">在ManiSkill3仿真中把实测GPU推理延迟计入指令可用时间，比较原生音视频策略与模块化语音分离级联在机器人中断任务上的表现。</div>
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
| 🥇 | [Robust Streaming ASR with Decoupled Separation and Recogniti…](robust-streaming-asr-with-decoupled-separation-and-recogniti-2612-49410/) 🎯 | **7.8** | #语音识别 |
| 🥈 | [How Much of the Teacher Survives? Student Capacity and Trans…](how-much-of-the-teacher-survives-student-capacity-and-transf-2612-49651/) | **6.8** | #音频伪造检测 |
| 🥉 | [$μ$Mic: Scalable Distributed Audio Streaming with Concurrent…](mic-scalable-distributed-audio-streaming-with-concurrent-bac-2612-49693/) | **6.8** | #音频处理 |
| 4. | [Who Gets to Interrupt? A Measured-Latency Diagnostic Study o…](who-gets-to-interrupt-a-measured-latency-diagnostic-study-of-2612-49881/) 🎯 | **6.8** | #语音分离 |
| 5. | [FD-ToolBench: Benchmarking Full-Duplex Voice Agents Across L…](fd-toolbench-benchmarking-full-duplex-voice-agents-across-li-2612-50110/) | **6.8** | #语音对话系统 |
| 6. | [Inter-Frame RVQ Search with a Calibrated Spectral Proxy for …](inter-frame-rvq-search-with-a-calibrated-spectral-proxy-for--2612-50528/) | **6.8** | #音频处理 |
| 7. | [A 60.6 mW 0.386 mm^2 Automatic Speech Recognition Accelerato…](a-60-6-mw-0-386-mm-2-automatic-speech-recognition-accelerato-2612-50550/) | **6.8** | #语音识别 |
| 8. | [Continuous Time Modeling for Video Moment Retrieval based on…](continuous-time-modeling-for-video-moment-retrieval-based-on-2612-49848/) | **5.8** | #视频时刻检索 |
| 9. | [From Signals to Evidence: Interpretable Underwater Acoustic …](from-signals-to-evidence-interpretable-underwater-acoustic-t-2612-50604/) | **5.8** | #异常声音检测 |
| 10. | [Serbian Parliament 2013-2022: 2,150.7 Hours of Speech with t…](serbian-parliament-2013-2022-2-150-7-hours-of-speech-with-th-2612-49429/) | **5.5** | #语音识别 |

## 📋 论文卡片速览

<div class="paper-card">
<div class="card-rank">🥇</div>
<div class="card-body">
<a class="card-title" href="robust-streaming-asr-with-decoupled-separation-and-recogniti-2612-49410/">Robust Streaming ASR with Decoupled Separation and Recognition</a> <span class="focus-mark">🎯</span>
<div class="card-meta">
<span class="card-score">7.8</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">提出解耦的在线分离前端与仅用干净语音训练的流式ASR后端，在LibriSpeech、CHiME-4、LibriCSS上优于多条件训练基线。</div>
<div class="card-action">
<a href="robust-streaming-asr-with-decoupled-separation-and-recogniti-2612-49410/">详情 →</a> · <a href="https://arxiv.org/abs/2612.49410" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥈</div>
<div class="card-body">
<a class="card-title" href="how-much-of-the-teacher-survives-student-capacity-and-transf-2612-49651/">How Much of the Teacher Survives? Student Capacity and Transfer Data in Distilling Anti-Spoofing Capability from XLS-R</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音频伪造检测</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">研究将 XLS-R 1B 的反欺骗能力蒸馏到 25M–315M 小模型时，学生容量比迁移语音量更关键。</div>
<div class="card-action">
<a href="how-much-of-the-teacher-survives-student-capacity-and-transf-2612-49651/">详情 →</a> · <a href="https://arxiv.org/abs/2612.49651" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">🥉</div>
<div class="card-body">
<a class="card-title" href="mic-scalable-distributed-audio-streaming-with-concurrent-bac-2612-49693/">$μ$Mic: Scalable Distributed Audio Streaming with Concurrent Backscatter</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音频处理</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">μMic 用模拟 FM 反向散射与 FDMA 实现十路并发无线麦克风，单标签功耗 544 μW，20 m 处 STOI 0.801。</div>
<div class="card-action">
<a href="mic-scalable-distributed-audio-streaming-with-concurrent-bac-2612-49693/">详情 →</a> · <a href="https://arxiv.org/abs/2612.49693" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">4.</div>
<div class="card-body">
<a class="card-title" href="who-gets-to-interrupt-a-measured-latency-diagnostic-study-of-2612-49881/">Who Gets to Interrupt? A Measured-Latency Diagnostic Study of Simulated Audio-Visual Manipulation</a> <span class="focus-mark">🎯</span>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#语音分离</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">在ManiSkill3仿真中把实测GPU推理延迟计入指令可用时间，比较原生音视频策略与模块化语音分离级联在机器人中断任务上的表现。</div>
<div class="card-action">
<a href="who-gets-to-interrupt-a-measured-latency-diagnostic-study-of-2612-49881/">详情 →</a> · <a href="https://arxiv.org/abs/2612.49881" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">5.</div>
<div class="card-body">
<a class="card-title" href="fd-toolbench-benchmarking-full-duplex-voice-agents-across-li-2612-50110/">FD-ToolBench: Benchmarking Full-Duplex Voice Agents Across Live Tool Calling and Asynchronous Result Delivery</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#语音对话系统</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">提出FD-ToolBench，含1420个实时对话场景，联合评测全双工语音智能体的工具调用正确性与交互时序。</div>
<div class="card-action">
<a href="fd-toolbench-benchmarking-full-duplex-voice-agents-across-li-2612-50110/">详情 →</a> · <a href="https://arxiv.org/abs/2612.50110" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">6.</div>
<div class="card-body">
<a class="card-title" href="inter-frame-rvq-search-with-a-calibrated-spectral-proxy-for--2612-50528/">Inter-Frame RVQ Search with a Calibrated Spectral Proxy for Neural Audio Codecs</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#音频处理</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">冻结神经音频编解码器，用帧间依赖的RVQ索引搜索与校准频谱代理提升重建质量。</div>
<div class="card-action">
<a href="inter-frame-rvq-search-with-a-calibrated-spectral-proxy-for--2612-50528/">详情 →</a> · <a href="https://arxiv.org/abs/2612.50528" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">7.</div>
<div class="card-body">
<a class="card-title" href="a-60-6-mw-0-386-mm-2-automatic-speech-recognition-accelerato-2612-50550/">A 60.6 mW 0.386 mm^2 Automatic Speech Recognition Accelerator with K/V Local Token Merging and Phase-Aware Scheduling</a>
<div class="card-meta">
<span class="card-score">6.8</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">前50%</span>
</div>
<div class="card-tldr">面向边缘设备的 Whisper-Base ASR 加速器，用 K/V 局部 token 合并与相位感知调度降低算力与访存。</div>
<div class="card-action">
<a href="a-60-6-mw-0-386-mm-2-automatic-speech-recognition-accelerato-2612-50550/">详情 →</a> · <a href="https://arxiv.org/abs/2612.50550" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">8.</div>
<div class="card-body">
<a class="card-title" href="continuous-time-modeling-for-video-moment-retrieval-based-on-2612-49848/">Continuous Time Modeling for Video Moment Retrieval based on Multimodal Large Language Model</a>
<div class="card-meta">
<span class="card-score">5.8</span>
<span class="tag-pill">#视频时刻检索</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">用专用时间 token 与 Time Decoder/Encoder 替代离散时间戳文本生成，实现 MLLM 视频时刻检索的连续时间预测。</div>
<div class="card-action">
<a href="continuous-time-modeling-for-video-moment-retrieval-based-on-2612-49848/">详情 →</a> · <a href="https://arxiv.org/abs/2612.49848" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">9.</div>
<div class="card-body">
<a class="card-title" href="from-signals-to-evidence-interpretable-underwater-acoustic-t-2612-50604/">From Signals to Evidence: Interpretable Underwater Acoustic Target Sensing with Large Language Model - Part III: Cooperative Sensing via Semantic Fusion</a>
<div class="card-meta">
<span class="card-score">5.8</span>
<span class="tag-pill">#异常声音检测</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">提出水下声学多节点协作感知框架，用紧凑语义消息与LLM融合跨节点证据，提升目标检测、定位与属性估计。</div>
<div class="card-action">
<a href="from-signals-to-evidence-interpretable-underwater-acoustic-t-2612-50604/">详情 →</a> · <a href="https://arxiv.org/abs/2612.50604" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
<div class="paper-card">
<div class="card-rank">10.</div>
<div class="card-body">
<a class="card-title" href="serbian-parliament-2013-2022-2-150-7-hours-of-speech-with-th-2612-49429/">Serbian Parliament 2013-2022: 2,150.7 Hours of Speech with the Time of Every Word and Every Letter</a>
<div class="card-meta">
<span class="card-score">5.5</span>
<span class="tag-pill">#语音识别</span>
<span class="card-tier">中等</span>
</div>
<div class="card-tldr">发布2150.7小时塞尔维亚议会语音语料，含逐词逐字母时间戳，可与ParlaSpeech合并使用。</div>
<div class="card-action">
<a href="serbian-parliament-2013-2022-2-150-7-hours-of-speech-with-th-2612-49429/">详情 →</a> · <a href="https://arxiv.org/abs/2612.49429" target="_blank" rel="noopener">arXiv</a>
</div>
</div>
</div>
