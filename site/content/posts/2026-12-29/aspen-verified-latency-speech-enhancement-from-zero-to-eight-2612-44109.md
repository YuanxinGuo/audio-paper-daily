---
title: "ASPEN: Verified-Latency Speech Enhancement from Zero to Eight Milliseconds"
date: 2026-12-29T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音增强"]
summary: "ASPEN 用非对称分析/合成窗解耦频率分辨率与延迟，实现 0~7.875ms 可验证延迟的语音增强。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero hero-focus">
<div class="hero-score">
<div class="score-num">8.8</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前25%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音增强</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音增强</span> <span class="tag-pill tag-pill-soft">#低延迟</span> <span class="tag-pill tag-pill-soft">#非对称窗</span> <span class="tag-pill tag-pill-soft">#助听器</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.44109</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-28</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.44109" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.44109" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>ASPEN 用非对称分析/合成窗解耦频率分辨率与延迟，实现 0~7.875ms 可验证延迟的语音增强。
</div>

## 👥 作者与机构

**Adam S. Rowell** ¹

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做助听器、hear-through 耳机与实时语音增强的工程/算法研究者。建议通读：先看 §3 的非对称 WOLA 窗设计与延迟验证协议，再看表 2 的 VoiceBank-DEMAND 对比与 DNS2020/EARS-WHAM 跨域结果，最后看定点 MCU 部署部分。

## 🌍 研究背景

助听器与通透式耳机要求增强延迟在数毫秒内，但主流帧式增强器（如 20ms 以上帧长的时频掩码网络）延迟过高。传统 WOLA 中分析窗与合成窗共用同一窗长，缩短延迟必然牺牲频率分辨率，形成延迟-分辨率耦合的痛点。本文提出 ASPEN，用非对称窗把频率分辨率固定在长分析窗上、仅由合成窗决定延迟，并给出可验证的延迟定义与测试方法。

## 💡 核心创新

1. 非对称 WOLA 窗：长分析窗保频率分辨率，合成窗单独决定延迟
2. 同一前端支持 0/3.875/7.875/15.875ms 多延迟模型
3. 比特精确的延迟验证协议：扰动未来输入检验早期输出不变
4. 7.875ms 下 1.40M 参数模型全面超过 32ms 基线
5. 定点实现可在 Alif Ensemble E8 MCU 上实时完成每帧

## 🏗️ 模型架构

输入为时域波形，经非对称加权重叠相加（WOLA）前端分帧：长分析窗提供频率分辨率，短合成窗设定系统延迟；同一前端分别训练 0、3.875、7.875ms 及 15.875ms 参考模型。主干为时频域增强网络（摘要未给出具体网络名，仅说明参数量从 438k 到 8.85M 不等），输出增强后的时频表示再经合成窗重建波形。定点版本采用两个 band-shared 模型在 7.875ms 延迟下于 MCU 上逐帧实时运行。

## 📚 数据集

- VoiceBank-DEMAND（训练与评估，噪声语音增强）
- DNS2020（评估，无混响条件，域外）
- EARS-WHAM（评估，域外）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| PESQ / SI-SDR 等全部指标 | VoiceBank-DEMAND | 32ms 基线（摘要未给具体数值） | **1.40M 参数模型 @7.875ms** | 全部指标领先 32ms 基线 |
| PESQ-WB | DNS2020（无混响） | 所有对比基线 | **8.85M 模型 @7.875ms** | 领先 |
| SI-SDR | DNS2020（无混响） | 所有对比基线 | **8.85M 模型 @7.875ms** | 领先 |
| SI-SDR | EARS-WHAM | 所有对比基线 | **8.85M 模型 @7.875ms** | 领先 |

摘要未给出具体数值，仅作定性比较：VoiceBank-DEMAND 上 1.40M 模型在 7.875ms 延迟下所有指标超过 32ms 基线，但三个更长延迟的流式基线在 PESQ 上仍领先；等训练预算下 438k 的 3.875ms 模型优于 20 倍大的 0ms 模型；域外 DNS2020 与 EARS-WHAM 上 8.85M 模型领先全部基线；定点版本在 Alif Ensemble E8 上逐帧实时。

## 🎯 结论与影响

最强结论是：非对称窗可将延迟与频率分辨率解耦，7.875ms 延迟下小模型即可超过 32ms 基线，且延迟经比特精确验证。这为助听器/通透式耳机的低延迟增强提供了可复现的延迟定义与基线，对工业端侧部署（MCU 定点实时）有直接参考价值。

## ⚠️ 局限与未解决问题

摘要未给出具体指标数值与消融，PESQ 仍落后于更长延迟流式基线；延迟验证协议虽严谨但仅覆盖因果性，未报推理延迟与功耗细节；域外评估仅两个数据集，缺少混响条件与真实助听器录音验证。

---

<div class="paper-footer"><span>评分：8.8</span><span>原始：7.8</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-29/">← 返回 2026-12-29 速递</a></div>
