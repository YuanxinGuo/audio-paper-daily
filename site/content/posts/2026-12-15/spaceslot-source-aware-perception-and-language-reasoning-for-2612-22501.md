---
title: "SpaceSlot: Source-Aware Perception and Language Reasoning for Dynamic Binaural Scenes"
date: 2026-12-15T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#双耳音频"]
summary: "提出 BinaSpace 双耳动态场景数据集与 SpaceSlot 模型，用竞争式时间槽对齐声源，联合潜变量与显式预测做空间语言推理。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero hero-focus">
<div class="hero-score">
<div class="score-num">8.6</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#双耳音频</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#双耳音频</span> <span class="tag-pill tag-pill-soft">#空间音频理解</span> <span class="tag-pill tag-pill-soft">#音频语言模型</span> <span class="tag-pill tag-pill-soft">#声源定位</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.22501</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-14</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.22501" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.22501" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出 BinaSpace 双耳动态场景数据集与 SpaceSlot 模型，用竞争式时间槽对齐声源，联合潜变量与显式预测做空间语言推理。
</div>

## 👥 作者与机构

**Xiang Lin** ¹ · Chong Feng · Jiu Sha · Ge Shi · Hang Lin · Chunji Lv · Jiawei Chen · Shuanghong Huang · … 等 1 人

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做空间音频理解、音频-语言模型与双耳渲染的研究者阅读。建议通读，重点看 §3 的竞争式时间槽设计与 §4 的 BinaSpace 构建流程，并核对表 2 中单/双声源 DoA 误差与 BinaSpace-QA 准确率的消融，判断潜变量与显式预测各自的贡献。

## 🌍 研究背景

空间音频-语言模型近期开始处理动态场景，但在多声源移动、重叠时，把语言锚定到声源级空间结构仍很困难。现有数据集缺少带方位角、俯仰角、距离级声源轨迹且多源同时运动标注的双耳数据；方法上，潜场景特征使声源对应关系隐式，而仅依赖显式预测又会丢失互补声学证据。本文要解决动态双耳场景下的声源级感知与语言推理对齐问题。

## 💡 核心创新

1. 构建 BinaSpace：333K 双耳片段、10 种运动模式、610K QA 对
2. 竞争式时间槽（competitive temporal slots）建立声源对应关系
3. 向语言模型同时提供对齐潜变量证据与显式声源预测
4. 支持单源与双源同时运动的声源级轨迹标注

## 🏗️ 模型架构

输入为双耳音频及其语言问题。音频侧提取空间/声学特征后，经主干网络编码为时间序列，再由竞争式时间槽模块在时间维上分配声源槽位，实现声源级对应；槽位输出两路：对齐的潜变量证据与显式声源预测（方位角、俯仰角、距离等）。两路信息与语言问题一同送入语言模型进行空间推理与问答。摘要未给出参数量与具体主干网络名。

## 📚 数据集

- BinaSpace（训练与评估，333K 双耳片段、610K QA 对，10 种运动模式）
- STAR-Bench（迁移评估）
- 真实录音小规模探针集（轻量校准后评估）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| DoA error（单声源） | BinaSpace | 摘要未给出基线值 | **9.88** | — |
| DoA error（双声源） | BinaSpace | 摘要未给出基线值 | **28.55** | — |
| QA accuracy | BinaSpace-QA | 摘要未给出基线值 | **82.25%** | — |

摘要报告单声源 DoA 误差 9.88、双声源 28.55，BinaSpace-QA 准确率 82.25%；在 STAR-Bench 上显示有竞争力的迁移，真实录音小探针经轻量校准后性能提升。摘要未给出与具体基线的对比数值、消融结果及推理效率指标，双声源误差明显高于单声源，说明多源对应仍是难点。

## 🎯 结论与影响

最强结论是：以竞争式时间槽显式建立声源对应，并同时向语言模型提供潜变量与显式预测，可在动态双耳场景中实现声源级空间推理。该工作为空间音频-语言建模提供了带轨迹标注的数据基础，对双耳渲染、空间问答与助听/AR 场景理解有潜在落地价值。

## ⚠️ 局限与未解决问题

摘要未报告与主流空间音频-语言基线的定量对比，缺少潜变量与显式预测两路的消融；BinaSpace 为渲染数据，真实录音仅靠小规模探针与轻量校准验证，域差距风险未量化；双声源 DoA 误差 28.55 偏高，且未给出推理延迟与参数量。

---

<div class="paper-footer"><span>评分：8.6</span><span>原始：7.6</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-15/">← 返回 2026-12-15 速递</a></div>
