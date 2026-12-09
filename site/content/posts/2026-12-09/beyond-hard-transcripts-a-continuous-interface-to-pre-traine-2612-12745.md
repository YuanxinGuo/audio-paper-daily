---
title: "Beyond Hard Transcripts: A Continuous Interface to Pre-trained TTS for Dysarthric Speech Reconstruction"
date: 2026-12-09T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音增强"]
summary: "用CTC对齐把构音障碍语音压成连续前缀，引导预训练TTS重建清晰语音，并用GRPO按ASR可懂度优化。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero hero-focus">
<div class="hero-score">
<div class="score-num">8.8</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音增强</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音重建</span> <span class="tag-pill tag-pill-soft">#语音合成</span> <span class="tag-pill tag-pill-soft">#CTC对齐</span> <span class="tag-pill tag-pill-soft">#GRPO</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.12745</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-08</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.12745" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.12745" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>用CTC对齐把构音障碍语音压成连续前缀，引导预训练TTS重建清晰语音，并用GRPO按ASR可懂度优化。
</div>

## 👥 作者与机构

**Haoshen Wang** ¹ · Shuai Wang · Nizhuan Wang · Wai Ting Siok

**机构**：香港大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做病理语音、语音重建、TTS可控生成的读者。值得通读，重点看§3的CTC blank丢弃与同标签run池化、speech adaptor设计，以及§4的GRPO奖励构造与表2跨backbone对比；若只关心结果可先看TORGO/UASpeech两张主表。

## 🌍 研究背景

构音障碍语音重建（DSR）要把可懂度低的病理语音恢复成清晰语音。此前主流是ASR→TTS级联，但级联会把识别错误直接传播到合成端；端到端speech-to-speech又需同时完成去损识别与清晰韵律渲染，训练难度大。本文想在保留源语音声学线索的前提下，用预训练TTS的语言建模能力绕开硬转录瓶颈。

## 💡 核心创新

1. CTC对齐丢弃blank帧，按相同非blank标签run池化编码特征，抑制拖长音影响
2. speech adaptor将池化向量映射为连续prefix，注入预训练TTS而非硬文本
3. 用GRPO以ASR转写与目标词匹配度为奖励微调生成器
4. 模块化设计可插拔多种TTS backbone

## 🏗️ 模型架构

输入构音障碍语音先经编码器提取帧级特征，用CTC对齐得到帧—标签对应；丢弃blank对齐帧，将每段连续相同非blank标签的帧特征池化为一个向量，压缩时长异常。speech adaptor把这些向量序列映射为连续prefix嵌入，作为条件送入预训练TTS backbone（四种变体），由其自有时序与韵律机制生成重建语音。最后用GRPO，以重建语音ASR转写与意图词的匹配度为奖励做策略优化。摘要未给参数量。

## 📚 数据集

- TORGO（训练与评估，构音障碍语音重建）
- UASpeech（评估，孤立词重建）
- CDSD（评估，中文构音障碍语音）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| WER | TORGO | fine-tuned ASR–TTS 40.51% | **CP-DSR最佳变体 30.43%** | -10.08% |
| WER | UASpeech isolated-word | 最强已发表对比系统 62.19% | **57.38%** | -4.81% |
| CER | CDSD | 对比的重建系统中非最低 | **41.88%（最低）** | 最低 |

四个预训练TTS backbone变体在TORGO上均超过fine-tuned ASR–TTS基线，最佳WER 30.43%对40.51%；UASpeech孤立词上57.38%优于已发表最强62.19%；CDSD上CER 41.88%为对比系统最低。摘要未给消融、推理延迟与主观MOS结果。

## 🎯 结论与影响

连续prefix接口可让预训练TTS在保留源声学线索下重建构音障碍语音，跨三种语言/数据集均降WER，说明绕开硬转录级联是可行路线；对病理语音通信辅助与个性化TTS落地有参考价值。

## ⚠️ 局限与未解决问题

仅以WER/CER等ASR指标为主，缺主观可懂度与自然度MOS；未报推理延迟与参数量；GRPO奖励依赖ASR，可能继承ASR对病理语音的偏差；消融（blank丢弃、run池化、GRPO各自贡献）在摘要中未体现。

---

<div class="paper-footer"><span>评分：8.8</span><span>原始：7.8</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-09/">← 返回 2026-12-09 速递</a></div>
