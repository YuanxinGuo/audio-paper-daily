---
title: "FocusMe: Bone-Conduction-Guided Speech Enhancement in Challenging Acoustic Scenarios"
date: 2026-12-22T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音增强"]
summary: "利用同步骨传导语音同时做声学重建与免注册说话人条件，实现因果语音增强。"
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
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音增强</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音增强</span> <span class="tag-pill tag-pill-soft">#目标说话人提取</span> <span class="tag-pill tag-pill-soft">#骨传导</span> <span class="tag-pill tag-pill-soft">#多模态融合</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2612.34137</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-12-21</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
<div class="meta-row"><span class="meta-key">⭐</span><span class="meta-val focus-badge">本站重点关注领域 · 评分 +1</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2612.34137" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2612.34137" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>利用同步骨传导语音同时做声学重建与免注册说话人条件，实现因果语音增强。
</div>

## 👥 作者与机构

**Xianlong Liu** ¹ · Rongliang Liu · Aihua Zou · Shilin Zeng · Kai Li · Wei Shi

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做可穿戴语音增强、多模态（骨传导/空气传导）融合与目标说话人提取的研究者阅读。建议通读，重点看 §3 的 Cross-Attention Feature Fusion 与因果说话人提取器设计，以及表 2 的 13 种测试条件对比；可复现其联合训练（重建+说话人分类）损失配置。

## 🌍 研究背景

在强噪声与竞争语音场景下，从空气传导（AC）混合信号中恢复佩戴者语音，既要抑制干扰又要锁定目标说话人。此前主流方案如 DCCRN、SEPFormer 等仅依赖 AC 信号，在竞争语音下难以区分目标与干扰；而基于说话人嵌入的 TSE 方法需要预先注册或额外嵌入提取，带来延迟与部署负担。本文提出利用同步骨传导（BC）语音作为辅助模态，同时提供声学线索与免注册的说话人条件，解决强干扰下的目标语音恢复问题。

## 💡 核心创新

1. Cross-Attention Feature Fusion 检索与 AC 混合相关的 BC 信息并自适应融合
2. 因果 BC 说话人提取器提供帧级说话人表征，实现免注册条件化
3. 重建与说话人分类联合训练，共享 BC 表征
4. 全因果结构，适配实时可穿戴场景

## 🏗️ 模型架构

输入为同步的 AC 混合语音与 BC 语音（时频特征）。主干为因果语音增强网络：Cross-Attention Feature Fusion 模块以 AC 特征为 query、BC 特征为 key/value，检索相关 BC 信息并自适应加权融合；同时一个因果说话人提取器从 BC 信号输出帧级说话人表征，作为条件注入重建网络。网络联合优化语音重建损失与说话人分类损失，输出增强后的目标说话人语音。摘要未给出参数量与具体主干网络名。

## 📚 数据集

- ABCS（测试条件构建，含 AC/BC 同步录音）
- ESMB（测试条件构建，含 AC/BC 同步录音）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| 平均字符错误率 CER | ABCS+ESMB 13 种测试条件 | DCCRN 22.85% | **17.03%** | -5.82% |

在由 ABCS 与 ESMB 构建的 13 种测试条件下，FocusMe 在感知质量、可懂度与识别准确率三项平均指标上均优于对比系统，平均 CER 从 DCCRN 的 22.85% 降至 17.03%。摘要未给出 SI-SDR/PESQ 等具体数值，也未报告消融实验、推理延迟或参数量。

## 🎯 结论与影响

最强结论是：同步 BC 语音可同时承担声学重建与免注册说话人条件两种角色，在强噪声与竞争语音下显著降低 CER。这为可穿戴设备的实时语音增强提供了不依赖注册的融合范式，对耳机、助听器等工业落地有直接参考价值。

## ⚠️ 局限与未解决问题

摘要未提供消融实验以分离 Cross-Attention 融合与说话人条件的各自贡献，也未报告推理延迟、参数量与 BC 传感器失配/佩戴位置变化的鲁棒性；测试仅限 ABCS 与 ESMB 两个数据集，缺少与近期 TSE 方法的对比。

---

<div class="paper-footer"><span>评分：8.2</span><span>原始：7.2</span><span>+1 重点领域加权</span><a href="/audio-paper-daily/posts/2026-12-22/">← 返回 2026-12-22 速递</a></div>
