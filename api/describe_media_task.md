# DescribeUFileMediaTask — 查询转码任务

查询转码任务的状态与结果。传入 `TaskId` 查询单个任务，不传则按条件返回任务列表。

## 请求参数

| 参数 | 类型 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- | --- |
| Region | string | 是 | — | 任务所在地域，如 `cn-wlcb`。需与源存储空间地域一致 |
| TaskId | string | 否 | — | 任务 ID。不传时返回任务列表 |
| BucketName | string | 否 | — | 按源存储空间过滤 |
| Status | string | 否 | — | 按任务状态过滤 |
| Offset | int | 否 | `0` | 分页偏移量 |
| Limit | int | 否 | `20` | 单页返回条数，取值 1–1000 |

任务按地域存储，查询时必须指定 `Region`，不支持跨地域查询。

## 返回字段

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| TotalCount | int | 符合查询条件的任务总数（**非当前页条数**） |
| DataSet | array | 任务列表 |

**DataSet 元素**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| TaskId | string | 任务 ID |
| TaskName | string | 任务名称 |
| BucketName | string | 源视频所在存储空间 |
| SourceObject | string | 源视频路径 |
| OutputBucket | string | 输出存储空间 |
| OutputObject | string | 输出视频路径 |
| Template | string | 转码模板 |
| Status | string | 任务状态 |
| CTime | int | 创建时间，Unix 时间戳（秒） |
| MTime | int | 最后更新时间，Unix 时间戳（秒） |
| CompletedTime | int | 完成时间，Unix 时间戳（秒）；未完成时为 `0` |

## 任务状态

| 状态 | 说明 |
| --- | --- |
| `init` | 任务已创建，等待调度 |
| `running` | 转码进行中 |
| `success` | 转码成功，输出文件已生成（终态） |
| `fail` | 转码失败（终态） |

`init` 与 `running` 为中间状态，`success` 与 `fail` 为终态，到达终态后不再变化。失败态的取值是 `fail`，不是 `failed`。

## 行为说明

- 结果按 `CTime` 倒序返回，最新任务在前。
- `TotalCount` 为符合条件的任务总数，不是当前页条数。
- 传入 `TaskId` 但任务不存在时，返回错误码 `15118`，而不是空列表。
- 不传 `TaskId` 且无符合条件的任务时，返回 `TotalCount: 0` 与空列表。

## 请求示例

查询单个任务：

```json
{
    "Action": "DescribeUFileMediaTask",
    "Region": "cn-wlcb",
    "TaskId": "d935de87-e591-4b89-a1e4-2544a36457e4"
}
```

查询任务列表：

```json
{
    "Action": "DescribeUFileMediaTask",
    "Region": "cn-wlcb",
    "BucketName": "my-bucket",
    "Status": "success",
    "Offset": 0,
    "Limit": 20
}
```

## 返回示例

```json
{
    "Action": "DescribeUFileMediaTaskResponse",
    "RetCode": 0,
    "TotalCount": 1,
    "DataSet": [
        {
            "TaskId": "d935de87-e591-4b89-a1e4-2544a36457e4",
            "TaskName": "video-upscale-001",
            "BucketName": "my-bucket",
            "SourceObject": "video/input.mp4",
            "OutputBucket": "my-bucket",
            "OutputObject": "video/output-1080p.mp4",
            "Template": "VIS-1080P-UMedia",
            "Status": "success",
            "CTime": 1792468090,
            "MTime": 1792468274,
            "CompletedTime": 1792468274
        }
    ]
}
```

## 轮询建议

- **查询间隔建议不低于 1 分钟。** 任务提交后需等待调度，状态不会立即变化，过于频繁的查询不会加快处理。
- **务必处理 `fail` 状态。** 只等待 `success` 会在任务失败时陷入无限等待。
- 转码耗时取决于源视频的分辨率与时长，与所选模板关系不大。短视频通常在数分钟内完成，长视频请预留更多时间。
