---
title: "The ICASSP 2027 Audio Editing Challenge: An Overview"
date: 2026-12-22T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频编辑"]
summary: "ICASSP 2027 音频编辑挑战赛综述，设单模型与智能体两赛道，盲测 EMR 从 7% 提升至 21.7%/31.4%。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">6.0</div>
<div class="score-stars">★★★☆☆</div>
<div class="score-tier">中等</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音频编辑</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#音频编辑</span> <span class="tag-pill tag-pill-soft">#基准评测</span> <span class="tag-pill tag-pill-soft">#生成式音频</span> <span class="tag-pill tag-pill-soft">#智能体</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.33900</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-21</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.33900" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.33900" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>ICASSP 2027 音频编辑挑战赛综述，设单模型与智能体两赛道，盲测 EMR 从 7% 提升至 21.7%/31.4%。
</div>

## 👥 作者与机构

**Zhikang Niu** ¹ · **Wenming Tu** ¹ · Ziyang Ma · Ruiyang Xu · Hankun Wang · Bohan Li · Ruiqi Yan · Zilong Zheng · … 等 8 人

**机构**：上海交通大学 · 南洋理工大学 · 香港中文大学 · 微软

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做生成式音频编辑、多模态指令跟随与 agent 系统编排的研究者。值得通读，重点看两赛道任务定义、盲测集构建与 Top 系统方法分析（赛道设置与结果表）。可先看赛道定义与结果表，再对照 MMAE 原始 benchmark 论文理解 EMR 指标。

## 🌍 研究背景

自然语言指令驱动的音频编辑近年随生成式音频模型兴起，但跨语音、音乐、环境声及其混合的通用编辑仍困难。在公开 MMAE benchmark 上，早期系统 Exact Match Rate 不足 5%，说明模型能生成听感合理的音频，却难以忠实执行复杂指令并保留未编辑内容。本文组织 ICASSP 2027 音频编辑挑战赛，通过统一盲测与双赛道设置，量化单模型端到端编辑能力与多工具 agent 编排能力的差距，并推动该方向的可比评测。

## 💡 核心创新

1. 双赛道设计：单模型端到端 vs 多工具 agent 编排
2. 两套未公开、人工校验的 500 条 MMAE 盲测集
3. 覆盖语音/音乐/环境声及混合的多复杂度任务分级
4. 112 队参赛、48 队完成盲测的大规模可比评测

## 🏗️ 模型架构

本文为挑战赛综述，无单一模型架构。Track 1 要求单一端到端生成模型直接接收音频与自然语言指令输出编辑后音频，在单复杂度任务上评测；Track 2 允许 agent 自主规划、调用多种工具（如分离、增强、生成模块）并进行迭代自纠错，覆盖全部复杂度等级。评测统一在 MMAE 盲测集上以 Exact Match Rate 为主指标，并对比官方 baseline 与参赛系统。

## 📚 数据集

- MMAE benchmark（任务定义与公开评测基准）
- MMAE 盲测集 Track 1（500 条人工校验，评估）
- MMAE 盲测集 Track 2（500 条人工校验，评估）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| EMR | MMAE 盲测集 Track 1 | 官方 baseline 7.00% | **最佳系统 21.67%** | +14.67% |
| EMR | MMAE 盲测集 Track 2 | 官方 baseline 8.60% | **最佳系统 31.40%** | +22.80% |

摘要仅给出盲测 EMR：Track 1 由 7.00% 提升至 21.67%，Track 2 由 8.60% 提升至 31.40%，agent 赛道显著高于单模型赛道，说明多工具编排与自纠错对复杂指令执行更有效。参赛规模为 17 个国家/地区 112 支注册队伍，Track 1 有 16 队、Track 2 有 32 队完成盲测。摘要未给出分复杂度、分音频类型的细分结果与消融。

## 🎯 结论与影响

最强结论是 agent 式多工具编排在音频编辑上明显优于单模型端到端方案，盲测 EMR 提升约 3.6 倍。该结果提示后续研究应重视工具调用、规划与自纠错机制，而非单纯扩大生成模型。对工业落地而言，当前绝对 EMR 仍偏低（最高 31.4%），距离可靠通用音频编辑尚有距离，适合作为阶段性能力评估参考。

## ⚠️ 局限与未解决问题

作为挑战赛综述，摘要未披露各参赛系统的具体方法、推理成本与延迟，也未给出分任务类型/复杂度的误差分析；EMR 为严格匹配指标，可能低估语义正确但细节偏差的系统；盲测集仅 500 条，统计稳定性有限；未讨论评测中人工校验的一致性与可复现性。

---

<div class="paper-footer"><span>评分：6.0</span><span>原始：6.0</span><a href="/audio-paper-daily/posts/2026-12-22/">← 返回 2026-12-22 速递</a></div>
