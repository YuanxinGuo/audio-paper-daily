---
title: "Leveraging Anonymized Domain Specific Data To Improve Denoising in Spontaneous Speech"
date: 2026-12-23T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音增强"]
summary: "利用匿名用户采集的领域特定数据微调现有语音降噪模型，缓解自发语音中笑声、喊叫被误删的问题。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero hero-focus">
<div class="hero-score">
<div class="score-num">7.0</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">中等</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音增强</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音增强</span> <span class="tag-pill tag-pill-soft">#领域自适应</span> <span class="tag-pill tag-pill-soft">#数据收集</span> <span class="tag-pill tag-pill-soft">#自发语音</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.37452</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-22</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.37452" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.37452" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>利用匿名用户采集的领域特定数据微调现有语音降噪模型，缓解自发语音中笑声、喊叫被误删的问题。
</div>

## 👥 作者与机构

**Pritish Chandna** ¹ · Jordi Janer

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做语音增强数据管线与领域自适应的工程研究者阅读。建议重点看数据采集与匿名化流程、微调策略及自发语音测试集上的对比；若关注模型结构创新可略读。

## 🌍 研究背景

语音降噪近年由数据驱动模型主导，但训练数据多为朗读式叙事语音，模型在自发语音（喊叫、笑声、歌唱等非语音发声）上常把这些长时发声误判为噪声而删除。现有 SOTA 降噪器在通用数据集上指标高，却缺少领域特定自发语音的训练与评测。本文提出通过匿名 opt-in 用户数据采集，对现有降噪模型进行微调，验证领域特定数据能否提升通用模型在自发语音上的表现。

## 💡 核心创新

1. 匿名 opt-in 用户数据采集流程用于降噪微调
2. 针对自发语音（笑声/喊叫）的领域自适应微调策略
3. 在多个 SOTA 降噪模型上验证数据驱动的领域适配

## 🏗️ 模型架构

摘要未给出具体网络结构细节。整体流程为：匿名 opt-in 用户采集自发语音数据 → 与噪声混合构建领域特定训练/微调集 → 对若干现有 SOTA 数据驱动降噪模型（如基于时频掩码或时域端到端的降噪网络）进行微调 → 在自发语音与通用测试集上评估降噪质量。输入为含噪语音波形或频谱，输出为增强后语音。

## 📚 数据集

- 匿名 opt-in 用户采集的自发语音数据（训练/微调）
- 通用降噪评测集（评估，摘要未指明具体名称）

## 📊 实验结果

摘要未给出任何具体指标数值（如 PESQ、SI-SDR、WER），仅定性说明领域特定匿名数据可提升通用降噪模型在自发语音上的表现，并缓解笑声、喊叫等非语音发声被误删的问题。具体对比基线、提升幅度与消融实验需查阅正文。

## 🎯 结论与影响

本文最强结论是：匿名领域特定数据微调可改善通用降噪模型对自发语音的处理，减少对笑声、喊叫的误删。这提示后续研究应重视训练数据的领域分布而非仅堆模型，对在线会议、客服等含自发语音的工业降噪场景有直接参考价值。

## ⚠️ 局限与未解决问题

摘要未报告具体指标、基线对比与消融，难以判断提升幅度；匿名用户数据的采集规模、噪声标注方式与隐私合规细节未说明；未提及推理延迟与模型参数量变化；自发语音评测集是否公开亦不明确。

---

<div class="paper-footer"><span>评分：7.0</span><span>原始：6.0</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-23/">← 返回 2026-12-23 速递</a></div>
