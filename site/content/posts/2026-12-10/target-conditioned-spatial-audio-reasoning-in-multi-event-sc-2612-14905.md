---
title: "Target-Conditioned Spatial Audio Reasoning in Multi-Event Scenes"
date: 2026-12-10T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#双耳音频"]
summary: "提出双耳空间音频问答基准TC-SpARQ与事件条件空间编码器SMOSS-Audio，实现目标条件下的空间属性推理。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero hero-focus">
<div class="hero-score">
<div class="score-num">8.2</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#双耳音频</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#双耳音频</span> <span class="tag-pill tag-pill-soft">#空间音频推理</span> <span class="tag-pill tag-pill-soft">#大型音频语言模型</span> <span class="tag-pill tag-pill-soft">#目标说话人提取</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.14905</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-09</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.14905" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.14905" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出双耳空间音频问答基准TC-SpARQ与事件条件空间编码器SMOSS-Audio，实现目标条件下的空间属性推理。
</div>

## 👥 作者与机构

**Yongqiang Chen** ¹ · Peiwei Chang · Yuelan Cheng · Yaru Chen · Liting Gao · Junqi Zhao · Wei Xie · Xiatian Zhu · … 等 1 人

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做LALM、空间音频理解与双耳渲染的研究者阅读。建议通读：先看§3的TC-SpARQ基准构建（静态/动态、absent-event、held-out干扰设计），再看§4 SMOSS-Audio的事件条件空间编码器与帧级方位/仰角/距离估计，最后看消融与对照实验表。

## 🌍 研究背景

大型音频语言模型在语义音频理解上进展迅速，但对受干扰条件下被查询声源的空间属性（方位、仰角、距离）推理仍薄弱。多事件双耳混合场景中干扰源数量可变，全场景分解代价高且不稳定。已有空间音频工作多聚焦单源或全场景分离，缺少以目标事件为条件、忽略竞争源的空间证据抽取评测。本文要解决目标条件下的空间音频推理问题，并给出可量化评测的基准。

## 💡 核心创新

1. 构建TC-SpARQ双耳空间问答基准，含静态/动态、absent-event与held-out干扰
2. 提出事件条件空间编码器，融合双耳线索与查询/混合证据
3. 帧级估计活动、方位、仰角与距离四类空间属性
4. 引入absent-event训练与查询条件消融验证其必要性

## 🏗️ 模型架构

输入为双耳混合音频与文本查询，经LALM主干；新增事件条件空间编码器：将双耳线索（ILD/ITD类特征）与查询嵌入、混合音频证据融合，输出帧级活动、方位、仰角、距离估计，再与语言模型表示对齐用于问答。摘要未给出参数量与具体主干网络名。

## 📚 数据集

- TC-SpARQ（本文构建的双耳空间问答基准，训练与评估）

## 📊 实验结果

摘要仅说明SMOSS-Audio在宏平均QA准确率上高于所评估基线，未给出具体数值；消融与对照研究确认查询条件、absent-event训练与音频-空间证据三者的重要性，但缺少具体指标与效率数据。

## 🎯 结论与影响

最强结论是目标条件空间编码器能有效提升多事件双耳场景下的空间问答准确率。该工作为LALM空间推理提供了可复用的基准与建模范式，对空间音频理解与具身/AR音频交互落地有参考价值。

## ⚠️ 局限与未解决问题

摘要未报告具体指标数值、推理延迟与参数量；基准为作者自建，规模与声学多样性未知；对比基线范围有限，缺少与传统DOA/空间音频模型的系统比较；held-out干扰的泛化幅度未量化。

---

<div class="paper-footer"><span>评分：8.2</span><span>原始：7.2</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-10/">← 返回 2026-12-10 速递</a></div>
