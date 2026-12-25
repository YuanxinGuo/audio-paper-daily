---
title: "Detecting Alzheimer's Disease from Speech with Whisper: Dual Acoustic-Linguistic Analysis and Contextual Coherence via Full-Transcript Prompting"
date: 2026-12-25T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#阿尔茨海默病检测"]
summary: "用 Whisper 双模态特征与全文提示策略做阿尔茨海默病语音检测，ADReSSo 达 85.92% 准确率。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#阿尔茨海默病检测</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音识别</span> <span class="tag-pill tag-pill-soft">#迁移学习</span> <span class="tag-pill tag-pill-soft">#多模态特征</span> <span class="tag-pill tag-pill-soft">#生物声学</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.40611</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-24</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.40611" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.40611" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>用 Whisper 双模态特征与全文提示策略做阿尔茨海默病语音检测，ADReSSo 达 85.92% 准确率。
</div>

## 👥 作者与机构

**Jinpeng Li** ¹ · Wei-Qiang Zhang

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做病理语音分析、Whisper 迁移学习与低资源微调的研究者。建议通读，重点看 §3 的 Full-Transcript Prompting 设计与 §4 的跨数据集结果；先看表 2 与 ADReSS-M 的投票聚合实验，再对照消融确认双模态与 FTP 各自贡献。

## 🌍 研究背景

AD 早期检测是老龄化社会的临床需求，语音因非侵入、低成本成为候选模态。此前 ADReSSo 上主流做法是 wav2vec2/HuBERT 等自监督表征加分类头，或手工声学+语言特征融合，准确率多在 80% 上下；ADReSS-M 低资源跨语言场景性能明显下降。痛点在于分段处理导致上下文断裂、预训练模型结构改动后参数利用不充分、以及多语言迁移困难。本文要解决的是如何在保持 Whisper 结构不变的前提下，利用全文上下文提升 AD 检测并扩展到低资源语言。

## 💡 核心创新

1. Full-Transcript Prompting：用完整对话转录作语义锚点建立跨段上下文
2. 双模态特征：Whisper 声学嵌入 + 语言学文本分析联合建模
3. 结构保持式迁移学习，不改 Whisper 结构直接微调全部预训练参数
4. 联合训练与增强微调实现多语言扩展

## 🏗️ 模型架构

输入为对话语音，先经 Whisper 编码器提取声学嵌入，同时由 Whisper 解码器转写文本并做语言学特征分析；Full-Transcript Prompting 将整段对话转录作为提示拼接进各分段，缓解分段处理造成的上下文碎片化。双模态特征拼接后送入分类头输出 AD/正常二分类。训练采用结构保持式迁移学习，不修改 Whisper 主干，联合训练与增强微调用于多语言场景。摘要未给出参数量与具体分类头细节。

## 📚 数据集

- ADReSSo（训练 / 评估，AD 语音检测基准）
- ADReSS-M（低资源多语言评估）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| Accuracy | ADReSSo | 未在摘要中给出具体基线值 | **85.92%** | 相对提升 1.8%~11%（多组参数配置） |
| F1-score | ADReSSo | 未在摘要中给出具体基线值 | **86.11%** | 未给出 |
| Accuracy | ADReSS-M | 未在摘要中给出具体基线值 | **60.87%（投票聚合）/ 67.39%（最佳种子）** | 未给出 |

摘要报告 ADReSSo 上 85.92% 准确率与 86.11% F1，多组参数配置下相对提升 1.8%~11%；ADReSS-M 上以投票聚合为主指标得 60.87%，最佳种子 67.39%。摘要未给出消融实验、推理效率或与具体 SOTA 的逐项对比数值，双模态与 FTP 各自的贡献需查正文表格确认。

## 🎯 结论与影响

最强结论是：在不改动 Whisper 结构的前提下，全文提示加双模态特征可在 ADReSSo 上取得 85.92% 准确率，并给出低资源 ADReSS-M 的可行基线。该工作为病理语音分析中利用大模型上下文能力提供了可复用范式，对临床筛查类产品的低成本部署有参考意义，但跨语言泛化仍有限。

## ⚠️ 局限与未解决问题

ADReSS-M 上 60.87% 的投票结果接近随机水平，跨语言泛化弱；摘要未报告消融、参数量与推理延迟，也未与 wav2vec2/HuBERT 类基线逐项对比；ADReSSo 样本量小，存在过拟合与数据集偏差风险；Whisper 转写错误对文本分支的影响未量化。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-25/">← 返回 2026-12-25 速递</a></div>
