---
title: "Disentangled Deepfake Source Verification: Unified Formulation and Hyperbolic Embedding Framework"
date: 2026-12-11T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频取证"]
summary: "提出解耦式深度伪造源验证任务，用双曲空间加性间隔softmax与课程解耦正则抑制说话人/语言干扰。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">7.0</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音频取证</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#深度伪造检测</span> <span class="tag-pill tag-pill-soft">#表征解耦</span> <span class="tag-pill tag-pill-soft">#双曲嵌入</span> <span class="tag-pill tag-pill-soft">#说话人验证</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.17114</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-10</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner"><div class="oc-headline"><span class="oc-pulse"></span><span class="oc-title">本论文已开源</span><span class="oc-hint">点击下方卡片直达对应资源</span></div><div class="oc-grid"><a class="oc-chip oc-chip-code" href="https://github.com/xuanxixi/Disentangled-Source-Verification" target="_blank" rel="noopener"><span class="oc-icon">💻</span><span class="oc-text"><span class="oc-label">代码仓库</span><span class="oc-sub">xuanxixi/Disentangled-Source-Verification</span></span></a></div></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.17114" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.17114" target="_blank" rel="noopener">📑 PDF</a><a class="rsrc rsrc-code" href="https://github.com/xuanxixi/Disentangled-Source-Verification" target="_blank" rel="noopener">💻 代码</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>提出解耦式深度伪造源验证任务，用双曲空间加性间隔softmax与课程解耦正则抑制说话人/语言干扰。
</div>

## 👥 作者与机构

**Xi Xuan** ¹ · Tomi H. Kinnunen

**机构**：芬兰坦佩雷大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做音频取证、anti-spoofing、表征解耦的研究者阅读。建议通读，重点看 §3 的 RAM/CurDis-RAM 目标函数推导与 §4 的八个解耦协议设计，表 2/表 3 的 source-speaker 与 source-language 解耦结果需对照基线细看。

## 🌍 研究背景

深度伪造源验证要判断两段合成语音是否来自同一生成器，现有系统（如基于 AASIST、RawNet2 的 embedding 方案）默认学到的 source embedding 与说话人、语言无关，但这一假设从未被验证。作者用跨任务探针实验发现 source embedding 中残留大量说话人与语言信息，说明源特征与 nuisance 因子纠缠，导致跨说话人/跨语言场景下源验证性能下降。本文要把这一纠缠问题形式化并给出解耦方案。

## 💡 核心创新

1. 形式化统一解耦式源验证任务并定义理想解耦系统性质
2. 提出 Riemannian additive-margin softmax（RAM），在负曲率双曲空间施加测地间隔
3. 提出 CurDis-RAM，融合样本级余弦正交、批级互相关正则与渐进课程策略
4. 设计八个 source-speaker / source-language 解耦评测协议

## 🏗️ 模型架构

输入为语音波形，经前端特征提取与主干编码器（沿用现有 anti-spoofing 声学模型）得到 source embedding；随后将 embedding 与类原型映射到负曲率双曲空间（Poincaré ball），用 RAM 在测地距离上施加加性间隔以增强源判别性；CurDis-RAM 在此基础上叠加样本级余弦正交损失、批级 cross-correlation 正则抑制 nuisance 方向，并用渐进课程由易到难调度解耦强度。输出为源类别原型匹配的验证分数。摘要未给参数量。

## 📚 数据集

- SpoofCeleb（训练 / 评估，源验证与解耦协议）
- MLAAD（训练 / 评估，多语言伪造数据）

## 📊 实验结果

摘要仅说明在 SpoofCeleb 与 MLAAD 上、用八个 source-speaker 与 source-language 解耦协议验证框架有效性，未给出 SI-SDR、EER 等具体数值，故无法列出定量对比。需查阅原文表格确认相对基线的 EER 下降幅度及消融（RAM vs CurDis-RAM、课程策略贡献）。

## 🎯 结论与影响

最强结论是：源验证中的说话人/语言纠缠确实存在，双曲加性间隔加课程解耦能同时提升源判别性并压制 nuisance 依赖。这为音频取证提供了新的任务定义与评测协议，后续工作可复用其解耦指标；工业上对跨语言、跨说话人的伪造溯源系统有直接参考价值。

## ⚠️ 局限与未解决问题

摘要未报告推理延迟与模型规模，双曲空间映射的数值稳定性与训练成本未讨论；解耦协议仅在两个数据集上验证，跨生成器泛化性未知；缺少与更多强 anti-spoofing 基线（如 AASIST-L、Wav2Vec2 前端）的全面对比，消融细节需看正文确认。

## 🔗 开源资源

- **代码**：<https://github.com/xuanxixi/Disentangled-Source-Verification>

---

<div class="paper-footer"><span>评分：7.0</span><span>原始：7.0</span><a href="/audio-paper-daily/posts/2026-12-11/">← 返回 2026-12-11 速递</a></div>
