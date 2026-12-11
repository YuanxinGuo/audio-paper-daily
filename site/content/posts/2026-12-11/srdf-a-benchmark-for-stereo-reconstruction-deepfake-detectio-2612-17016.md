---
title: "SRDF: A Benchmark for Stereo Reconstruction Deepfake Detection"
date: 2026-12-11T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频取证"]
summary: "构建首个单声道转立体声重建深伪检测基准SRDF，并提出TCSE特征提升未见生成器泛化。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero hero-focus">
<div class="hero-score">
<div class="score-num">8.2</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音频取证</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#双耳音频</span> <span class="tag-pill tag-pill-soft">#音频深伪检测</span> <span class="tag-pill tag-pill-soft">#空间音频</span> <span class="tag-pill tag-pill-soft">#立体声重建</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.17016</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-10</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.17016" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.17016" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>构建首个单声道转立体声重建深伪检测基准SRDF，并提出TCSE特征提升未见生成器泛化。
</div>

## 👥 作者与机构

**Xiaoxuan Guo** ¹ · Jiayi Zhou · Yuankun Xie · Zihan Ma · Changhao Zhang · Hengyan Huang · Xiaoying Huang · Haonan Cheng · … 等 2 人

**机构**：中国传媒大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合音频取证、空间音频与反深伪方向研究者阅读。建议通读：重点看 §3 数据集构建协议（source-disjoint 与 unseen-generator 划分）与 §4 TCSE 的相位单位圆表示，表 2/表 3 的跨生成器 EER 对比是核心证据。若只关心方法，可先看 TCSE 模块与 AASIST 后端组合部分。

## 🌍 研究背景

单声道转立体声（M2S）系统能从真实单声道语音重建空间音频，语音内容真实但空间来源被生成式篡改，构成新型取证威胁。现有音频深伪基准多聚焦单声道合成（如 ASVspoof、WaveFake），忽略通道间空间关系的真实性。本文要解决两个问题：缺乏针对立体声重建的成对基准，以及检测器在未见 M2S 生成器上的泛化崩溃。

## 💡 核心创新

1. 构建SRDF成对基准，含88,993真实立体声段与622,951重建段
2. 设计source-disjoint与unseen-generator双评估协议
3. 提出TCSE特征，融合通道间电平差与单位圆相位差表示
4. 揭示直接Stereo-Mel建模在未见生成器上EER显著恶化

## 🏗️ 模型架构

输入为立体声双通道波形，先提取通道间特征：TCSE 将通道间电平差（ILD）与相位差映射到单位圆表示以保留相位周期性，避免相位卷绕失真；特征送入 AASIST 后端（图注意力与谱图卷积主干）做真伪二分类。对比方案为直接对立体声 Mel 谱建模后接 AASIST。摘要未给出参数量。

## 📚 数据集

- SRDF（训练/评估，88,993 真实立体声段 + 622,951 重建段，7 种 M2S 系统）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| EER | SRDF seen generators | AASIST 0.026% | **AASIST 0.026%** | 0 |
| EER | SRDF unseen generators | AASIST 9.689% | **TCSE+AASIST 3.323%** | -6.366% |
| EER | SRDF unseen generators | Stereo-Mel+AASIST 15.361% | **TCSE+AASIST 3.323%** | -12.038% |

实验显示明显泛化鸿沟：AASIST 在已见生成器上 EER 仅 0.026%，未见生成器升至 9.689%；直接 Stereo-Mel 建模进一步恶化至 15.361%。TCSE 配合 AASIST 后端将未见生成器 EER 降至 3.323%，显著优于直接谱图建模。摘要未报告消融细节、推理延迟与各 M2S 系统分项结果。

## 🎯 结论与影响

最强结论是通道间相位/电平线索对立体声重建深伪检测的跨生成器泛化至关重要。该基准与 TCSE 特征为空间音频取证提供可复现评测协议，后续研究可在此基础上扩展更多 M2S 系统与真实场景。工业上可用于空间音频内容审核与来源认证流程。

## ⚠️ 局限与未解决问题

仅用 AASIST 一种后端，未与更多反深伪模型（RawNet2、Wav2Vec2-AASIST）对比；TCSE 缺少逐组件消融；7 种 M2S 系统覆盖面有限，真实录制条件与编解码鲁棒性未评估；未报告推理开销与参数量。

---

<div class="paper-footer"><span>评分：8.2</span><span>原始：7.2</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-11/">← 返回 2026-12-11 速递</a></div>
