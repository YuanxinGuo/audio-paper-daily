---
title: "DuplexWorld-Omni: Live benchmarking of full-duplex audio-visual agents on everyday tasks"
date: 2026-12-10T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#多模态基准评测"]
summary: "提出DuplexWorld-Omni，360个三阶段任务、五个仿真环境，评测全双工音视频智能体的实时感知与工具使用能力。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#多模态基准评测</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#全双工交互</span> <span class="tag-pill tag-pill-soft">#音视频感知</span> <span class="tag-pill tag-pill-soft">#基准评测</span> <span class="tag-pill tag-pill-soft">#智能体</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.14354</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-09</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.14354" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.14354" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出DuplexWorld-Omni，360个三阶段任务、五个仿真环境，评测全双工音视频智能体的实时感知与工具使用能力。
</div>

## 👥 作者与机构

**Aryan Vijay Bhosale** ¹ · Kaousheik Jayakumar · Harshit Rajgarhia · Akhil Pothanapalli · Ramani Duraiswami · Abhishek Mukherji · Dinesh Manocha

**机构**：马里兰大学 · 约翰霍普金斯大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做多模态智能体、全双工对话系统、音视频感知评测的研究者阅读。值得通读，重点看 §3 任务与环境设计、§4 三类音频/视觉线索定义，以及表 2 的 9 系统对比；若只关心语音侧，可先看音频线索完成率与级联基线分析。

## 🌍 研究背景

个人 AI 助手需在与用户持续对话的同时感知环境变化，但现有基准多在静态、离线、单轮设定下评测，缺少环境随智能体动作演化、且需同时处理音视频流的全双工评测。τ²-bench 等工具使用基准不含流式视频与实时音频感知，语音对话基准又缺少交互式环境与任务闭环。本文要解决的是：如何在一个动作会改变后续事件的环境中，系统评测全双工音视频智能体的感知与工具使用。

## 💡 核心创新

1. 构建 360 个三阶段任务、覆盖五个仿真环境的全双工音视频基准
2. 在 τ²-bench 上扩展流式视频与交互式仿真环境
3. 设计三类音频线索与三类视觉线索，要求区分相关事件与干扰项
4. 开展 9 系统、1133 小时实时音视频评测

## 🏗️ 模型架构

基准而非单一模型：以 τ²-bench 为骨架，扩展为支持流式视频输入与可交互仿真环境。每个环境提供实时音频流与视频帧，智能体需在对话进行中调用工具并响应线索。任务分三阶段，每阶段含音频与视觉线索各若干，需从干扰项中识别相关事件。评测对象为 9 个系统，包括闭源级联音视频语音系统等，按任务完成率、音频线索处理率、正视觉线索处理率等指标统计。摘要未给出参数量。

## 📚 数据集

- DuplexWorld-Omni 自建基准（评估，360 任务、5 环境）
- τ²-bench（框架基础，扩展使用）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| 三阶段任务全完成率 | DuplexWorld-Omni | 其他 8 个系统（未给具体值） | **最强闭源级联基线 31.7%** | — |
| 用户音频线索处理率 | DuplexWorld-Omni | 其他系统（未给具体值） | **49.0%** | — |
| 正视觉线索处理率 | DuplexWorld-Omni | 其他系统（未给具体值） | **32.6%** | — |

摘要报告最强闭源级联音视频语音系统仅 31.7% 任务完成三阶段，音频线索处理 49.0%、正视觉线索 32.6%，说明现有系统在全双工音视频感知与任务闭环上均明显不足。评测覆盖 9 个系统、1133 小时实时音视频，但摘要未给出各系统逐项数值与消融，具体差距需看正文表格。

## 🎯 结论与影响

最强系统也仅完成约三成任务，表明全双工音视频智能体在实时感知与任务执行上仍有大缺口。该基准为多模态智能体评测提供了可交互、动作影响环境的测试床，后续研究可据此定位感知与工具调用瓶颈；工业上对语音助手与具身/车载助手的能力评估有参考价值。

## ⚠️ 局限与未解决问题

基准为仿真环境，与真实声学与视觉分布存在差距；摘要未报告推理延迟、各系统逐项结果与线索消融；任务与线索设计可能引入构造偏差；未说明人类上限或标注一致性。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-10/">← 返回 2026-12-10 速递</a></div>
