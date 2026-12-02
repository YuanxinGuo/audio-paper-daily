---
title: "Mureka-Synth: Unified Zero-Shot Synthesis of Singing Voices and Instruments"
date: 2026-12-02T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#音频生成"]
summary: "用1B参数DiT+flow matching统一歌声、语音与乐器零样本合成，共享VAE隐空间与F0接口，蒸馏至两步采样。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">8.2</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#音频生成</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#歌声合成</span> <span class="tag-pill tag-pill-soft">#扩散模型</span> <span class="tag-pill tag-pill-soft">#零样本音色克隆</span> <span class="tag-pill tag-pill-soft">#乐器合成</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.01613</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-01</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">🔥 强烈推荐通读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.01613" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.01613" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>用1B参数DiT+flow matching统一歌声、语音与乐器零样本合成，共享VAE隐空间与F0接口，蒸馏至两步采样。
</div>

## 👥 作者与机构

**Yijin Xing** ¹ · Jianyi Chen · Changhao Jiang · Heyang Xue · Fuqiang Jiang · Hangyu Liu · Yi Peng · Bo Zhu · … 等 25 人

**机构**：昆仑万维

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做歌声合成、零样本TTS、扩散/流匹配音频生成的读者。值得通读，重点看§3的SingerDINO多槽自蒸馏与Joint Latent Fine-Tuning，以及§4的残差正交分布匹配蒸馏；先看表2/表3的MOS对比与RTF表，再回看方法细节。

## 🌍 研究背景

歌声合成与独奏乐器合成长期是两条独立流水线：歌声侧有SoulX-Singer等score-driven系统，乐器侧有TokenSynth等token-based合成器，各自依赖不同表征与音高接口。痛点在于：跨域统一需要同时满足严格的乐谱对齐与短参考下的音色克隆，而现有方法要么非零样本（如ACE Studio需精调），要么推理步数多、实时性差。本文要在单一零样本模型中统一歌声与乐器合成，并保持音高与音色一致性。

## 💡 核心创新

1. 共享VAE隐空间与F0接口，统一歌声/语音/乐器
2. SingerDINO多槽自蒸馏保持跨音区身份一致
3. Joint Latent Fine-Tuning联合微调VAE与DiT
4. 残差正交分布匹配+双critic蒸馏至两步采样

## 🏗️ 模型架构

输入为离散MIDI音符或连续F0轮廓，经共享F0接口编码后与参考音频的VAE连续隐变量拼接，送入1B参数Diffusion Transformer主干，以conditional flow matching为目标训练。关键模块包括：SingerDINO通过多槽自蒸馏维持跨音区音色身份；Joint Latent Fine-Tuning以等权flow-matching与熵梯度联合优化VAE与DiT；蒸馏阶段用残差正交分布匹配与双critic将20步采样压缩为两步Mureka-Synth (Distilled)。输出为VAE解码的波形。

## 📚 数据集

- 92首双语零样本歌曲（评估，24名听者主观评测）
- 60段未见单声道乐器片段（评估，13名听者）
- 30秒片段（评估，用于RTF测量）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| Timbre Similarity MOS | 92首双语零样本歌曲 | SoulX-Singer 3.17 | **4.05** | +0.88 |
| Overall MOS | 92首双语零样本歌曲 | SoulX-Singer 3.45 | **4.14** | +0.69 |
| Audio Quality MOS | 92首双语零样本歌曲 | ACE Studio 4.02 | **4.21** | +0.19 |
| Overall MOS | 60段未见乐器片段 | TokenSynth 3.47 | **4.29** | +0.82 |
| RTF（单GPU） | 30秒片段 | Mureka-Synth 20步 | **Distilled 0.0097** | 11.9x 加速 |

主观评测中歌声与乐器MOS均显著优于SoulX-Singer与TokenSynth，音色相似度与音频质量领先，整体MOS接近非零样本ACE Studio。英文WER 5.51%、中文音节错误率1.74%。蒸馏版RTF降至0.0282（30秒片段0.0097），加速11.9倍，同时SingMOS从4.2431升至4.3152。乐器音色一致性达100.0%。日语歌声、语音转歌声与两步控制仅做客观评测。

## 🎯 结论与影响

最强结论是单一1B DiT可在零样本下同时高质量合成歌声与乐器，并借蒸馏实现近实时。这为统一音频生成表征与F0接口提供了可行范式，后续研究可沿共享隐空间与跨域蒸馏展开。工业上，两步采样与高MOS意味着可落地到交互式音乐创作与歌声克隆产品。

## ⚠️ 局限与未解决问题

主观评测仅覆盖中英文歌声与单声道乐器，日语歌声、语音转歌声与蒸馏版仅客观指标，缺乏主观验证；未报告参数量外的推理显存与长音频稳定性；与ACE Studio对比仅部分指标；缺少对SingerDINO与Joint Latent Fine-Tuning的消融细节。

---

<div class="paper-footer"><span>评分：8.2</span><span>原始：8.2</span><a href="/audio-paper-daily/posts/2026-12-02/">← 返回 2026-12-02 速递</a></div>
