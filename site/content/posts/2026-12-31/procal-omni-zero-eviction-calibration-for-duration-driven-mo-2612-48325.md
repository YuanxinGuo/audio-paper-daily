---
title: "ProCal-Omni: Zero-Eviction Calibration for Duration-Driven Modality Starvation in Audio-Visual LLMs"
date: 2026-12-31T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#多模态大模型"]
summary: "提出免训练单次解码控制器 ProCal-Omni，按音视频 token 数量平衡，校准短片段视觉过密与长视频音频过密造成的模态失衡。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#多模态大模型</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#音视频理解</span> <span class="tag-pill tag-pill-soft">#模态失衡校准</span> <span class="tag-pill tag-pill-soft">#免训练推理</span> <span class="tag-pill tag-pill-soft">#KV缓存复用</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.48325</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-30</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.48325" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.48325" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出免训练单次解码控制器 ProCal-Omni，按音视频 token 数量平衡，校准短片段视觉过密与长视频音频过密造成的模态失衡。
</div>

## 👥 作者与机构

**Zhiruo Zhou** ¹ · Zelin Li · Xiwen Chen · Yinghao Wang · Kangkang Dong · Xiaojun Zhu · Houde Liu

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做音视频 Omni-LLM 推理优化与模态融合的研究者阅读。值得通读方法与实验部分，重点看 Prefix-Split 注意力校准与 Triton 融合解码的实现细节，以及表 2 中 Dense/Hybrid/Sparse MoE 三类骨干的对比；若关注部署，先看 §4 的 prefill 开销与 KV 复用分析。

## 🌍 研究背景

音视频 Omni-LLM 通常将线性增长的音频流与固定帧数上限的视觉流拼接，token 数量不对称导致模态主导权随视频时长反转：短片段中密集视觉 patch 稀释稀疏语音线索，长视频中音频流淹没固定视觉帧。现有免训练方案要么永久驱逐 KV 状态、要么多轮解码代价高、要么只放大单一模态，无法在保持共享前缀 KV 复用的同时双向修正失衡。

## 💡 核心创新

1. 以音视频 token 数量平衡为锚点的零微调单次解码控制器
2. Prefix-Split 注意力实现早期全局层少数模态 logit 校准
3. Triton 融合解码与纯 CPU 匹配预算帧重分配
4. 保持前缀 KV 逐位一致，零额外持久 KV 显存

## 🏗️ 模型架构

输入为音视频 token 序列（音频线性流 + 视觉帧 patch），主干为 Dense / Hybrid / Sparse MoE 三类 Omni-LLM。控制器在早期全局层通过 Prefix-Split 注意力分离前缀与当前段，对少数模态的 logit 做校准；短片段侧用纯 CPU 的匹配预算帧重分配调整视觉帧数，长视频侧在 Triton 融合解码中动态平衡音频与视觉贡献。输出为单次前向的解码结果，前缀 KV 保持逐位一致以支持复用。

## 📚 数据集

- 四个公开音视频基准（评估，摘要未列具体名称）

## 📊 实验结果

摘要仅给出效率与定性结论：在 Dense、Hybrid、Sparse MoE 三类骨干与四个公开基准上，对模态饥饿区间取得双向准确率提升，平衡负载下保持中性；前缀 KV 逐位一致、无额外持久 KV 显存，GPU prefill 开销低于 1.1%，30 分钟视频融合解码控制在 2.0% 以内。未给出具体准确率数值与基线名称。

## 🎯 结论与影响

最强结论是：在不微调、不驱逐 KV、单次解码的前提下，以 token 数量平衡为锚点即可双向缓解音视频模态失衡，且几乎不增加 prefill 与显存开销。这为 Omni-LLM 的推理期模态校准提供了低成本范式，对长视频音视频理解服务的部署有直接工程价值。

## ⚠️ 局限与未解决问题

摘要未给出具体准确率数字与基线名称，难以判断增益幅度；四个基准未列明，可能偏向特定任务；帧重分配依赖纯 CPU 逻辑，对动态场景的鲁棒性未验证；缺少消融与延迟的完整报告，长视频 2.0% 开销的测量条件不明确。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-31/">← 返回 2026-12-31 速递</a></div>
