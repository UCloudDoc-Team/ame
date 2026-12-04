# DescribeUFileMediaEvalTask — 查询评测结果与质量评分

查询评测任务的状态与结果。传入 `TaskId` 查询单个任务，不传则按条件返回任务列表。

## 请求参数

| 参数 | 类型 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- | --- |
| Region | string | 是 | — | 任务所在地域 |
| TaskId | string | 否 | — | 任务 ID。不传时返回任务列表 |
| BucketName | string | 否 | — | 按原视频所在存储空间过滤 |
| Status | string | 否 | — | 按任务状态过滤 |
| Offset | int | 否 | `0` | 分页偏移量 |
| Limit | int | 否 | `20` | 单页返回条数，取值 1–1000 |

## 返回字段

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| TotalCount | int | 符合条件的任务总数 |
| DataSet | array | 评测任务列表 |

**DataSet 元素**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| TaskId | string | 评测任务 ID |
| TaskName | string | 任务名称 |
| BucketName | string | 原视频所在存储空间 |
| SourceObject | string | 原视频路径 |
| Status | string | 任务状态 |
| QualityScore | object | 质量评分，结构见下；评测未完成时不返回该字段 |
| EvaluationDetail | string | 评测明细，由评测服务回写；无内容时不返回该字段 |
| CTime | int | 创建时间，Unix 时间戳（秒） |
| MTime | int | 最后更新时间，Unix 时间戳（秒） |
| CompletedTime | int | 完成时间，Unix 时间戳（秒）；未完成时为 `0` |

## QualityScore 结构

除 `Score` 外，其余维度均为 0–1 的强度或概率值。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| Score | float | 整体质量分数，取值 0–5，分值越大画质越好 |
| Block | float | 压缩噪声与块效应强度，取值 0–1 |
| Blur | float | 模糊程度，取值 0–1 |
| Noise | float | 噪声强度，取值 0–1 |
| Aesthetics | float | 美学评分，取值 0–1 |
| Color | float | 色彩丰富程度，取值 0–1 |
| LowContrast | float | 对比度偏低概率，取值 0–1 |
| OverSharpen | float | 过度锐化概率，取值 0–1 |
| Sandwich | float | 三明治效应概率，取值 0–1 |

!> `Score` 与其他维度的方向相反：`Score` 越高越好，而 `Block`、`Blur`、`Noise`、`LowContrast`、`OverSharpen`、`Sandwich` 越高表示该类问题越严重，`Aesthetics`、`Color` 越高越好。设置阈值时不要混用方向。

## 行为说明

- 结果按 `CTime` 倒序返回，最新任务在前。
- 传入 `TaskId` 但任务不存在时，返回错误码 `15120`。
- 不传 `TaskId` 且无符合条件的任务时，返回 `TotalCount: 0` 与空列表。
- 不支持按模板过滤，评测任务没有模板相关字段。
- 评测只处理分辨率不超过 1920×1080 的输入视频，更高分辨率的成片需先降分辨率再提交。详见 [使用限制](/ame/introduction/use_limit.md)。

## 请求示例

```json
{
    "Action": "DescribeUFileMediaEvalTask",
    "Region": "cn-wlcb",
    "TaskId": "45ddfd24-3a79-4738-a589-7e8492e82c11"
}
```

## 返回示例

```json
{
    "Action": "DescribeUFileMediaEvalTaskResponse",
    "RetCode": 0,
    "TotalCount": 1,
    "DataSet": [
        {
            "TaskId": "45ddfd24-3a79-4738-a589-7e8492e82c11",
            "TaskName": "eval-1080p-final",
            "BucketName": "my-bucket",
            "SourceObject": "video/output-1080p.mp4",
            "Status": "success",
            "QualityScore": {
                "Score": 4.12,
                "Block": 0.08,
                "Blur": 0.11,
                "Noise": 0.07,
                "Aesthetics": 0.63,
                "Color": 0.58,
                "LowContrast": 0.04,
                "OverSharpen": 0.09,
                "Sandwich": 0.02
            },
            "CTime": 1792468300,
            "MTime": 1792468420,
            "CompletedTime": 1792468420
        }
    ]
}
```

## 判读建议

超分后 `Score` 应上升、`Blur` 应明显下降。如果 `OverSharpen` 显著升高，说明该档位对这类片源锐化过度，可以降一档目标分辨率或换用更高版本的模板再试。
