---
title: "$μ$Mic: Scalable Distributed Audio Streaming with Concurrent Backscatter"
date: 2027-01-01T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频处理"]
summary: "μMic 用模拟 FM 反向散射与 FDMA 实现十路并发无线麦克风，单标签功耗 544 μW，20 m 处 STOI 0.801。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">6.8</div>
<div class="score-stars">★★★☆☆</div>
<div class="score-tier">前50%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音频处理</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#反向散射通信</span> <span class="tag-pill tag-pill-soft">#分布式麦克风阵列</span> <span class="tag-pill tag-pill-soft">#语音采集</span> <span class="tag-pill tag-pill-soft">#低功耗硬件</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.49693</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-31</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.49693" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.49693" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>μMic 用模拟 FM 反向散射与 FDMA 实现十路并发无线麦克风，单标签功耗 544 μW，20 m 处 STOI 0.801。
</div>

## 👥 作者与机构

**Fengyuan Zhu** ¹ · Ruoxi Liu · Geduo Huang · Tianze Cao · Haojin Zhu · Xiaohua Tian

**机构**：上海交通大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做低功耗音频传感、无线麦克风阵列与反向散射通信的研究者阅读。值得通读，重点看 §3 的 FDMA 子带分配与不确定子载波设计、§4 的共享 FFT 并行数字下变频接收机，以及功耗与并发标签数的实测表；若只关心语音质量，可直接看 20 m 处的 STOI 与可懂度实验。

## 🌍 研究背景

集中式麦克风阵列一次安装即可覆盖整间房，但性能受声源-阵列距离、房间声学与下游定位/活跃说话人推断可靠性的制约；主动无线麦克风把传感器贴近每位参与者，却要为每个麦克风配备电池、充电与射频硬件，规模化部署成本高。反向散射麦克风把载波生成与多通道恢复移到有源基础设施侧，可降低标签功耗，但多标签并发时缺乏标签间协调、且逐标签数字下变频开销大。本文要解决的是：如何在无标签间协调的前提下实现可扩展的多路并发音频流传输与高效接收。

## 💡 核心创新

1. 模拟 FM 与 FDMA 结合，每标签分配子带，电压映射到子带内漂移的不确定子载波
2. 标签间无需协调即可并发流式传输，支持十路同时工作
3. 受 OFDM 启发的共享 FFT 接收机，每帧一次 FFT 完成所有子带并行数字下变频
4. 接收端定位不确定子载波并数字恢复 FM 波形，替代逐标签 DDC
5. 完整 PCB 标签（含音频前端）实测功耗 544 μW

## 🏗️ 模型架构

标签端：麦克风音频前端将语音电压经模拟频率调制（FM）映射到分配给该标签的 FDMA 子带内的不确定子载波上，通过模拟反向散射调制入射 RF 载波，无需标签间协调与本地载波生成。基础设施接收端：对每帧接收信号做一次共享 FFT，实现跨所有标签子带的并行数字下变频（受 OFDM 接收机启发），随后在各自子带内搜索并锁定不确定子载波中心频率，再对恢复出的 FM 波形做数字解调得到多路音频。摘要未给出网络参数量，系统为硬件+信号处理方案，标签含音频前端实测功耗 544 μW。

## 📚 数据集

- 室内视距（LoS）实测场景（评估，d1=d2=20 m 中点距离，十路并发标签）
- 英语语音可懂度测试（评估，STOI 指标）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| STOI | 室内 LoS 20 m（d1=d2=20 m） | 未给出基线 | **0.801** | — |
| 标签功耗 | 完整 PCB 标签（含音频前端） | DJI Mic 3（同电池容量推算） | **544 μW** | 续航约 122× |

摘要给出：完整 PCB 标签（含音频前端）实测功耗 544 μW，同电池容量下推算为 DJI Mic 3 的 122 倍续航；支持十路并发标签；在室内 LoS 中点距离 20 m（d1=d2=20 m）处英语语音清晰可懂，STOI 为 0.801。摘要未报告与集中式阵列或其他无线麦克风方案的 STOI/语音质量对比，也未给出不同距离、非视距或标签数增加时的性能曲线与消融。

## 🎯 结论与影响

最强结论是：在无标签间协调的条件下，模拟 FM+FDMA 反向散射与共享 FFT 接收机可实现十路并发、544 μW 级功耗的分布式麦克风，20 m 处 STOI 0.801。这为低功耗、可扩展的室内语音采集与分布式阵列前端提供了可行路径，对需要大量贴身穿戴麦克风的会议、课堂与多说话人采集场景有落地潜力。

## ⚠️ 局限与未解决问题

仅报告 LoS 20 m 单点 STOI，缺少非视距、不同距离与标签数扩展的性能曲线；未与集中式阵列或商用无线麦克风做语音质量/可懂度对比；122× 续航为同电池容量推算而非实测；未报告接收机侧计算开销与延迟；十路并发下的子带干扰与不确定子载波漂移鲁棒性缺少消融。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2027-01-01/">← 返回 2027-01-01 速递</a></div>
