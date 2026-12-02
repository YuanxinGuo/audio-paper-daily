---
title: "Xing-Audio4.0-ASR Technical Report"
date: 2026-12-02T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音识别"]
summary: "提出生成式语音识别范式GSR与统一语音基座模型Xing-Audio4.0-ASR，含MoE适配器、CTC辅助分支与Domino推测解码加速。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">7.0</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前50%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音识别</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音识别</span> <span class="tag-pill tag-pill-soft">#大语言模型</span> <span class="tag-pill tag-pill-soft">#推测解码</span> <span class="tag-pill tag-pill-soft">#方言语音</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.01575</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-01</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.01575" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.01575" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出生成式语音识别范式GSR与统一语音基座模型Xing-Audio4.0-ASR，含MoE适配器、CTC辅助分支与Domino推测解码加速。
</div>

## 👥 作者与机构

**Bing Ma** ¹ · Boqing Liu · Changhao Shan · Chao Wang · Guangmin Xia · Hang Lv · Hongjie Chen · Hui Zhang · … 等 18 人

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做ASR基座模型、LLM+语音多模态、推理加速的工程与研究读者。建议重点看§3的GSR四级任务定义与模型结构、Domino推测解码的并行块草稿与低秩logit校正，以及表2/表3的GSREval与公开benchmark对比；三阶段训练（ReCoT自蒸馏、结构化微调、可验证奖励RL）可略读。

## 🌍 研究背景

传统ASR以逐字转写为目标，难以支持文本规范化、去口语化、方言翻译与上下文自适应。当前SOTA多为Whisper类编码器-解码器或Speech-LLM拼接方案，痛点在于：输出形式单一、方言与区域变体覆盖不足、自回归解码推理成本高、缺乏可验证的多任务统一评测。本文提出生成式语音识别GSR范式，并构建统一基座模型解决上述问题。

## 💡 核心创新

1. 提出GSR四级渐进任务范式，统一转写/规范化/语义改写/结构化
2. MoE适配器连接语音编码器与预训练LLM
3. CTC辅助分支与LLM解码联合训练
4. Domino推测解码：并行块草稿+低秩logit空间校正
5. 三阶段训练：ReCoT自蒸馏、结构化微调、可验证奖励RL

## 🏗️ 模型架构

输入为语音波形经语音编码器提取声学特征，经Mixture-of-Experts适配器映射到预训练LLM的语义空间；LLM主干自回归生成文本，并设CTC辅助分支提供帧级监督以稳定对齐。推理阶段引入Domino推测解码框架，通过并行块草稿与低秩logit空间校正加速自回归生成。摘要未给出具体参数量。

## 📚 数据集

- 大规模多语言语料（训练，覆盖13种语言/方言类别、60种区域变体）
- GigaSpeechBench（评估）
- WenetSpeech方言子集（评估）
- 公开会议基准（评估，说话人日志DER）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| WER | GigaSpeechBench | 摘要未给出基线值 | **25.48%** | — |
| WER | WenetSpeech方言子集 | 摘要未给出基线值 | **11.95%** | — |
| DER | 公开会议基准 | 摘要未给出基线值 | **4.61%-5.90%** | — |
| 轮次检测准确率 | 内部电信数据 | 摘要未给出基线值 | **98.92%** | — |
| 解码加速比 | 自回归生成 | 标准自回归解码 1x | **3.67x-7.98x** | +2.67x~+6.98x |

摘要报告GigaSpeechBench 25.48% WER、WenetSpeech方言子集11.95% WER、公开会议基准DER 4.61%-5.90%、轮次检测最高98.92%准确率，Domino推测解码带来3.67x-7.98x加速。但摘要未给出各基线具体数值与消融结果，跨任务增益来源（MoE/CTC/RL各自贡献）无法判断。

## 🎯 结论与影响

最强结论是GSR范式加统一基座模型可在转写、方言翻译、上下文理解、摘要、说话人日志与轮次检测多任务上取得有竞争力表现，并以Domino显著降低自回归解码成本。对Speech-LLM统一建模与推理加速方向有参考价值，工业上利于电信等场景的多任务语音理解落地。

## ⚠️ 局限与未解决问题

摘要仅给单侧指标，缺基线数值与消融，无法验证MoE适配器、CTC分支、RL各阶段贡献；GSREval为自建评测，存在自评偏差风险；未报模型参数量、推理延迟与显存开销；方言与会议结果缺少与强Speech-LLM的公平对比。

---

<div class="paper-footer"><span>评分：7.0</span><span>原始：7.0</span><a href="/audio-paper-daily/posts/2026-12-02/">← 返回 2026-12-02 速递</a></div>
