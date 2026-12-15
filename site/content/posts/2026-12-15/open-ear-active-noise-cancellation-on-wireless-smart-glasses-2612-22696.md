---
title: "Open-Ear Active Noise Cancellation on Wireless Smart Glasses"
date: 2026-12-15T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音增强"]
summary: "在无线开放式智能眼镜上实现全本地主动降噪，使眼镜播放语音的WER从48%降至16%。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero hero-focus">
<div class="hero-score">
<div class="score-num">8.8</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音增强</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音增强</span> <span class="tag-pill tag-pill-soft">#主动降噪</span> <span class="tag-pill tag-pill-soft">#可穿戴音频</span> <span class="tag-pill tag-pill-soft">#语音识别</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.22696</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-14</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.22696" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.22696" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>在无线开放式智能眼镜上实现全本地主动降噪，使眼镜播放语音的WER从48%降至16%。
</div>

## 👥 作者与机构

**Vishal Choudhari** ¹ · Malek Itani · Elliot Metcalf · Irtaza Shahid · Jason Beissel · Shyamnath Gollakota

**机构**：华盛顿大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做可穿戴音频、主动降噪与端侧语音增强的研究者阅读。建议通读系统设计部分，重点看ANC信号链路与延迟预算、§实验中的WER与听音测试设置，并对照表1的15次运行结果；可复现其评估协议用于开放式耳机场景。

## 🌍 研究背景

开放式耳机与智能眼镜不堵塞耳道，佩戴舒适但环境噪声直接进入耳道，导致播放语音的可懂度与音乐质量下降。传统ANC依赖封闭耳道与有线外接硬件，开放式结构下声学泄漏大、反馈路径复杂，现有方案难以在眼镜形态上实现。本文要解决的是：在无外接有线硬件、全本地运行的条件下，对佩戴者耳道处实现环境噪声抵消，并量化其对语音识别与听感的影响。

## 💡 核心创新

1. 首个无线开放式智能眼镜ANC系统，全本地运行无外接硬件
2. 针对开放式耳道的声学泄漏与反馈路径设计ANC信号链路
3. 以WER、语音可懂度预测与音乐质量多指标联合评估
4. 20人听音研究验证主观可懂度与偏好提升

## 🏗️ 模型架构

摘要未给出网络结构细节。系统为声学信号处理链路：眼镜上的麦克风采集环境噪声与耳道附近残余声，经自适应滤波生成反相抵消信号，由眼镜扬声器播放，同时播放目标语音或音乐；全流程在眼镜端完成，无有线外接硬件。评估侧使用语音识别器计算WER，并用语音可懂度与音乐质量预测模型及20人听音测试衡量效果。

## 📚 数据集

- 自建5人×5房间实时采集数据（评估，含语音与音乐播放场景）
- 20人听音研究（评估，主观可懂度与偏好）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| WER | 5人5房间实时场景 | ANC off 48% | **ANC on 16%** | -32% |

摘要报告：ANC开启后，眼镜播放语音的识别WER由48%降至16%；在全部15次运行中，预测语音可懂度与音乐质量均有提升；20人听音研究中，词识别率由55%升至72%，且20名参与者全部偏好开启ANC。摘要未给出消融实验、延迟与功耗数据。

## 🎯 结论与影响

最强结论是开放式智能眼镜可在全本地条件下显著改善播放语音的可懂度与识别率。该工作把ANC从封闭耳道扩展到开放式可穿戴形态，为后续开放式音频设备的端侧降噪与语音交互研究提供了评估范式；对智能眼镜产品而言，意味着无需外接硬件即可提升嘈杂环境下的语音可用性。

## ⚠️ 局限与未解决问题

评估规模较小（5人5房间、20人听音），缺少消融与延迟、功耗、佩戴稳定性数据；未与现有ANC或波束成形基线定量对比；WER提升可能部分来自播放音量或信噪比变化，需控制变量；未报告跨设备与跨噪声类型的泛化。

---

<div class="paper-footer"><span>评分：8.8</span><span>原始：7.8</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-15/">← 返回 2026-12-15 速递</a></div>
