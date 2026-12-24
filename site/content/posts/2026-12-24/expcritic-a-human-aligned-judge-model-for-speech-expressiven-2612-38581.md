---
title: "ExpCritic: A Human-Aligned Judge Model for Speech Expressiveness via Bidirectional Synthetic Preference Augmentation"
date: 2026-12-24T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音合成"]
summary: "提出双向合成偏好增强训练表现力评判模型 ExpCritic，并作为 GRPO 奖励模型提升 TTS 表现力。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">7.8</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音合成</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音合成</span> <span class="tag-pill tag-pill-soft">#奖励模型</span> <span class="tag-pill tag-pill-soft">#偏好学习</span> <span class="tag-pill tag-pill-soft">#语音表现力</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.38581</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-23</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner"><div class="oc-headline"><span class="oc-pulse"></span><span class="oc-title">本论文已开源</span><span class="oc-hint">点击下方卡片直达对应资源</span></div><div class="oc-grid"><a class="oc-chip oc-chip-code" href="https://github.com/QwenAudio/FunResearch/tree/main/ExpCritic" target="_blank" rel="noopener"><span class="oc-icon">💻</span><span class="oc-text"><span class="oc-label">代码仓库</span><span class="oc-sub">QwenAudio/FunResearch/tree/main/ExpCritic</span></span></a></div></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.38581" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.38581" target="_blank" rel="noopener">📑 PDF</a><a class="rsrc rsrc-code" href="https://github.com/QwenAudio/FunResearch/tree/main/ExpCritic" target="_blank" rel="noopener">💻 代码</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出双向合成偏好增强训练表现力评判模型 ExpCritic，并作为 GRPO 奖励模型提升 TTS 表现力。
</div>

## 👥 作者与机构

**Runchuan Ye** ¹ · Weiqin Li · Haoxu Wang · Bajian Xiang · Jiawei Jin · Cheng Wen · Han Zhao · Xiangang Li · … 等 1 人

**机构**：阿里巴巴 · 清华大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做 TTS 对齐、RLHF 奖励模型与语音质量评价的研究者阅读。建议通读，重点看 §3 双向合成偏好构造流程与 §4 的 pairwise 微调细节，以及表 2 中 ExpCritic-Eval 的 AUC 对比和 SeedTTS-Eval 的人工胜率实验；可先复现合成管线再评估奖励模型泛化性。

## 🌍 研究背景

TTS 的 RL 后训练已能对齐人类偏好，但表现力维度仍缺可靠奖励信号。现有做法依赖昂贵的人工偏好标注，或直接用通用音频 LLM 打分，后者与人类判断相关性不足、跨任务泛化差。核心痛点是缺少大规模、无标注的表现力对比对，以及缺少可部署为奖励模型的评判器。本文要解决两个问题：能否自动构造表现力偏好数据来增强人工标注并训练可靠 judge，以及该 judge 能否作为奖励模型驱动 GRPO 提升 TTS 表现力。

## 💡 核心创新

1. 双向合成管线：flat↔expressive 重合成，保持文本与音色
2. 合成对比对增强人工标注，无需额外标注成本
3. 基于音频 LLM 的 pairwise 建模微调 judge
4. ExpCritic 作为 GRPO 奖励模型接入 CosyVoice 3

## 🏗️ 模型架构

输入为成对语音及其文本，经双向合成管线生成 flat 与 expressive 的对比样本（保持文本内容与说话人音色不变），与人工标注偏好数据混合。主干为音频大语言模型，采用 pairwise 建模方式微调：将两段语音的音频 token 与文本拼接输入，输出偏好判别分数，作为表现力评判器。部署阶段该模型作为奖励模型，为 CosyVoice 3 的 GRPO 后训练提供标量奖励，引导生成更具表现力的语音。摘要未给出参数量。

## 📚 数据集

- ExpCritic-Eval（评估，表现力偏好判别 AUC）
- SeedTTS-Eval（评估，人工表现力胜率与内容/音色保持）
- 人工标注偏好数据（训练，与合成对比对混合）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| AUC | ExpCritic-Eval | 最佳基线（未具名） | **82.25%** | +7.14% |
| 人类表现力胜率 | SeedTTS-Eval | CosyVoice 3 基线 | **59.2%–76.5%** | 胜率区间 |

ExpCritic 在 ExpCritic-Eval 上达到 82.25% AUC，较最佳基线提升 7.14%，并在相关感知任务上表现良好泛化。作为 GRPO 奖励模型接入 CosyVoice 3 后，在 SeedTTS-Eval 上取得 59.2%–76.5% 的人类表现力胜率，同时内容准确性与说话人音色与基线相当。摘要未给出消融实验、推理延迟或参数量等效率指标。

## 🎯 结论与影响

最强结论是双向合成偏好增强可低成本训练出与人类对齐的表现力 judge，并可直接作为 RL 奖励模型提升 TTS 表现力。该工作为 TTS 表现力对齐提供了可复用的奖励建模范式，后续研究可将其扩展到韵律、情感等维度。工业上可降低人工偏好标注成本，用于 TTS 后训练流水线。

## ⚠️ 局限与未解决问题

摘要未报告消融实验（合成对比例、pairwise 与 pointwise 对比）、推理延迟与参数量，奖励模型可能存在合成数据偏差；人工胜率区间较宽，缺少统计显著性与跨说话人/跨语言泛化验证；内容与音色仅称 comparable，未给具体 WER/SIM 数值。

## 🔗 开源资源

- **代码**：<https://github.com/QwenAudio/FunResearch/tree/main/ExpCritic>

---

<div class="paper-footer"><span>评分：7.8</span><span>原始：7.8</span><a href="/audio-paper-daily/posts/2026-12-24/">← 返回 2026-12-24 速递</a></div>
