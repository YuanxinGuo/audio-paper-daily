---
title: "A 60.6 mW 0.386 mm^2 Automatic Speech Recognition Accelerator with K/V Local Token Merging and Phase-Aware Scheduling"
date: 2027-01-01T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音识别"]
summary: "面向边缘设备的 Whisper-Base ASR 加速器，用 K/V 局部 token 合并与相位感知调度降低算力与访存。"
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
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音识别</span> <span class="tag-pill tag-pill-soft">#模型压缩</span> <span class="tag-pill tag-pill-soft">#硬件加速器</span> <span class="tag-pill tag-pill-soft">#Transformer</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.50550</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-31</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.50550" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.50550" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>面向边缘设备的 Whisper-Base ASR 加速器，用 K/V 局部 token 合并与相位感知调度降低算力与访存。
</div>

## 👥 作者与机构

**Tseng-Jen Li** ¹ · Tian-Sheuan Chang

**机构**：阳明交通大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做 ASR 模型压缩与边缘推理加速的硬件/算法联合设计研究者阅读。值得通读，重点看 KV-LTM 的 token 合并准则与相位感知调度如何实现中间数据转发，以及表 2 的能效/面积对比；可先看 §3 算法与 §4 硬件架构。

## 🌍 研究背景

Transformer 类 ASR（如 Whisper）精度高，但部署到边缘设备受限于矩阵乘算量与数据搬运。已有工作多从量化、剪枝或专用加速器角度压缩模型，但往往忽略 Q/K/V 输入对扰动的敏感度差异，且权重与中间激活的外部访存开销大。本文针对 Whisper-Base 提出算法与硬件协同优化，目标是在几乎不损失识别性能的前提下降低算力与 DRAM 访问。

## 💡 核心创新

1. KV-LTM：仅在 K/V 投影输入上做 16-token 局部窗口 token 合并，保留敏感的 Q 输入
2. 相位感知调度：KV-LTM 阶段双矩阵乘引擎并行，其余阶段流水，实现引擎间中间数据转发
3. 多计算块权重共享实现空间数据复用，降低权重搬运
4. 16nm 实现 60.6 mW、0.386 mm²，系统级 44.7 us/token、5.87 uJ/token

## 🏗️ 模型架构

输入为 Whisper-Base 的音频特征序列，经 Transformer 编码器/解码器中的 Q/K/V 投影与注意力矩阵乘。算法侧在 K、V 投影前对 16-token 局部窗口内 token 做合并（KV-LTM），Q 投影保持原始输入。硬件侧包含两个矩阵乘引擎，由相位感知调度器控制：KV-LTM 阶段两引擎并行处理 K/V，其余阶段以流水方式交替执行并直接转发中间结果，避免写回外部存储；每个引擎内多个计算块共享权重以复用数据。最终输出 ASR token 序列。

## 📚 数据集

- Whisper-Base 软件模型（性能基线对比）
- 30 秒音频窗口（系统级延迟与能耗评估）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| 功耗 | 16nm 实现 @1GHz | 先前工作（未给出具体值） | **60.6 mW** | — |
| 核心面积 | 16nm 实现 | 先前工作（未给出具体值） | **0.386 mm²** | — |
| 延迟 | 30s 音频窗口（含 DRAM） | — | **44.7 us/token** | — |
| 能耗 | 30s 音频窗口（含 DRAM） | — | **5.87 uJ/token** | — |

摘要仅给出绝对指标：16nm、1GHz 下 60.6 mW、0.386 mm²，系统级含 DRAM 为 44.7 us/token 与 5.87 uJ/token，并称相对软件 Whisper-Base 性能损失可忽略、能效与面积效率优于先前工作。未给出 WER 具体数值、KV-LTM 合并率与消融数据，对比基线数值也需查正文表格。

## 🎯 结论与影响

最强结论是 KV-LTM 与相位感知调度可在几乎不损精度下显著降低 ASR 加速器的算力与访存开销。该工作为 Transformer ASR 的边缘部署提供了算法-硬件协同范式，对后续 token 合并与数据流调度研究有参考价值，也说明低功耗端侧语音识别具备工程可行性。

## ⚠️ 局限与未解决问题

摘要未报告 WER 具体数值与 KV-LTM 的消融，性能损失“可忽略”缺乏量化；仅验证 Whisper-Base 单一模型，未覆盖更大模型或流式场景；缺少与量化/剪枝类加速器的公平对比及推理延迟分解。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2027-01-01/">← 返回 2027-01-01 速递</a></div>
