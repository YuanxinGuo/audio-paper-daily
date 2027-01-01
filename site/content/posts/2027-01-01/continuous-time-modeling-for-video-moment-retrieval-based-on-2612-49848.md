---
title: "Continuous Time Modeling for Video Moment Retrieval based on Multimodal Large Language Model"
date: 2027-01-01T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#视频时刻检索"]
summary: "用专用时间 token 与 Time Decoder/Encoder 替代离散时间戳文本生成，实现 MLLM 视频时刻检索的连续时间预测。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">5.8</div>
<div class="score-stars">★★★☆☆</div>
<div class="score-tier">中等</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#视频时刻检索</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#多模态大语言模型</span> <span class="tag-pill tag-pill-soft">#连续时间建模</span> <span class="tag-pill tag-pill-soft">#时间回归</span> <span class="tag-pill tag-pill-soft">#视频理解</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.49848</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-31</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.49848" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.49848" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>用专用时间 token 与 Time Decoder/Encoder 替代离散时间戳文本生成，实现 MLLM 视频时刻检索的连续时间预测。
</div>

## 👥 作者与机构

**Takehiro Imamura** ¹ · Tatsuya Komatsu · Hokuto Munakata · Tomoki Toda

**机构**：名古屋大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做多模态大模型时序定位与结构化输出建模的研究者。建议通读，重点看特殊 token 设计与 Time Encoder/Decoder 的接口细节，以及 §4 中不同 token 设计的消融对比；可先看方法图与消融表，再决定是否复现。

## 🌍 研究背景

视频时刻检索（VMR）需根据自然语言查询定位视频中的时间段。此前基于 MLLM 的方法把时间戳当作离散文本 token 自回归生成，存在数值结构被破坏、时间精度受 token 化粒度限制、难以用回归损失直接优化等问题。本文要解决的是如何在 MLLM 自回归框架内直接表示并预测连续时间，同时保持与语言生成流程的兼容。

## 💡 核心创新

1. 用专用时间 token 替代时间戳文本 token
2. Time Decoder 直接回归连续时间值
3. Time Encoder 将连续时间映射回 MLLM 表示空间
4. 支持时间回归损失显式优化
5. 系统分析不同特殊 token 设计策略

## 🏗️ 模型架构

输入为视频特征与自然语言查询，经 MLLM 主干进行自回归生成；当需要输出时间时，模型生成一个特殊时间 token，其隐藏状态送入专用 Time Decoder 直接预测连续起止时间；Time Encoder 则将连续时间值映射到 MLLM 的表示空间，使时间信息可在自回归序列中无缝参与后续生成。训练时除语言建模损失外，加入时间回归损失对连续时间显式优化。摘要未给出参数量与具体主干型号。

## 📚 数据集

- 多个 VMR 基准（评估，摘要未列具体名称与规模）

## 📊 实验结果

摘要仅称在多个基准上相对离散时间基线取得一致提升，并分析了替代特殊 token 设计及有效策略，但未给出具体指标数值、数据集名称或消融数字，无法量化提升幅度。

## 🎯 结论与影响

本文最强结论是：在 MLLM 框架内用专用 token 加 Time Encoder/Decoder 做连续时间建模，可稳定优于离散时间戳生成基线。该思路对时序定位、结构化数值输出类多模态任务有参考价值，也提示工业系统中时间定位精度可通过回归头而非文本解码提升。

## ⚠️ 局限与未解决问题

摘要未报告具体数据集、指标数值与参数量，缺少与强 VMR 专用模型的对比；连续时间回归与语言生成的联合训练权重、推理延迟、时间精度上界均未说明；特殊 token 设计分析的具体结论也需正文核实。

---

<div class="paper-footer"><span>评分：5.8</span><span>原始：5.8</span><a href="/audio-paper-daily/posts/2027-01-01/">← 返回 2027-01-01 速递</a></div>
