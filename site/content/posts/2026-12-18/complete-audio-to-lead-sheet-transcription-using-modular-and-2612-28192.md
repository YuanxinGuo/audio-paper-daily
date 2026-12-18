---
title: "Complete audio-to-lead-sheet transcription using modular and end-to-end approaches on the new SheetSage-A2LS dataset"
date: 2026-12-18T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音乐转录"]
summary: "提出音频到完整简谱（旋律、和弦、歌词）的A2LS任务，发布5919段数据集，并对比模块化与端到端两种方案。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音乐转录</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#音乐转录</span> <span class="tag-pill tag-pill-soft">#歌词转录</span> <span class="tag-pill tag-pill-soft">#数据集构建</span> <span class="tag-pill tag-pill-soft">#强制对齐</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.28192</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-17</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.28192" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.28192" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出音频到完整简谱（旋律、和弦、歌词）的A2LS任务，发布5919段数据集，并对比模块化与端到端两种方案。
</div>

## 👥 作者与机构

**Alexandre D'Hooge** ¹ · Eoin Cummins · Zhongyi Huang · Benjamin Honeray Lee · Yaolong Ju

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合音乐信息检索（MIR）与歌词对齐方向研究者阅读。值得通读，重点看§3的模块化流水线设计与§4的端到端模型对比，以及表2中SER分解结果；可先看数据集构建与标注流程一节，评估其标注质量与可复现性。

## 🌍 研究背景

现有音乐转录系统多只处理单一子任务：旋律/和弦转录（如基于CRNN或Transformer的AMT模型）或歌词转录，尚无系统能一次性输出含旋律记谱、和弦与音节对齐歌词的完整lead sheet。模块化拼接存在误差累积与音节-音符对齐困难，端到端方案又缺少配对数据。本文定义A2LS任务并构建首个配对数据集以填补该空白。

## 💡 核心创新

1. 定义A2LS完整lead sheet转录任务与SER评测指标
2. 构建SheetSage-A2LS数据集：5919段、37.5小时真实录音配对lead sheet
3. 模块化流水线：AMT+歌词转录+强制对齐+音节到音符映射
4. 端到端模型直接输出完整lead sheet并与模块化方案对比

## 🏗️ 模型架构

模块化方案：音频先经音频到乐谱转录模型输出旋律音符与和弦，同时用歌词转录模型得到文本，再通过强制对齐获得音节时间戳，最后经音节到音符映射模块将歌词音节绑定到旋律音符，拼接成完整lead sheet。端到端方案：以音频特征为输入，直接联合预测旋律记谱、和弦序列与音节对齐歌词。摘要未给出具体主干网络名与参数量。

## 📚 数据集

- SheetSage-A2LS（训练/评估，5919段流行音乐片段，37.5小时真实录音与对应lead sheet）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| Total Symbol Error Rate (SER) | SheetSage-A2LS | 无（首个基准） | **19.81%** | 首个基准 |

摘要仅报告最优模块化流水线取得19.81%总符号错误率，并称其为完整A2LS的首个基准；未给出端到端模型的具体数值、各子任务（旋律/和弦/歌词）的分解SER，也未报告消融实验与推理效率。

## 🎯 结论与影响

本文最强结论是模块化流水线在完整lead sheet转录上优于端到端方案，并建立19.81% SER的首个基准。该任务定义与数据集有望推动MIR中多任务联合转录与歌词对齐研究，对卡拉OK、伴奏生成等应用有潜在价值。

## ⚠️ 局限与未解决问题

仅报告总SER，缺少旋律/和弦/歌词分项指标与消融；端到端模型结果未量化；数据集为流行音乐，风格覆盖有限；未报告推理延迟与模型规模；19.81% SER仍偏高，实用距离明显。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-18/">← 返回 2026-12-18 速递</a></div>
