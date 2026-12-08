---
title: "Plan, Then Dance: Editable Energy Allocation for Music-Driven Dance Generation"
date: 2026-12-08T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音乐生成"]
summary: "提出EnergyDance，先采样可编辑的能量计划再生成舞蹈动作，使能量分配更接近真实舞蹈且支持用户按身体部位与时间段编辑。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">6.8</div>
<div class="score-stars">★★★☆☆</div>
<div class="score-tier">中等</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音乐生成</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#音乐驱动舞蹈生成</span> <span class="tag-pill tag-pill-soft">#能量规划</span> <span class="tag-pill tag-pill-soft">#可控生成</span> <span class="tag-pill tag-pill-soft">#运动生成</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.10289</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-07</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.10289" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.10289" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出EnergyDance，先采样可编辑的能量计划再生成舞蹈动作，使能量分配更接近真实舞蹈且支持用户按身体部位与时间段编辑。
</div>

## 👥 作者与机构

**Yangyang Cai** ¹ · Yifei Zhu · Mingyi Shi · Miao Cheng · Taku Komura · Yoshifumi Kitamura

**机构**：香港大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做音乐驱动动作生成、可控生成的研究者阅读。值得通读，重点看 §3 的 Energy Planner 与 Plan-Modulated Generator 设计，以及表 2 的 kinetic FID 与能量指标对比；若关注可控性，细读用户编辑实验部分。

## 🌍 研究背景

音乐驱动舞蹈生成此前以扩散或自回归模型直接由音乐映射到动作序列（如 FineDance 上的基线方法），动作能量分配是隐式的：生成舞蹈的能量低于真实舞蹈、在身体各部位分布失真、歌曲内波动不足。用户无法直接控制能量在身体与时间上的分配。本文要解决的是把能量分配显式化、可编辑化，并让生成器忠实实现该计划。

## 💡 核心创新

1. 将关节旋转能量在短时片段上的分配显式化为可编辑能量计划
2. 统一 Energy Planner 支持从音乐采样计划或由用户粗粒度预算补全
3. Plan-Modulated Generator 以计划为条件生成动作
4. 可微 Compatible-Root Layer 保持根节点与支撑脚协调

## 🏗️ 模型架构

输入为音乐特征与（可选）用户粗粒度能量预算；Energy Planner 采样或补全出每个关节在短时片段上的旋转能量计划，计划可累加为身体部位、段落或整段舞蹈的预算；Plan-Modulated Generator 以该计划为调制条件生成动作序列，输出关节旋转与根轨迹；其中可微 Compatible-Root Layer 在训练中约束根节点与支撑脚的一致性。摘要未给出参数量。

## 📚 数据集

- FineDance（训练与评估）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| kinetic FID | FineDance | 最佳基线（数值未给出） | **优于最佳基线一半以上** | kinetic FID 减半以上 |
| 位置能量相对真实舞蹈比例 | FineDance | 三个近期基线 ≤79% | **90%** | +11% 以上 |

在 FineDance 上，EnergyDance 的 kinetic FID 不到最佳基线的一半，生成舞蹈的位置能量达到真实舞蹈的 90%，而三个近期基线最多 79%；歌曲内能量波动也更接近真实舞蹈。用户可按时间与身体部位编辑计划，生成动作能跟随编辑。摘要未给出消融与效率指标。

## 🎯 结论与影响

最强结论是把能量分配从隐式变为显式可编辑计划后，生成舞蹈的能量统计显著逼近真实舞蹈。这为可控舞蹈生成提供了新接口，后续工作可在此基础上做细粒度风格与体力约束控制；工业上可用于编舞工具中按段落与部位调节动作强度。

## ⚠️ 局限与未解决问题

仅在 FineDance 单一数据集评估，跨数据集泛化未知；摘要未报告推理延迟与参数量；kinetic FID 基线具体数值缺失，对比不够透明；用户编辑实验的定量指标与主观评价未在摘要中体现。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-08/">← 返回 2026-12-08 速递</a></div>
