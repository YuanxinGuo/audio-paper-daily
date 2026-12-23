---
title: "ThinkVoice-Santral: A Turkish Call Center ASR Evaluation Set"
date: 2026-12-23T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音识别"]
summary: "发布土耳其语呼叫中心ASR评测集，含2.45小时人工校验语音，揭示噪声与口语条件下错误率显著上升。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音识别</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音识别</span> <span class="tag-pill tag-pill-soft">#土耳其语</span> <span class="tag-pill tag-pill-soft">#呼叫中心</span> <span class="tag-pill tag-pill-soft">#评测基准</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.36347</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-22</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner"><div class="oc-headline"><span class="oc-pulse"></span><span class="oc-title">本论文已开源</span><span class="oc-hint">点击下方卡片直达对应资源</span></div><div class="oc-grid"><a class="oc-chip oc-chip-hf" href="https://huggingface.co/datasets/ThinkVoiceAI/ThinkVoice-Santral" target="_blank" rel="noopener"><span class="oc-icon">🤗</span><span class="oc-text"><span class="oc-label">HuggingFace</span><span class="oc-sub">🤗 datasets/ThinkVoiceAI/ThinkVoice-Santral</span></span></a></div></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.36347" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.36347" target="_blank" rel="noopener">📑 PDF</a><a class="rsrc rsrc-hf" href="https://huggingface.co/datasets/ThinkVoiceAI/ThinkVoice-Santral" target="_blank" rel="noopener">🤗 HuggingFace</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>发布土耳其语呼叫中心ASR评测集，含2.45小时人工校验语音，揭示噪声与口语条件下错误率显著上升。
</div>

## 👥 作者与机构

**Bilal Emir Uçar** ¹ · Mert Sefa Yavuz · Nur Hazal Çufalcı · Büşra Hadimlioğlu · Yavuz Kömeçoğlu

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做低资源语言ASR、电话场景鲁棒性评测与数据构建的研究者。值得通读，重点看数据构建流程、挑战条件定义与七套商业系统对比表；可先看数据集统计表与错误率对比图，再决定是否复现评测脚本。

## 🌍 研究背景

呼叫中心语音分析依赖ASR，但主流基准多为干净朗读语音，难以反映电话信道噪声与自发口语的真实难度。土耳其语缺乏公开的对话电话数据，现有系统在干净录音上的低错误率无法外推到客服通话。本文构建ThinkVoice-Santral评测集，覆盖标准与挑战两种录音条件，并标注数字、拼写词与邮箱等易错片段，以量化商业ASR在真实客服场景下的性能差距。

## 💡 核心创新

1. 首个土耳其语呼叫中心电话ASR评测集，2.45小时人工校验
2. 标准/挑战双条件录音，含口语、噪声、拼写与邮箱听写
3. 按数字、拼写词、邮箱三类易错片段做细粒度标注
4. 评测7套商业ASR与Whisper large-v3，揭示条件间排序变化

## 🏗️ 模型架构

本文为评测集论文，无端到端模型架构。数据采集流程为：10名说话人通过电话线路与语音代理进行104通角色扮演通话，覆盖4个领域8类客服场景；每通电话在标准与挑战两种条件下录制，挑战条件加入口语化表达、背景噪声、拼写与邮箱听写。音频切分为1759个片段并人工校验转写，每段附带是否含数字、拼写词、邮箱的标签。评测对象为7套商业ASR系统与Whisper large-v3，使用统一评测代码计算错误率。

## 📚 数据集

- ThinkVoice-Santral（评测集，2.45小时、1759片段、104通电话、10说话人，含标准与挑战两条件）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| 错误率相对倍数（挑战条件 vs 标准条件） | ThinkVoice-Santral | 标准条件错误率（各系统） | **挑战条件错误率为标准的2.7~4.6倍** | +2.7x~+4.6x |

摘要报告七套商业ASR系统与Whisper large-v3在挑战条件下的错误率为标准条件的2.7至4.6倍，且两种条件下最准确的系统并不相同，说明单一干净条件评测会误导系统选型。摘要未给出各系统具体WER数值、按数字/拼写/邮箱标签的分项错误率，也未报告推理延迟或成本。

## 🎯 结论与影响

最强结论是电话客服场景下ASR错误率可达干净条件的2.7~4.6倍且系统排序会翻转，干净基准不足以支撑选型。该评测集为土耳其语低资源电话ASR提供了可复现的度量基准，后续可用于鲁棒性训练与领域适配研究；对工业落地意味着客服ASR选型必须在目标信道与口语条件下实测。

## ⚠️ 局限与未解决问题

数据规模仅2.45小时、10名说话人，说话人与场景多样性有限，统计显著性存疑；角色扮演通话与真实客服分布存在偏差。仅评测商业黑盒系统与Whisper，未包含开源土耳其语微调模型；未报告各系统具体WER、分标签错误率与置信区间，也缺少对挑战条件各因素的消融分析。

## 🔗 开源资源

- **HuggingFace**：<https://huggingface.co/datasets/ThinkVoiceAI/ThinkVoice-Santral>
- **数据集**：<https://huggingface.co/datasets/ThinkVoiceAI/ThinkVoice-Santral>

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-23/">← 返回 2026-12-23 速递</a></div>
