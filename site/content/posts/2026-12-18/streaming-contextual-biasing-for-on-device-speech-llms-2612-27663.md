---
title: "Streaming Contextual Biasing for On-Device Speech LLMs"
date: 2026-12-18T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音识别"]
summary: "面向可穿戴端侧的小型流式语音LLM，用偏置SFT+RL与top-k检索实现千条列表上下文偏置，WER相对降10%。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">7.2</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音识别</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#上下文偏置</span> <span class="tag-pill tag-pill-soft">#流式语音大模型</span> <span class="tag-pill tag-pill-soft">#端侧推理</span> <span class="tag-pill tag-pill-soft">#强化学习</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.27663</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-16</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.27663" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.27663" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>面向可穿戴端侧的小型流式语音LLM，用偏置SFT+RL与top-k检索实现千条列表上下文偏置，WER相对降10%。
</div>

## 👥 作者与机构

**Mohammad Sadegh Rasooli** ¹ · Chao-Wei Huang · Suwon Shon

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做端侧ASR、上下文偏置与语音LLM推理优化的研究者阅读。建议通读，重点看偏置感知RL的奖励设计与top-k检索的逐解码步实现，并核对表2中1000条列表下的WER与实体词错误率对比。

## 🌍 研究背景

Prompt-based contextual biasing 把联系人、专名列表放进 speech LLM 的 prompt，可提升 ASR 对实体词的识别，但现有模型参数量大、长列表下注意力开销高，难以部署到可穿戴设备。已有工作多依赖大模型或离线重打分，缺少在小型流式模型上同时兼顾准确率与推理效率的方案。本文要解决的是：在端侧小模型上，面对上千条含大量干扰项的列表，如何既提升实体词识别又不显著拖慢解码。

## 💡 核心创新

1. 偏置感知RL：奖励正确列表项、惩罚错误项，配合混合干扰项的偏置SFT
2. batch-shared lists：训练时多条语音共享同一列表，降低列表编码开销
3. masked list attention：仅少数decoder层可见列表，减少注意力计算
4. train-free per-step top-k检索：每解码步只保留最匹配条目

## 🏗️ 模型架构

输入为流式语音特征与候选实体列表；语音侧经小型流式 speech LLM 编码，列表侧经共享列表编码后，通过 masked list attention 仅在少数 decoder 层注入列表信息；解码每步用无训练的 top-k 检索筛出最匹配条目再参与注意力，输出为带实体偏置的文本序列。训练分两阶段：先做混合真实体与大量干扰项的偏置 SFT，再做偏置感知 RL。端侧以 4-bit 权重量化部署。

## 📚 数据集

- 六个公开测试集（评估，含1000条实体列表）
- 非公开测试集（评估，使用用户联系人列表）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| WER（相对） | 六个公开测试集 | non-biasing baseline | **相对降低 10%** | -10% |
| entity-word error（相对） | 六个公开测试集 | non-biasing baseline | **相对降低 69%** | -69% |
| WER（相对） | 非公开测试集（联系人列表） | non-biasing baseline | **相对降低 46%** | -46% |
| 每解码步速度 | 端侧 4-bit 推理 | attend 全列表 | **top-k 检索** | 1.9x 更快 |

摘要报告：1000条列表下六个公开测试集WER相对降10%、实体词错误降69%；非公开联系人列表测试集WER相对降46%。端侧4-bit权重下top-k检索使每步解码比全列表注意力快1.9倍；无列表时与未用列表训练的模型WER差距在0.2以内。摘要未给出具体绝对WER数值与消融细节。

## 🎯 结论与影响

最强结论是：小型流式 speech LLM 通过偏置SFT+RL与逐解码步top-k检索，可在千条列表下同时获得显著WER下降与端侧加速。该组合对端侧上下文偏置研究有直接参考价值，也说明无列表退化可控，利于可穿戴ASR落地。

## ⚠️ 局限与未解决问题

摘要未给出绝对WER、模型参数量与延迟绝对值；非公开测试集不可复现；缺少各模块（RL、masked attention、top-k）的消融数据；top-k检索在列表高度相似实体时的召回风险未讨论；未报告内存占用与功耗。

---

<div class="paper-footer"><span>评分：7.2</span><span>原始：7.2</span><a href="/audio-paper-daily/posts/2026-12-18/">← 返回 2026-12-18 速递</a></div>
