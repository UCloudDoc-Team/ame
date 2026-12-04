# 概览

智能媒体处理（AME）提供基于 AI 超分（Super Resolution）的视频画质增强能力：把低分辨率、画质受损的视频重建到更高分辨率档位，并对视频输出可量化的画质评分。服务直接读写对象存储 UFile（US3）中的文件，源视频与成片都留在您自己的存储空间中。

当前开放两项能力：

- **视频超分转码**：按 720P / 1080P / 2K / 4K 四档预置模板，把源视频放大到目标分辨率，并在同一条处理管道内完成去噪、去模糊等画质修复。同一档位提供标准版、大模型版、专业版三种超分版本，效果与价格依次递增。
- **画质评测**：对单个视频输出 0–5 的整体质量分，以及块效应、模糊、噪声、美学、色彩等 8 个维度的子分，用于量化超分前后效果。

典型使用场景包括 AIGC 生成视频的超分交付、老片与翻录素材的高清重制、UGC 视频画质修复。产品同时提供控制台操作与 OpenAPI 两种使用方式。

> 当前仅支持 `cn-wlcb`（华北-乌兰察布）地域，详见 [使用限制](introduction/use_limit.md)。

#### <center>[了解](#1了解)   |   [购买及付费](#2购买及付费)   |   [使用指南](#3使用指南)   |   [常见问题](#4常见问题)</center>

## 1.了解

从产品定位、能力边界和应用场景入手，快速判断本产品是否适合您的业务。

- [产品概述](introduction/concept.md)
- [功能概览](introduction/functions.md)
- [使用限制](introduction/use_limit.md)
- [词汇表](_glossary.md)

## 2.购买及付费

超分转码与画质评测均为后付费服务，与 UFile 的存储、流量费用分开计费。

- [计费规则](bill/billing_rules.md)

## 3.使用指南

- 快速上手
  - [使用控制台完成第一次超分转码](quick/how_to_use.md)
- 接口说明
  - [接口概览与调用流程](api/api_overview.md)
  - [CreateUFileMediaTask — 创建转码任务](api/create_media_task.md)
  - [DescribeUFileMediaTask — 查询转码任务](api/describe_media_task.md)
  - [CreateUFileMediaEvalTask — 创建评测任务](api/create_eval_task.md)
  - [DescribeUFileMediaEvalTask — 查询评测结果](api/describe_eval_task.md)
- [错误码与返回说明](api/error_code.md)

## 4.常见问题

- 任务与状态相关
  - [任务一直停留在 init 或 running 怎么办](faq.md#任务长时间没有状态变化)
- 画质与模板选择
  - [如何判断某一档模板是否适合这批片源](faq.md#如何判断某一档模板是否适合这批片源)
