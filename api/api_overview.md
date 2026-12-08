# 接口概览与调用流程

本产品共 4 个接口：超分转码任务的创建与查询、视频质量评测任务的创建与查询。

## 调用方式

所有接口均为 **POST**，请求体为 JSON，通过 `Action` 字段区分接口名。

```
POST https://api.ucloud.cn/
Content-Type: application/json
```

请求需携带 UCloud OpenAPI 公共参数（`Action`、`PublicKey`、`Signature` 等），签名算法与公共参数详见 UCloud 开放平台的《API 调用方式》文档，本文只列出各接口的业务参数。

## 公共返回字段

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| Action | string | 固定为 `<请求Action>Response` |
| RetCode | int | `0` 表示成功，非 0 表示失败，见 [错误码](/ame/api/error_code.md) |
| Message | string | 仅失败时返回，错误描述 |

## 数据隔离

所有查询接口均强制以公司 ID 与项目 ID 作为查询条件，无法跨公司或跨项目查询他人任务。

## 接口一览

| 接口 | 说明 |
| --- | --- |
| [CreateUFileMediaTask](/ame/api/create_media_task.md) | 创建超分转码任务，返回任务 ID |
| [DescribeUFileMediaTask](/ame/api/describe_media_task.md) | 查询转码任务状态与结果，支持单个查询与列表查询 |
| [CreateUFileMediaEvalTask](/ame/api/create_eval_task.md) | 创建画质评测任务，返回任务 ID |
| [DescribeUFileMediaEvalTask](/ame/api/describe_eval_task.md) | 查询评测任务状态与质量评分 |

## 推荐调用流程

### 超分转码

```
CreateUFileMediaTask  →  拿到 TaskId
         ↓
DescribeUFileMediaTask  轮询 Status
         ↓
Status 变为 success / fail 后停止轮询
```

- 轮询间隔建议 **不低于 1 分钟**，实测后端接单延迟从数十秒到 10 分钟不等，首次状态变化不会立刻出现。
- 务必同时处理 `fail`，只等 `success` 会在任务失败时陷入无限等待。注意失败态取值是 `fail`，不是 `failed`。
- 状态 `success` 后，从返回的 `OutputBucket` 与 `OutputObject` 获取成片。

### 画质评测

```
CreateUFileMediaEvalTask  →  拿到 TaskId
         ↓
DescribeUFileMediaEvalTask  轮询 Status
         ↓
Status 变为 success 后读取 QualityScore；fail 时无评分
```

评测只对单个视频打分。要做超分前后对比，分别对源视频与成片各提交一次评测，再比较两次的 `Score`。

## 实测性能参考

测试环境实测数据（标准版模板 `MP4-*`，源文件均为 mp4）：

| 源文件大小 | 模板 | 输出大小 | 处理耗时 |
| --- | --- | --- | --- |
| 1.80 MB | `MP4-1080P-UHD-UMedia` | 5.42 MB | 17 秒 |
| 3.77 MB | `MP4-1080P-UHD-UMedia` | 6.96 MB | 262 秒 |
| 3.77 MB | `MP4-4K-UHD-UMedia` | 17.62 MB | 252 秒 |
| 3.16 MB | `MP4-1080P-UHD-UMedia` | 21.80 MB | 735 秒 |
| 3.16 MB | `MP4-4K-UHD-UMedia` | 39.37 MB | 714 秒 |

两点结论：

1. 耗时主要由源视频的分辨率与帧数决定，与目标模板关系不大。同一源文件换用 4K 模板，产出体积增加 1.8–2.5 倍，耗时基本持平。
2. 源文件大小不能用来预估耗时，实际耗时取决于分辨率与帧数。

> 以上为少量样本，仅作量级参考，不作为容量规划依据。
