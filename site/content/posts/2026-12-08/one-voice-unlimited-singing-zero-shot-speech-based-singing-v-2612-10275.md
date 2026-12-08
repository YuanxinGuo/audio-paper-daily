---
title: "One Voice, Unlimited Singing: Zero-Shot Speech-Based Singing Voice Cloning"
date: 2026-12-08T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频生成"]
summary: "提出免训练框架R²Sing，用短语音参考、歌词与风格描述驱动预训练音乐生成模型合成目标音色的歌声。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">7.2</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音频生成</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#歌声合成</span> <span class="tag-pill tag-pill-soft">#零样本音色克隆</span> <span class="tag-pill tag-pill-soft">#扩散模型</span> <span class="tag-pill tag-pill-soft">#音乐生成</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.10275</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-07</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner"><div class="oc-headline"><span class="oc-pulse"></span><span class="oc-title">本论文已开源</span><span class="oc-hint">点击下方卡片直达对应资源</span></div><div class="oc-grid"><a class="oc-chip oc-chip-code" href="https://github.com/Chaolei98/R2Sing" target="_blank" rel="noopener"><span class="oc-icon">💻</span><span class="oc-text"><span class="oc-label">代码仓库</span><span class="oc-sub">Chaolei98/R2Sing</span></span></a></div></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.10275" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.10275" target="_blank" rel="noopener">📑 PDF</a><a class="rsrc rsrc-code" href="https://github.com/Chaolei98/R2Sing" target="_blank" rel="noopener">💻 代码</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出免训练框架R²Sing，用短语音参考、歌词与风格描述驱动预训练音乐生成模型合成目标音色的歌声。
</div>

## 👥 作者与机构

**Chaolei Han** ¹ · Hongsong Wang · Lei Zhang · Jie Gui

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做歌声合成、零样本音色克隆与扩散/流匹配音乐生成的研究者阅读。建议通读，重点看 §3 的 low-rank direction transfer 与 reward-guided conditional sampling 两处如何弥合语音-歌声域差，以及 CDTS-Prob 指标定义；实验部分先看与专用 SVC 系统的对比表。

## 🌍 研究背景

零样本歌声克隆希望用短参考录音合成未见说话人的歌声。现有方法要么需要目标说话人的歌声数据，要么依赖显式旋律条件（符号乐谱、音符级音高时长、帧级 F0 轮廓）；用语音参考的方法又通常依赖语音+歌声联合训练的专用模型。这些要求抬高了使用门槛，尤其对非专业用户不友好。本文要在仅有语音参考、歌词与风格描述的条件下实现歌声克隆。

## 💡 核心创新

1. 免训练框架，直接复用预训练音乐生成模型，无需参数更新
2. low-rank direction transfer 弥合语音-歌声条件域差
3. reward-guided conditional sampling 保持目标音色
4. 提出 CDTS-Prob 概率化跨域音色一致性指标

## 🏗️ 模型架构

输入为短语音参考、歌词文本与风格 caption。框架不改动预训练音乐生成模型参数：先从语音参考中提取音色表征，通过 low-rank direction transfer 将其映射到歌声条件空间，以弥补语音与歌声在音高、发声方式上的分布差异；随后在生成阶段采用 reward-guided conditional sampling，用奖励信号引导采样轨迹，在保证歌词保真与歌唱质量的同时维持目标说话人音色。输出为对应歌词与风格的歌声波形。摘要未给出参数量。

## 📊 实验结果

摘要仅给出定性结论：R²Sing 优于对比的生成式方法，并与专用歌声转换系统性能相当，在歌唱质量、歌词保真度与音色一致性之间取得较好平衡。摘要未披露具体指标数值、测试集名称与基线分数，故无法列出量化对比表。

## 🎯 结论与影响

最强结论是：无需任何训练或目标歌声数据，仅凭语音参考即可驱动预训练音乐生成模型产出可用歌声。这降低了歌声克隆的使用门槛，也为免训练条件迁移到音乐生成模型提供了可复用范式；工业上可支撑轻量化的个性化歌声创作工具。

## ⚠️ 局限与未解决问题

摘要未给出量化结果与消融，low-rank direction transfer 与 reward 引导各自的贡献不明；CDTS-Prob 为自提指标，缺乏与主观 MOS 的相关性验证；未报告推理开销与采样步数；与专用 SVC 系统的对比范围与测试集规模未说明。

## 🔗 开源资源

- **代码**：<https://github.com/Chaolei98/R2Sing>

---

<div class="paper-footer"><span>评分：7.2</span><span>原始：7.2</span><a href="/audio-paper-daily/posts/2026-12-08/">← 返回 2026-12-08 速递</a></div>
