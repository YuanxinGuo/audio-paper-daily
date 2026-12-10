---
title: "CARLAcoustics: An Open-Source, Modular Approach to Dynamic Acoustic Generation for the CARLA Simulator"
date: 2026-12-10T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#声学模拟"]
summary: "为CARLA驾驶模拟器提供模块化动态车辆与环境声生成框架，基于Python API与OpenAL，含引擎谐波、多普勒、座舱滤波与感知实验。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero hero-focus">
<div class="hero-score">
<div class="score-num">7.8</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前50%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#声学模拟</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#声学模拟</span> <span class="tag-pill tag-pill-soft">#双耳音频</span> <span class="tag-pill tag-pill-soft">#驾驶模拟器</span> <span class="tag-pill tag-pill-soft">#空间音频</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.14923</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-09</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner"><div class="oc-headline"><span class="oc-pulse"></span><span class="oc-title">本论文已开源</span><span class="oc-hint">点击下方卡片直达对应资源</span></div><div class="oc-grid"><a class="oc-chip oc-chip-code" href="https://git.ieem-ka.de/simulator-environments/carlaverse/carlacoustics" target="_blank" rel="noopener"><span class="oc-icon">💻</span><span class="oc-text"><span class="oc-label">代码仓库</span><span class="oc-sub">git.ieem-ka.de/simulator-environments/carlave…</span></span></a></div></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.14923" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.14923" target="_blank" rel="noopener">📑 PDF</a><a class="rsrc rsrc-code" href="https://git.ieem-ka.de/simulator-environments/carlaverse/carlacoustics" target="_blank" rel="noopener">💻 代码</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>为CARLA驾驶模拟器提供模块化动态车辆与环境声生成框架，基于Python API与OpenAL，含引擎谐波、多普勒、座舱滤波与感知实验。
</div>

## 👥 作者与机构

**Patrick Rebling** ¹ · Lino Merz · Philipp Nenninger · Reiner Kriesten

**机构**：英戈尔施塔特应用技术大学

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做驾驶模拟、VR/游戏音频、空间音频渲染的工程与研究读者。若关注双耳/HRTF或感知评测，重点看§3的座舱两级biquad滤波与§5的N=52在线感知实验；若关注实时性，看§4的50车基准表。不建议通读全部谐波验证细节。

## 🌍 研究背景

驾驶模拟器（CARLA）在视觉渲染与车辆动力学上已相当精细，但原生不含音频，研究者只能静音仿真或维护定制引擎分支，导致声学线索（引擎、胎噪、风噪、多普勒、环境声）缺失，影响沉浸感与基于听觉的驾驶行为研究。已有工作多为单一引擎声合成或非模块化实现，缺乏与仿真遥测联动的动态、可扩展方案。本文要解决的是在不修改CARLA源码前提下，通过客户端框架注入动态车辆与环境音频。

## 💡 核心创新

1. 客户端侧模块化框架，经CARLA Python API+OpenAL注入音频，不改源码
2. 遥测映射到燃油/电动动力总成、胎路接触、风噪与多普勒
3. 语义环境区+两级biquad座舱衰减滤波
4. 含N=52在线感知实验验证听觉线索对危险识别与定位的作用

## 🏗️ 模型架构

框架运行于CARLA客户端：从Python API读取车辆遥测（速度、转速、位置、视角）→ 参数化声源模块（ combustion/electric powertrain 谐波合成、tire-pavement、wind、Doppler 频移）→ 语义 ambient zone 触发环境声 → 两级 biquad 滤波器近似座舱衰减（45 Hz peaking + high-shelf）→ OpenAL 空间化渲染输出。采用 pitch-resampled 引擎谐波验证与 filter-before-resampling 漂移分析。摘要未给参数量。

## 📚 数据集

- CARLA 仿真环境（运行时基准，最多50辆生成车、10辆渲染上限）
- 自建在线感知实验（N=52被试，固定阶HRTF）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| 座舱校准 RMSE（100 Hz-16 kHz） | 单车辆座舱校准 | 单 high-shelf 级 3.52 dB | **两级 biquad 3.52 dB** | 持平 |
| 座舱校准 RMSE（40 Hz-16 kHz） | 单车辆座舱校准 | 无45 Hz peaking 4.65 dB | **含45 Hz peaking 4.08 dB** | -0.57 dB |
| 客户端主循环执行时间（中位/p95） | 50辆生成车运行时基准 | — | **5.13 ms / 6.91 ms** | — |
| 视角切换执行时间（中位/p95） | 运行时基准 | — | **1.27 ms / 6.85 ms** | — |

实验分三部分：引擎谐波经pitch-resample验证；座舱两级biquad在100 Hz-16 kHz与单high-shelf持平（3.52 dB），45 Hz peaking级将40 Hz-16 kHz误差从4.65降至4.08 dB，并分析滤波先于重采样的漂移；50车共托管基准给出5.13 ms中位/6.91 ms p95主循环时间（非端到端音频延迟），14.2 Hz交通刷新；N=52感知实验中音频组视野外危险识别更高、纯音频横向定位超随机、高速估计上移，但静态通用HRTF存在前后混淆。

## 🎯 结论与影响

最强结论是可在不改CARLA源码的前提下以客户端模块化方式注入动态车辆与环境声，并保持毫秒级主循环开销。对驾驶模拟与VR音频研究提供了可复用的开源基线，工业上可用于ADAS/HMI听觉提示与仿真数据采集的声学增强，但需注意其延迟指标非端到端。

## ⚠️ 局限与未解决问题

感知实验为探索性、N=52且固定阶通用HRTF导致前后混淆；未报告端到端音频延迟与真实座舱测量对比；座舱滤波仅单车辆校准，缺多车型泛化；运行时基准未与其它音频中间件对比；谐波验证依赖重采样近似。

## 🔗 开源资源

- **代码**：<https://git.ieem-ka.de/simulator-environments/carlaverse/carlacoustics>

---

<div class="paper-footer"><span>评分：7.8</span><span>原始：6.8</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-10/">← 返回 2026-12-10 速递</a></div>
