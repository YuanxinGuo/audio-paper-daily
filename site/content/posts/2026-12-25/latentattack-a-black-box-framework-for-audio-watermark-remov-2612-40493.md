---
title: "LatentAttack: A Black-Box Framework for Audio Watermark Removal in Neural Codec Latent Spaces"
date: 2026-12-25T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频水印"]
summary: "提出 LatentAttack，在神经音频编解码器潜空间预测并减去水印残差，黑盒移除七种 SOTA 语音水印。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音频水印</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#音频水印</span> <span class="tag-pill tag-pill-soft">#神经音频编解码器</span> <span class="tag-pill tag-pill-soft">#黑盒攻击</span> <span class="tag-pill tag-pill-soft">#语音质量评估</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.40493</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-24</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner"><div class="oc-headline"><span class="oc-pulse"></span><span class="oc-title">本论文已开源</span><span class="oc-hint">点击下方卡片直达对应资源</span></div><div class="oc-grid"><a class="oc-chip oc-chip-proj" href="https://latentattack.github.io/latentattack-demo/" target="_blank" rel="noopener"><span class="oc-icon">🌐</span><span class="oc-text"><span class="oc-label">项目主页</span><span class="oc-sub">latentattack.github.io/latentattack-demo/</span></span></a><a class="oc-chip oc-chip-demo" href="https://latentattack.github.io/latentattack-demo/" target="_blank" rel="noopener"><span class="oc-icon">🔊</span><span class="oc-text"><span class="oc-label">在线 Demo</span><span class="oc-sub">latentattack.github.io/latentattack-demo/</span></span></a></div></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.40493" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.40493" target="_blank" rel="noopener">📑 PDF</a><a class="rsrc rsrc-proj" href="https://latentattack.github.io/latentattack-demo/" target="_blank" rel="noopener">🌐 项目主页</a><a class="rsrc rsrc-demo" href="https://latentattack.github.io/latentattack-demo/" target="_blank" rel="noopener">🔊 Demo</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出 LatentAttack，在神经音频编解码器潜空间预测并减去水印残差，黑盒移除七种 SOTA 语音水印。
</div>

## 👥 作者与机构

**Xincong Zhong** ¹ · Shengyao Wang · Lingfeng Yao · Yihang Bao · Miao Pan · Jiang Liu

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做音频水印、AI 生成语音溯源与安全评估的研究者阅读。建议通读，重点看 §3 潜空间残差预测的生成器设计与表 2 的七种水印对比，并关注其语音质量与内容保持指标；可据此把该攻击纳入自家水印方案的安全评测。

## 🌍 研究背景

AI 生成语音的水印正从信号级嵌入转向与神经音频编解码器潜空间耦合，以抵抗重合成攻击。但潜空间暴露了新的攻击面：攻击者只需在 codec latent 上操作即可绕过检测器。现有故意移除攻击多依赖白盒检测器或信号级扰动，在黑盒条件下对潜空间水印的移除效果与语音质量保持尚不明确。本文要解决的是：在无法访问检测器的黑盒设定下，如何高效移除多种公开 SOTA 水印并保持语音质量与内容。

## 💡 核心创新

1. 在神经 codec 潜空间预测水印残差并相减，而非信号级扰动
2. 用干净/带水印语音对训练残差生成器，无需检测器
3. 黑盒设定下统一移除七种公开 SOTA 水印
4. 语音质量与内容保持与现有故意移除攻击相当

## 🏗️ 模型架构

输入为带水印语音，经神经音频编解码器编码器映射到 latent 表示；一个生成器网络以干净语音与带水印语音配对训练，学习预测 latent 空间中的水印残差；随后从带水印 latent 中减去预测残差，再送入 codec 解码器重建语音。整个流程不访问水印检测器，属黑盒攻击。摘要未给出具体主干网络名与参数量。

## 📚 数据集

- 干净/带水印语音配对数据（训练残差生成器，规模未说明）
- 七种公开 SOTA 语音水印方案生成的带水印语音（评估移除效果）

## 📊 实验结果

摘要未给出具体数值指标，仅定性说明 LatentAttack 在黑盒设定下可移除七种公开 SOTA 水印，且语音质量与内容保持与现有故意移除攻击相当。缺少 SI-SDR、PESQ、WER 或检测准确率等量化对比，也未报告消融与推理开销。

## 🎯 结论与影响

最强结论是：潜空间耦合水印在黑盒条件下可被残差预测式攻击系统性移除。这提示后续水印设计必须把该类攻击纳入安全评估，否则真实部署中的溯源可靠性存疑；对工业界而言，仅依赖 codec latent 嵌入的水印方案需重新评估鲁棒性。

## ⚠️ 局限与未解决问题

摘要未给出量化指标、消融实验与推理延迟；攻击依赖成对干净/带水印数据训练生成器，实际场景中干净参考难以获得；未讨论对自适应或对抗训练水印的泛化性，也未评估移除后检测器的具体下降幅度。

## 🔗 开源资源

- **项目主页**：<https://latentattack.github.io/latentattack-demo/>
- **Demo / 试听**：<https://latentattack.github.io/latentattack-demo/>

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-25/">← 返回 2026-12-25 速递</a></div>
