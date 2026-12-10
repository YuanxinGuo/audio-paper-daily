---
title: "Loom: Leveraging In-situ Smart Speakers for Scalable Neural Floorplan Inference"
date: 2026-12-10T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#房间冲激响应生成"]
summary: "利用在役智能音箱的稀疏声学信号，通过物理引导的条件生成网络推断室内平面几何。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">6.0</div>
<div class="score-stars">★★★☆☆</div>
<div class="score-tier">中等</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#房间冲激响应生成</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#声学模拟</span> <span class="tag-pill tag-pill-soft">#室内定位</span> <span class="tag-pill tag-pill-soft">#声学感知</span> <span class="tag-pill tag-pill-soft">#智能音箱</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.14390</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-09</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.14390" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.14390" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>利用在役智能音箱的稀疏声学信号，通过物理引导的条件生成网络推断室内平面几何。
</div>

## 👥 作者与机构

**Sheng Lyu** ¹ · Yuemin Yu · Chenshu Wu ✉

**机构**：香港大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做声学感知、室内建图、智能家居的研究者阅读。值得浏览而非通读：重点看 §3 的物理引导代理网络与条件生成建模，以及 §4 的多会话推理流程；实验部分关注 SSIM 0.83 的评测设置与 sim-to-real 校准细节。

## 🌍 研究背景

室内平面图是智能家居应用的基础，但现有获取方式依赖专用硬件（如 LiDAR、UWB）或用户主动扫描（如 AR 众包），部署成本高、难以普及。声学方法虽可利用在役设备，但稀疏、静止的扬声器-麦克风观测到几何边界是高度病态逆问题，传统几何反演在少观测下不稳定。本文要解决的是：如何在不打扰用户的前提下，用商用智能音箱的被动声学信号恢复房间几何。

## 💡 核心创新

1. 将布局重建建模为物理引导的条件生成任务
2. 设计代理网络建模声传播以约束搜索空间
3. 利用移动交互信道作为动态多视角观测
4. 无几何声学校准与多会话渐进推理

## 🏗️ 模型架构

输入为在役智能音箱采集的稀疏声学观测（含移动交互信道），先经无几何声学校准模块对齐仿真与真实域；核心是一个代理网络（proxy network）建模声传播物理，作为条件生成任务的结构先验约束搜索空间；生成主干将声学特征映射为房间布局表示，多会话推理管线对多次观测的初步重建进行渐进融合与精化，最终输出房间几何边界（平面图）。摘要未给出参数量。

## 📚 数据集

- 自建真实房间数据集（评估，含家具房间）
- 仿真声学数据（训练 / 校准）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| SSIM | 真实家具房间 | 摘要未给出基线数值 | **0.83** | — |

摘要仅报告在带家具房间中达到 SSIM 0.83，未给出与专用硬件方案或传统几何反演方法的定量对比，也未报告不同房间类型、家具密度下的分项结果。多会话推理与 sim-to-real 校准的消融效果、推理延迟与部署开销均未在摘要中说明。

## 🎯 结论与影响

最强结论是：仅凭在役商用智能音箱的被动声学信号即可推断出可用精度的室内平面图（SSIM 0.83）。这为无感空间智能提供了新路径，可能推动智能家居中声学感知与建图的融合研究；工业上可降低全屋空间建模的部署门槛。

## ⚠️ 局限与未解决问题

摘要缺少与专用硬件方案及传统声学反演方法的定量对比，SSIM 0.83 的绝对水平难以判断；未报告推理延迟、多会话所需交互次数与算力开销；评测房间数量与多样性未知，泛化性存疑；物理代理网络的建模误差对生成结果的影响缺少消融。

---

<div class="paper-footer"><span>评分：6.0</span><span>原始：6.0</span><a href="/audio-paper-daily/posts/2026-12-10/">← 返回 2026-12-10 速递</a></div>
