---
title: "NAJD: A Parameter-Efficient End-to-End Speech-to-Speech Assistant for Gulf Arabic with a Focus on Najdi"
date: 2026-12-30T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音对话系统"]
summary: "NAJD 用 24.1M 可训练参数将冻结的 2B 音频语言模型扩展为纳吉迪阿拉伯语端到端语音对话助手。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音对话系统</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音对话系统</span> <span class="tag-pill tag-pill-soft">#参数高效微调</span> <span class="tag-pill tag-pill-soft">#低资源语言</span> <span class="tag-pill tag-pill-soft">#语音合成</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.46332</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-29</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.46332" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.46332" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>NAJD 用 24.1M 可训练参数将冻结的 2B 音频语言模型扩展为纳吉迪阿拉伯语端到端语音对话助手。
</div>

## 👥 作者与机构

**Jumana Alsubhi** ¹ · Ahmed Alhusayni · Abdulrahman Gharawi · Israa Hamdine · Ibrahim Aldailami · Ahmad Shabana

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做低资源语言语音对话、参数高效适配（LoRA/adapter）与 TTS 偏好优化的研究者。建议通读，重点看 §3 的冻结编码器+adapter 与 LoRA 设计、§4 合成对话数据构造，以及偏好优化在小规模 talker 上失效的分析与 guarded 版本对比。

## 🌍 研究背景

端到端语音语言模型在语音理解与生成上进展明显，但海湾阿拉伯语尤其是沙特中部纳吉迪方言严重欠代表。现有已发布的 2B 音频语言模型在该方言上 CER 高达 64.0%，且生成回复中 85% 只是复述问题，几乎不具备对话能力。本文要在语言模型冻结、可训练参数极少的约束下，让模型听懂纳吉迪语音问题、用纳吉迪文本作答并朗读出来，同时不破坏原有文本能力。

## 💡 核心创新

1. 冻结阿拉伯语自监督编码器加小型 adapter 做语音理解
2. 冻结语言模型上挂 LoRA，仅训练 24.1M 参数（约 1.4%）
3. 语音模块独立训练并在文本生成后接入，保证文本不被改写
4. 合成对话数据训练，将复述问题比例从 85% 降至 ≤2%
5. 提出 guarded 偏好优化，缓解小规模 talker 上标准偏好优化失效

## 🏗️ 模型架构

输入为纳吉迪语音波形，先经冻结的阿拉伯语自监督语音编码器提取表征，再通过小型 adapter 映射到冻结的 2B 音频语言模型输入空间；语言模型侧仅挂低秩 adapter（LoRA）完成听与答，可训练参数 24.1M。文本答案生成后再接入独立训练的语音合成模块（talker）输出语音，该模块与文本通路解耦，不改变已生成文本。talker 训练中引入 guarded 偏好优化以稳定小模型训练。

## 📚 数据集

- 纳吉迪语音训练集（训练，含额外训练语音）
- 合成对话数据（训练，用于抑制复述问题）
- 留出纳吉迪语音测试集（评估，CER 与 500 条口语问题）
- 留出文本（评估，talker 朗读 CER）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| CER | 留出纳吉迪语音 | 已发布模型 64.0% | **7.7%** | -56.3 个百分点 |
| 复述问题回复占比 | 合成对话训练后 | 85% | **≤2%** | -83 个百分点 |
| CER（talker 朗读） | 留出文本 | Whisper large-v3 4.1% | **3.5%（本文听模型评测）** | -0.6 个百分点 |
| 口语问答正确率 | 500 条纳吉迪口语问题 | 已发布模型 1.2% | **26.6%** | +25.4 个百分点 |
| 清晰度 MOS | 30 条口语回答（两位母语者） | 无 | **3.7 / 5** | — |

摘要给出：理解 CER 从 64.0% 降至 7.7%，在六个系统中排第二；合成对话训练后复述问题比例从 85% 降至 ≤2%；talker 朗读 CER 为 3.5%（本文听模型）与 4.1%（Whisper large-v3）；guarded 偏好优化比标准版本 CER 低约 5 个点；500 条口语问题正确率 26.6% 对 1.2%；两位母语者对 30 条回答清晰度打 3.7/5。未报告推理延迟与参数量-性能曲线。

## 🎯 结论与影响

最强结论是：在语言模型完全冻结、仅训练 1.4% 参数的条件下，纳吉迪语音理解 CER 从 64.0% 降到 7.7%，问答正确率从 1.2% 提升到 26.6%。这说明 adapter+LoRA 的低资源方言适配路线可行，对海湾方言语音助手研究有参考价值；工业上意味着可用极低算力成本为小语种方言扩展语音对话能力，但 26.6% 的正确率仍不足以直接部署。

## ⚠️ 局限与未解决问题

26.6% 的问答正确率仍偏低，清晰度 MOS 仅 3.7 且仅 30 条样本、两位评分者，统计效力弱；缺少与主流语音对话基线的系统对比和消融（adapter 与 LoRA 各自贡献未拆开）；未报告推理延迟、显存与实时率；合成对话数据可能引入分布偏差；guarded 偏好优化的机制解释较浅。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-30/">← 返回 2026-12-30 速递</a></div>
