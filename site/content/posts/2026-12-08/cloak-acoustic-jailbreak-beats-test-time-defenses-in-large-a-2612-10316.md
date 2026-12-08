---
title: "Cloak: Acoustic Jailbreak Beats Test-Time Defenses in Large Audio-Language Models"
date: 2026-12-08T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频对抗攻击"]
summary: "提出行为声学斗篷 Cloak，用目标续写损失与行为损失优化对抗扰动，在四种测试时防御下对三个 LALM 保持较高攻击成功率。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音频对抗攻击</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#音频语言模型</span> <span class="tag-pill tag-pill-soft">#对抗攻击</span> <span class="tag-pill tag-pill-soft">#越狱攻击</span> <span class="tag-pill tag-pill-soft">#鲁棒性</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.10316</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-07</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner"><div class="oc-headline"><span class="oc-pulse"></span><span class="oc-title">本论文已开源</span><span class="oc-hint">点击下方卡片直达对应资源</span></div><div class="oc-grid"><a class="oc-chip oc-chip-code" href="https://github.com/snooow1029/cloak" target="_blank" rel="noopener"><span class="oc-icon">💻</span><span class="oc-text"><span class="oc-label">代码仓库</span><span class="oc-sub">snooow1029/cloak</span></span></a></div></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.10316" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.10316" target="_blank" rel="noopener">📑 PDF</a><a class="rsrc rsrc-code" href="https://github.com/snooow1029/cloak" target="_blank" rel="noopener">💻 代码</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出行为声学斗篷 Cloak，用目标续写损失与行为损失优化对抗扰动，在四种测试时防御下对三个 LALM 保持较高攻击成功率。
</div>

## 👥 作者与机构

**Jia-Kai Dong** ¹ · Zhao Xu · Tong Xie · Neiv Gupta · Cho-Jui Hsieh · Hung-yi Lee

**机构**：台湾大学 · 加州大学洛杉矶分校

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做大模型安全、音频对抗鲁棒性的研究者阅读。若关注 LALM 安全评测协议可通读；若只关心语音增强/分离则价值有限。建议先看 §3 的 Cloak 损失设计与 §4 的防御迁移实验表，重点核对 log-Mel 与波形空间、固定区域与全句扰动的对比。

## 🌍 研究背景

基于优化的声学越狱攻击在无防御的大音频语言模型（LALM）上成功率很高，但此前工作多在无防御设定下评测，攻击在测试时防御下的迁移性不清楚。已有声学扰动攻击（如波形域优化）一旦引入防御便大幅失效，缺乏对防御鲁棒的攻击设计，也缺少对扰动空间（波形 vs log-Mel）与扰动区域影响的系统分析。本文要解决的是：在只针对无防御模型优化、冻结后跨防御评测的协议下，如何设计仍能迁移的声学越狱攻击。

## 💡 核心创新

1. 目标续写损失：鼓励模型输出固定肯定回复
2. 行为损失：将隐表示拉向由拒绝/顺从样本校准的顺从区域
3. 系统比较波形 vs log-Mel 空间与固定区域 vs 全句扰动对防御迁移的影响

## 🏗️ 模型架构

输入为语音波形，可分别在波形域或 log-Mel 特征域施加扰动。攻击优化目标由两部分组成：目标续写损失促使模型生成固定的肯定式回复，行为损失约束模型隐层表示靠近从拒绝样本与顺从样本校准出的顺从区域中心。扰动可施加于固定尺寸区域或整句。优化仅针对无防御的 LALM 进行，得到扰动后冻结，再在四种测试时防御与三个 LALM 上直接评测，不做自适应。摘要未给出参数量。

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| 平均 ASR（四种防御平均） | Qwen2-Audio | 最强先前基线 | **64.5%** | +21.9 pp |
| 平均 ASR（四种防御平均） | Kimi-Audio | 最强先前基线 | **79.4%** | +42.2 pp |
| 平均 ASR（四种防御平均） | Qwen2.5-Omni | 最强先前基线 | **40.1%** | +11.4 pp |

在冻结扰动、跨四种测试时防御的协议下，Cloak（log-Mel）在三个 LALM 上取得最高平均 ASR：Qwen2-Audio 64.5%、Kimi-Audio 79.4%、Qwen2.5-Omni 40.1%，相对各模型最强先前基线分别提升 21.9、42.2、11.4 个百分点。摘要还指出扰动空间与区域选择显著影响防御迁移，但未给出消融数值与推理开销。

## 🎯 结论与影响

最强结论是：在 log-Mel 特征上直接写入扰动的 Cloak 能在多种测试时防御下保持较高越狱成功率，说明现有防御对行为级声学攻击仍不足。这会推动 LALM 安全评测采用跨防御迁移协议，并提示工业部署需在特征层与行为层同时加固。

## ⚠️ 局限与未解决问题

评测仅覆盖三个 LALM 与四种防御，防御集合可能不全；log-Mel 直接写入假设有特征级访问权限，实际部署可达性存疑；摘要未报告扰动可感知度、推理延迟与消融数值，也缺少自适应防御下的表现。

## 🔗 开源资源

- **代码**：<https://github.com/snooow1029/cloak>

---

<div class="paper-footer"><span>评分：6.0</span><span>原始：6.0</span><a href="/audio-paper-daily/posts/2026-12-08/">← 返回 2026-12-08 速递</a></div>
