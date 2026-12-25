---
title: "RoboHEARD: An Audio-Visual Dataset for Multi-Speaker Speech Recognition in Real-World Human-Robot Interaction"
date: 2026-12-25T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音识别"]
summary: "发布RoboHEARD：真实服务机器人场景下62.75小时多说话人音视频中文语音识别数据集，含说话人身份与时间戳。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音识别</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#多说话人语音识别</span> <span class="tag-pill tag-pill-soft">#音视频语音识别</span> <span class="tag-pill tag-pill-soft">#数据集</span> <span class="tag-pill tag-pill-soft">#人机交互</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.40614</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-24</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.40614" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.40614" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>发布RoboHEARD：真实服务机器人场景下62.75小时多说话人音视频中文语音识别数据集，含说话人身份与时间戳。
</div>

## 👥 作者与机构

**Wang Xiang** ¹ · Fei Su · Peijun Yang · Dong Liu · Guoqing Wang · Youde Liu · Hui Bu · Xiaoyi Qin · … 等 3 人

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做多说话人ASR、音视频融合与机器人感知的研究者。建议通读数据采集与标注协议部分，重点看§3的六麦六摄同步方案与§4的离线/流式评测协议，并核对表2中基线在重叠语音与遮挡条件下的性能分解。

## 🌍 研究背景

多说话人语音识别在会议场景已有WSJ0-2mix、LibriMix等基准，但真实人机交互中说话人与机器人相对位置变化、重叠语音、机器人自身回声与运动噪声、视觉遮挡同时出现，现有语料难以覆盖。服务机器人落地需要同时评估识别准确率、说话人归属与实时响应，而公开数据与统一评测协议均缺失。本文构建RoboHEARD以填补该空白。

## 💡 核心创新

1. 六麦阵列+六摄像头实机采集，覆盖真实机器人自噪声与遮挡
2. 62.75小时中文多说话人音视频数据，含说话人身份与话语级时间戳
3. 家庭陪伴与导航购物两类场景、314会话、91名参与者
4. 统一离线与流式评测协议，联合评估识别、说话人归属与实时性

## 🏗️ 模型架构

本文为数据集与基准论文，未提出单一网络。采集端为实体机器人搭载六麦克风阵列与六摄像头，同步记录多通道音频与多视角视频；标注提供说话人身份、话语级起止时间戳与转写文本。基线系统在离线与流式两种设置下，将多通道音频特征与视频特征送入音视频融合的多说话人ASR模型，输出转写文本与说话人归属，并报告实时响应指标。

## 📚 数据集

- RoboHEARD（训练/评估，62.75小时中文多模态数据，91名参与者，314会话）

## 📊 实验结果

摘要未给出具体识别准确率、说话人归属或实时性数值，仅说明建立了离线与流式两套基线系统及统一评测协议，联合评估识别准确率、说话人归属与实时响应。具体指标需查阅正文表格。

## 🎯 结论与影响

最强结论是提供了首个同时覆盖机器人自噪声、重叠语音与视觉遮挡的多说话人音视频中文语料及统一评测协议。该数据可推动音视频融合与流式多说话人ASR研究，并为服务机器人感知模块的工程选型提供可复现基准。

## ⚠️ 局限与未解决问题

仅中文、91名参与者，说话人与场景多样性有限；摘要未报告基线具体数值与推理延迟；未说明机器人运动噪声与回声的定量分布；缺少与现有语料的跨域对比及消融分析。

---

<div class="paper-footer"><span>评分：6.8</span><span>原始：6.8</span><a href="/audio-paper-daily/posts/2026-12-25/">← 返回 2026-12-25 速递</a></div>
