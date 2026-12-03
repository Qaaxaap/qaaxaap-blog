---
title: 为什么要重构 powerlevel11k
date: 2026-12-03 23:00:33
tags:
    - 开发笔记
lang: zh-cn
alt_url: /2026/12/03/why-im-refactoring-powerlevel11k/
---

写这篇文章纯属难绷😅

如果你了解我，肯定知道我有项目 [Powerlevel11k](https://github.com/Qaaxaap/powerlevel11k)，
但截止到写这篇文章的 `a36a6d7`，其仍然存在的巨大的理解债，在 v1.0.0-alpha1 之前，
几乎是 wish coding 地去写的，虽然在后续进行了各处缝缝补补的小重构，但仍然存在的莫名其妙的屎山、
意义不明的结构性问题。

出于此缘由，我将重构 p11k。并且新 p11k 将始终保持 [![Vibe-Scale 1.0(V2|U0|T0): Significant AI, fully reviewed](https://img.shields.io/badge/Vibe--Scale%201.0(V2%7CU0%7CT0)-Significant%20AI%2C%20fully%20reviewed-1f77b4)](https://github.com/vibesdk/vibe-scale/blob/main/scale/vibe-1.md#v2-u0-t0-score-10--significant-ai-fully-reviewed) 或更低。并且将会持续附带开发文档。

一个趣闻是，这篇的标题是 AI 起的 但我感觉比较有乐子 所以就采用了😄

感觉没什么要说的了，先这样。