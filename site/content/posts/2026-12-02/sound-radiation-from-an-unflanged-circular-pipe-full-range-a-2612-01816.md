---
title: "Sound radiation from an unflanged circular pipe: full-range approximations, benchmarks and comparison with other radiators"
date: 2026-12-02T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#声学模拟"]
summary: "给出无凸缘圆管声辐射在全ka范围的高精度有理/指数/平方根近似，并修正端修正系数为0.612701a。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">5.5</div>
<div class="score-stars">★★★☆☆</div>
<div class="score-tier">中等</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#声学模拟</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#声学模拟</span> <span class="tag-pill tag-pill-soft">#管道声辐射</span> <span class="tag-pill tag-pill-soft">#解析近似</span> <span class="tag-pill tag-pill-soft">#基准数据</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.01816</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-01</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.01816" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.01816" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>给出无凸缘圆管声辐射在全ka范围的高精度有理/指数/平方根近似，并修正端修正系数为0.612701a。
</div>

## 👥 作者与机构

**Ronald M. Aarts** ¹

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合声学建模、管道声辐射与扬声器/乐器管体建模研究者阅读。若只关心语音/音频深度学习可跳过；若需端修正或反射系数解析式，重点看近似公式表与基准值附录，并核对0.612701a与旧值0.6133a的差异。

## 🌍 研究背景

无凸缘圆管声辐射是经典声学问题，Levine与Schwinger 1948给出精确解但需繁复积分，后续工作多依赖查表或低精度近似。现有近似在ka接近3.832截止时误差增大，且端修正系数0.6133a被广泛沿用。本文旨在给出全平面波范围0<ka<3.832内高精度紧凑近似，并澄清端修正正确值。

## 💡 核心创新

1. 用有理、指数、平方根函数构造全ka范围紧凑近似
2. 反射系数与轴向/后向功率增益相对误差低于0.05%
3. 高精度计算确认端修正为0.612701a而非0.6133a
4. 给出精确基准值与代码，并对比活塞与球冠辐射器

## 🏗️ 模型架构

输入为波数k与管半径a构成的无量纲ka；以Levine-Schwinger精确解为基准，对反射系数、轴向功率增益、后向功率增益和端修正分别拟合有理函数、指数函数与平方根函数组合的解析近似；输出为闭式近似公式及高精度基准数值表，并附代码。摘要未给参数量。

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| 反射系数相对误差 | 解析基准（Levine-Schwinger精确解） | 早期近似（误差至少大13倍） | **<0.05%** | 误差降低至少13倍 |
| 端修正精度 | 解析基准 | 早期近似 | **0.002a** | 精度提升 |
| 静态端修正值 | 高精度50位计算 | 0.6133a（旧文献） | **0.612701a** | 修正-0.000599a |

摘要给出反射系数、轴向与后向功率增益相对误差均低于0.05%，端修正精度达0.002a，并称早期近似至少差13倍。高精度计算以50位确认静态端修正0.612701a，指出旧值0.6133a有误。还发现ka>2.87时反射波群延迟为负，方向图无零点但有弱后瓣。

## 🎯 结论与影响

最强结论是给出全ka范围高精度闭式近似并纠正沿用多年的端修正系数。该工作为管道声辐射提供可靠基准与代码，对扬声器、管乐器及通风管道声学建模有参考价值，但偏经典声学解析，与语音/音频深度学习交集有限。

## ⚠️ 局限与未解决问题

摘要未给近似公式复杂度与计算耗时对比，也未说明近似在ka→0与ka→3.832边界的误差分布；对比对象仅活塞与球冠，缺少与数值BEM/FEM的交叉验证；应用场景偏经典声学，缺少与语音/音频任务的连接。

---

<div class="paper-footer"><span>评分：5.5</span><span>原始：5.5</span><a href="/audio-paper-daily/posts/2026-12-02/">← 返回 2026-12-02 速递</a></div>
