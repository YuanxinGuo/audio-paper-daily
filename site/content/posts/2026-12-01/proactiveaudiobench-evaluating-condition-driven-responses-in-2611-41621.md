---
title: "ProactiveAudioBench: Evaluating Condition-Driven Responses in Audio Streams"
date: 2026-12-01T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频理解评测"]
summary: "提出 ProactiveAudioBench，含 4 类任务 22 子任务共 1999 条监听请求，评测音频模型在流式场景下按条件主动通知的能力。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">6.8</div>
<div class="score-stars">★★★☆☆</div>
<div class="score-tier">中等</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音频理解评测</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#音频大模型评测</span> <span class="tag-pill tag-pill-soft">#流式音频</span> <span class="tag-pill tag-pill-soft">#主动监听</span> <span class="tag-pill tag-pill-soft">#多模态基准</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2611.41621</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-11-30</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2611.41621" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2611.41621" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出 ProactiveAudioBench，含 4 类任务 22 子任务共 1999 条监听请求，评测音频模型在流式场景下按条件主动通知的能力。
</div>

## 👥 作者与机构

**Meng Gao** ¹ · Yunfei Chu · Yifan Yang · Hui Wang · Wenxiang Guo · Qi Chen · Zihan Liu · Ling Wang · … 等 6 人

**机构**：清华大学 · 腾讯

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做音频大模型、流式多模态交互与 agent 评测的研究者阅读。建议通读，重点看 §3 任务族与规则设计（first/every/Nth 触发）、§4 评测框架（模拟流式 vs 原生流式、时间与内容联合打分）以及 23 种模型-接口配置的结果表；若只关心结论，看实验与诊断部分即可。

## 🌍 研究背景

多模态模型正从离线理解转向实时交互，音频助手需持续监听用户指定目标并在条件满足时主动响应。现有音频评测多聚焦离线分类、描述或 ASR，缺少对“监听目标多样性 + 通知规则（首次/每次/第 N 次）+ 未满足时保持静默”的系统覆盖，导致模型的事件覆盖率高并不代表能可靠执行监听请求，本文即针对这一评测空白构建基准。

## 💡 核心创新

1. 构建覆盖声音/语音/音乐三域、4 任务族 22 子任务的监听基准
2. 引入 first/every/Nth 触发规则与静默约束的联合评测
3. 支持模拟流式与原生流式两种接口并联合评估时间与内容
4. 两阶段人工复核 + 自动校验的 1999 条请求数据构建流程

## 🏗️ 模型架构

本文为基准与评测框架而非新网络：输入为连续音频流与用户监听请求文本（含目标描述与通知规则），模型侧为通用音频-语言多模态模型，通过模拟流式（分段喂入）或原生流式接口接收音频，输出为带时间戳的通知事件与响应内容；评测端对齐参考通知时间与参考响应，分别计算通知时序指标与响应内容正确性，并统计漏报与多余输出。

## 📚 数据集

- ProactiveAudioBench（评估，1999 条监听请求，覆盖声音/语音/音乐三域）

## 📊 实验结果

摘要未给出具体指标数值，仅报告在 23 种模型-接口配置上的评测结论：高事件覆盖率并不能保证监听请求的可靠执行，模型在漏报与多余输出两端均表现不佳；进一步诊断显示，即便去掉自主通知时序要求，模型在事件计数与时间定位上仍存在明显缺陷。

## 🎯 结论与影响

最强结论是“事件覆盖率高 ≠ 可靠主动监听”，规则执行与底层音频能力需同时改进。该基准为流式音频助手提供了可复用的评测协议，可能推动后续工作同时优化触发规则遵循与时间定位；对工业落地意味着当前音频 agent 的主动通知功能尚不可直接依赖。

## ⚠️ 局限与未解决问题

基准以评测为主，未提出改进方法；摘要未报告推理延迟、流式实时性开销等效率指标；23 种配置的具体对比与消融细节在摘要中缺失，数据规模（1999 条）相对有限，任务分布偏差与标注一致性需正文验证。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-01/">← 返回 2026-12-01 速递</a></div>
