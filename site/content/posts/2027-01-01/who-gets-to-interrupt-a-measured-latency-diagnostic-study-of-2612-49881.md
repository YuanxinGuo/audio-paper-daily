---
title: "Who Gets to Interrupt? A Measured-Latency Diagnostic Study of Simulated Audio-Visual Manipulation"
date: 2027-01-01T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音分离"]
summary: "在ManiSkill3仿真中把实测GPU推理延迟计入指令可用时间，比较原生音视频策略与模块化语音分离级联在机器人中断任务上的表现。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero hero-focus">
<div class="hero-score">
<div class="score-num">6.8</div>
<div class="score-stars">★★★☆☆</div>
<div class="score-tier">中等</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音分离</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音分离</span> <span class="tag-pill tag-pill-soft">#音视频策略</span> <span class="tag-pill tag-pill-soft">#延迟诊断</span> <span class="tag-pill tag-pill-soft">#机器人仿真</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.49881</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-31</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.49881" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.49881" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>在ManiSkill3仿真中把实测GPU推理延迟计入指令可用时间，比较原生音视频策略与模块化语音分离级联在机器人中断任务上的表现。
</div>

## 👥 作者与机构

**Shengzhe Fan** ¹

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做语音分离系统落地、实时推理延迟评估与机器人交互的研究者读。值得浏览而非通读：先看§3的MidMotion延迟计费机制与表1的108对episode结果，再看Suite 3A真实录音与canary-halt偏差说明；注意单种子、四合成说话人，结论外推需谨慎。

## 🌍 研究背景

机器人听到人声或拍手时需要中断当前动作，但推理延迟会占用物理执行时间，使指令在旧命令下被延迟执行。此前音视频策略（如GRPO训练的native policy）与模块化语音分离级联各有优劣，但缺少在统一延迟约束下的公平对比。本文提出MidMotion诊断框架，把实测同步GPU延迟直接计入指令可用性，系统比较两类范式在重叠语音、单说话人、真实录音等条件下的失效模式。

## 💡 核心创新

1. MidMotion：50 Hz ManiSkill3仿真诊断框架，将实测GPU延迟计入指令可用时间
2. MOD-SEP-FB：预训练专家分离+回退级联，仅用训练集校准
3. 配对t检验与Holm校正的严格成功统计，含95% CI
4. 离线反事实anchor-swap探针与clean control对照，界定两类范式边界

## 🏗️ 模型架构

输入为仿真环境中的音视频观测（机器人臂运动状态、麦克风音频、视觉帧），以50 Hz同步步进。两条对比路径：其一为冻结的原生音视频策略GRPO-V4，直接输出中断/继续动作；其二为模块化级联MOD-SEP-FB，先经预训练语音分离专家处理重叠语音，分离失败时回退到未分离的MOD-CAS，再由启发式检测器（拍手/咳嗽）触发中断。推理延迟按实测同步GPU时间从指令可用窗口中扣除。摘要未给出参数量。

## 📚 数据集

- ManiSkill3仿真环境（训练/评估，50 Hz闭环，108对episode）
- 四个留出合成说话人（Suite 1-2评估）
- 真实录音Suite 3A（零重调评估，含混合操作员语音与拍手/咳嗽）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| strict success | Suite 1-2（108对episode） | GRPO-V4 76/108 (70.37%) | **MOD-SEP-FB 92/108 (85.19%)** | +14.81 pp (95% CI [+5.12, +24.51], Holm p=0.0092) |
| strict success | Suite 1-2（108对episode） | MOD-CAS 88/108 | **MOD-SEP-FB 92/108** | +3.70 pp (p=0.3482, 不显著) |
| exact pair accuracy | 离线anchor-swap探针 | clean control 79.2-87.5% | **19.4-33.3%** | 小规模微调下停滞 |
| 混合切换成功 | Suite 3A真实录音 | hybrid cocktail switches 5/18 | **modular separation 14/18** | +9/18 |
| 咳嗽误暂停 | Suite 3A真实录音 | native policies 2/3 | **modular 0/3** | -2/3 |

摘要给出配对统计：MOD-SEP-FB相对GRPO-V4提升14.81 pp且Holm校正显著；但相对未分离MOD-CAS仅+3.70 pp不显著，说明增益主要来自分离专家而非回退机制。单说话人episode原生策略领先（51-53/54 vs 48/54）。离线anchor-swap探针在干净对照79.2-87.5%下仅19.4-33.3%精确配对，被登记为INTERMEDIATE。真实拍手场景模块化启发式检测0/9触发，原生策略8/9-9/9提前暂停。

## 🎯 结论与影响

最强结论是：在延迟计费约束下，预训练分离专家级联在重叠语音场景显著优于冻结原生策略，但两类范式各有失效区间，不存在干净赢家。这提示后续研究应把推理延迟纳入闭环评估而非只看离线指标；工业落地时需按场景（重叠语音vs单说话人vs真实拍手）选择范式，并警惕启发式检测器在真实录音上的失效。

## ⚠️ 局限与未解决问题

单种子冻结checkpoint、仅四个合成说话人，统计功效有限；Suite 3A存在GPU-1 canary-halt偏差；拍手场景模块化检测0/9触发，作者也承认与通用脉冲制动难以区分；缺少推理延迟绝对值与参数量报告，未与端到端分离模型（如SepFormer/BSRNN）对比。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：5.8</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2027-01-01/">← 返回 2027-01-01 速递</a></div>
