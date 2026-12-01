---
title: "Robust Nonlinear Functional Link Minimum Total Error Entropy Adaptive Filtering Algorithm for Nonlinear Active Noise Control"
date: 2026-12-01T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#主动噪声控制"]
summary: "提出最小总误差熵(MTEE)准则并构建FLANN非线性ANC算法，含量化版本QMTEE-FLANN，在EIV模型非高斯噪声下优于TLS与MEE类方法。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#主动噪声控制</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#自适应滤波</span> <span class="tag-pill tag-pill-soft">#非线性ANC</span> <span class="tag-pill tag-pill-soft">#误差熵准则</span> <span class="tag-pill tag-pill-soft">#FLANN</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2611.40658</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-11-30</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2611.40658" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2611.40658" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出最小总误差熵(MTEE)准则并构建FLANN非线性ANC算法，含量化版本QMTEE-FLANN，在EIV模型非高斯噪声下优于TLS与MEE类方法。
</div>

## 👥 作者与机构

**Yuan Gao** ¹ · Haiquan Zhao ✉

**机构**：西南交通大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做自适应滤波、ANC、信息论学习(ITL)准则的研究者阅读。若关注非线性ANC在非高斯噪声下的鲁棒性，值得通读；重点看§3的MTEE准则推导与QMTEE量化设计，以及收敛/步长稳定性理论分析部分和ANC-EIV实验表。若只关心深度学习ANC可略读。

## 🌍 研究背景

ANC中次级路径与误差麦克风使系统呈Errors-in-Variables(EIV)结构，输入与输出均含噪声。传统FXLMS在非线性、非高斯噪声下退化；TLS最小化总平方误差但对非高斯噪声不鲁棒，MEE利用误差熵但未处理EIV的输入噪声。本文要在EIV模型与非高斯噪声下同时兼顾输入噪声与误差分布，提出统一准则并降低MEE类算法的高计算量。

## 💡 核心创新

1. 融合TLS与MEE提出MTEE准则，同时处理EIV输入噪声与非高斯误差
2. 用FLANN建模非线性系统，形成MTEE-FLANN算法
3. 提出量化版QMTEE-FLANN显著降低计算复杂度
4. 给出收敛性、步长稳定范围与复杂度理论分析

## 🏗️ 模型架构

输入参考信号经FLANN非线性展开（三角函数/多项式基扩展）得到非线性特征向量，送入自适应权向量；误差端在EIV模型下同时考虑输入噪声与输出噪声，以MTEE准则（对总误差做熵/核函数估计）构造代价函数并推导梯度更新。QMTEE-FLANN对误差或权值更新做量化以降低乘加运算。输出为ANC次级源信号驱动次级路径抵消初级噪声。摘要未给参数量。

## 📚 数据集

- 非线性ANC-EIV仿真实验（评估，摘要未给规模）

## 📊 实验结果

摘要仅定性声称在非线性ANC的EIV框架下，所提算法相较现有方法具有更优性能与更强鲁棒性，未给出SI-SDR、MSE、ANR等具体数值，也无消融或复杂度实测数据，故无法量化对比。

## 🎯 结论与影响

最强结论是MTEE准则在EIV+非高斯噪声下统一了TLS与MEE的优势，配合FLANN与量化实现兼顾鲁棒性与复杂度。对自适应ANC准则设计有参考价值，量化思路利于嵌入式/实时部署，但缺少与深度学习ANC的对比。

## ⚠️ 局限与未解决问题

实验仅为仿真ANC-EIV场景，缺真实房间/硬件验证；未报告与FXLMS、FxLMS-FLANN等强基线的具体数值表；量化带来的性能损失量化不清；未给推理延迟/实时性实测；理论分析假设较强。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-01/">← 返回 2026-12-01 速递</a></div>
