---
title: "Imagining: Text-Only Training for Streaming Omni-Modal Interaction"
date: 2026-12-24T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#多模态交互"]
summary: "提出 Imagining：仅用文本描述模拟多模态流，训练流式全模态交互模型决定回复或沉默。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#多模态交互</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#流式交互</span> <span class="tag-pill tag-pill-soft">#全模态模型</span> <span class="tag-pill tag-pill-soft">#文本训练</span> <span class="tag-pill tag-pill-soft">#Qwen3-Omni</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.38500</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-23</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.38500" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.38500" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出 Imagining：仅用文本描述模拟多模态流，训练流式全模态交互模型决定回复或沉默。
</div>

## 👥 作者与机构

**Haolin He** ¹ · Zheqi Dai · Yuan Feng · Kexin Huang · Yudi Shi · Qi Chen · Dongchao Yang · Ziyue Jiang · … 等 4 人

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做流式多模态交互、全模态 LLM 训练数据稀缺方向的研究者。值得通读，重点看 §3 的 Imagining 训练流程与 §4 的六个 benchmark 对比表，并关注推理时移除指令后真实音视频编码器是否对齐。

## 🌍 研究背景

流式全模态交互模型需逐块处理音视频并决定回复或沉默，但带精确时间标注的流式多模态数据极难获取：用户提问可能远早于可回答时刻，单次查询也可能触发多次回复。现有开源 SOIM 多依赖稀缺的真实音视频交互录制，训练数据规模与场景覆盖受限。本文要解决的是在缺少多模态流式标注数据时，如何训练模型学会长时沉默与主动回复。

## 💡 核心创新

1. Imagining：用连续文本块“想象”多模态流进行训练
2. 每块配对目标回复或 silence marker，学习沉默决策
3. 推理时移除指令，复用原始音视频编码器
4. 将 turn-based Qwen3-Omni 微调为流式 SOIM

## 🏗️ 模型架构

输入为连续文本块描述（训练时）或真实音视频 chunk（推理时），经原始多模态编码器送入 Qwen3-Omni 的语言组件。训练阶段通过 Imagining 指令让模型从文本块想象多模态流，每个 chunk 对应一个目标回复或 silence marker，语言组件据此学习逐块输出回复或保持沉默。推理阶段去掉该指令，直接处理真实视频与音频流。摘要未给出参数量与具体模块细节。

## 📚 数据集

- 36,000 条纯文本对话（训练，Imagining 微调）
- 六个 benchmark（评估，含四个开源 SOIM 对比）

## 📊 实验结果

摘要仅说明模型在六个 benchmark 中的五个上优于四个开源 SOIM，未给出具体指标数值、数据集名称或消融结果，因此无法列出量化对比表。

## 🎯 结论与影响

最强结论是纯文本 Imagining 训练即可让 turn-based Qwen3-Omni 具备流式回复/沉默决策能力，并在多数 benchmark 上超过开源 SOIM。这为多模态流式交互的数据稀缺问题提供了低成本替代路径，对工业界构建实时语音/视频助手有参考价值。

## ⚠️ 局限与未解决问题

摘要未报告具体指标、消融实验与推理延迟；文本想象流与真实音视频流之间的分布差异是否影响沉默决策未量化；36,000 条文本对话的场景覆盖与标注质量也缺少说明。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-24/">← 返回 2026-12-24 速递</a></div>
