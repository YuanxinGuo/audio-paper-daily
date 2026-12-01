---
title: "VISAI OpenSpeech: An Encoder-Decoder ASR Model with Adjustable Inference Cost"
date: 2026-12-01T09:00:00+08:00
draft: false
categories: ["论文详情"]
tags: ["#语音识别"]
summary: "发布337M参数泰英中三语ASR模型，FastConformer编码器配CTC与注意力解码器，单权重支持三种解码模式并开源ONNX服务。"
ShowToc: true
TocOpen: false
---

<div class="paper-hero">
<div class="hero-score">
<div class="score-num">7.0</div>
<div class="score-stars">★★★★☆</div>
<div class="score-tier">前50%</div>
</div>
<div class="hero-meta">
<div class="meta-row"><span class="meta-key">主任务</span><span class="meta-val tag-pill">#语音识别</span></div>
<div class="meta-row"><span class="meta-key">标签</span><span class="meta-val"><span class="tag-pill tag-pill-soft">#语音识别</span> <span class="tag-pill tag-pill-soft">#流式推理</span> <span class="tag-pill tag-pill-soft">#多语言</span> <span class="tag-pill tag-pill-soft">#CTC</span></span></div>
<div class="meta-row"><span class="meta-key">arXiv</span><span class="meta-val mono">2611.41102</span></div>
<div class="meta-row"><span class="meta-key">发布</span><span class="meta-val">2026-11-30</span></div>
<div class="meta-row"><span class="meta-key">建议</span><span class="meta-val">⏳ 按需阅读</span></div>
</div>
</div>

<div class="opensource-banner opensource-banner-empty"><span class="oc-icon-sm">🔒</span><span>暂未在摘要中发现公开代码或 demo</span></div>
<div class="resources"><a class="rsrc rsrc-arxiv" href="https://arxiv.org/abs/2611.41102" target="_blank" rel="noopener">📄 arXiv</a><a class="rsrc rsrc-pdf" href="https://arxiv.org/pdf/2611.41102" target="_blank" rel="noopener">📑 PDF</a></div>

<div class="tldr-box">
<span class="tldr-tag">TL;DR</span>发布337M参数泰英中三语ASR模型，FastConformer编码器配CTC与注意力解码器，单权重支持三种解码模式并开源ONNX服务。
</div>

## 👥 作者与机构

**Chompakorn Chaksangchaichot** ¹

<sub>¹ = 第一作者　✉ = 通讯作者</sub>

## 📖 阅读建议

适合做多语言/低资源ASR工程落地与流式部署的读者。值得浏览而非通读：重点看§3模型与解码配置、表2泰语六组基准对比、以及流式look-ahead与CER的权衡曲线；若关注部署，直接看ONNX server与WebSocket流式部分。

## 🌍 研究背景

泰语ASR长期缺乏强开源基线，现有开源模型多为单语且推理成本固定，商业API虽准但不可自托管。FastConformer+CTC/注意力联合解码已在英语等大语种验证有效，但三语（泰/英/中）统一checkpoint、且能在服务端按负载切换贪心CTC与beam search的开放方案仍缺。本文要解决的是：用单一权重在精度与速度间可调，并给出可复现的ONNX推理服务。

## 💡 核心创新

1. FastConformer编码器+CTC头+注意力解码器联合，单checkpoint三种解码
2. 泰英中三语统一训练，71.5k小时公开+自建数据
3. 开源ONNX推理服务器，支持word boosting与WebSocket流式
4. 流式变体以1040ms look-ahead实现贪心CTC 15.21% CER

## 🏗️ 模型架构

输入为对数梅尔滤波器组特征，主干为FastConformer编码器（下采样卷积+Conformer块，337M总参数），输出接两支：CTC头用于贪心/前缀beam快速解码，注意力解码器用于beam search精解码。同一checkpoint可在服务时选择纯CTC贪心、CTC beam或注意力beam三种模式，实现速度-精度可调。流式变体通过限制look-ahead（1040ms）做分块编码。推理侧导出ONNX并由自建server承载，支持word boosting偏置与WebSocket流式接口。

## 📚 数据集

- 公开语料+自建数据（训练，合计71.5k小时，泰/英/中）
- 泰语六组基准（评估，加权CER）

## 📊 实验结果

| 指标 | 测试集 | 基线 | 本文 | 提升 |
| --- | --- | --- | --- | --- |
| 加权CER | 泰语六组基准 | 所有开源模型及除一家外的商业服务 | **13.48%（beam search）** | 低于全部开源模型 |
| CER | 泰语六组基准 | beam search 13.48% | **15.23%（贪心CTC）** | +1.75% CER，速度637×RT |
| CER | 泰语六组基准（流式） | 离线beam 13.48% | **15.21%（贪心CTC，1040ms look-ahead）** | +1.73% CER |

摘要给出：离线beam search加权CER 13.48%，优于全部开源模型、仅逊于一家商业服务；贪心CTC 15.23% CER下V100满载637×实时，beam search 241×实时；流式变体贪心CTC 15.21% CER、1040ms look-ahead。未给消融、英中分语种结果及与具体开源模型逐项对比数值。

## 🎯 结论与影响

最强结论是单checkpoint可在13.48%~15.23% CER间按服务成本调节，且637×实时吞吐具备自托管价值。对泰语ASR开源生态是实用补充，工业上可作为商业API的低成本替代基线；方法层面偏工程整合，对ASR算法方向推动有限。

## ⚠️ 局限与未解决问题

方法新颖性有限，主要是FastConformer+CTC/注意力的成熟组合与工程打包；摘要未给英/中分语种CER、未与具体开源模型逐项数值对比、无消融、未报显存与延迟分布；流式look-ahead 1040ms偏大，实时交互场景受限。

---

<div class="paper-footer"><span>评分：7.0</span><span>原始：7.0</span><a href="/audio-paper-daily/posts/2026-12-01/">← 返回 2026-12-01 速递</a></div>
