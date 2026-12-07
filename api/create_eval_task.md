# CreateUFileMediaEvalTask — 创建评测任务

提交一个画质评测任务，对指定视频做多维度画质打分。接口为异步接口，创建只返回任务 ID，评分在评测完成后回写。

评测只针对视频本身，不涉及转码目标参数，也不返回模板推荐。

## 请求参数

| 参数 | 类型 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- | --- |
| TaskName | string | 是 | — | 评测任务名称 |
| BucketName | string | 是 | — | 待评测视频所在存储空间 |
| SourceObject | string | 是 | — | 待评测视频完整路径 |
| ProjectId | string | 否 | — | 项目标识 |

任务所属地域由 `BucketName` 自动确定，无需指定。

## 返回字段

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| TaskId | string | 评测任务 ID（UUID v4） |

## 评分什么时候能拿到

创建接口只返回 `TaskId`，**质量评分是异步产出的**：评测服务跑完后把评分回写到任务记录。调用方通过 [DescribeUFileMediaEvalTask](/ame/api/describe_eval_task.md) 轮询 `Status`，变为 `success` 后读取 `QualityScore`；任务未完成时查询接口不返回该字段，`fail` 状态没有评分。

## 请求示例

```json
{
    "Action": "CreateUFileMediaEvalTask",
    "TaskName": "eval-1080p-final",
    "BucketName": "my-bucket",
    "SourceObject": "video/output-1080p.mp4",
    "ProjectId": "org-xxxxxx"
}
```

## 返回示例

```json
{
    "Action": "CreateUFileMediaEvalTaskResponse",
    "RetCode": 0,
    "TaskId": "45ddfd24-3a79-4738-a589-7e8492e82c11"
}
```

## 注意事项

- **输入视频分辨率不能超过 1920×1080**。分辨率更高的视频（如 2K、4K 成片）需要先降到 1080P 以内再提交评测。
- 一次只接受一个视频，不提供两个文件之间的直接对比。要做超分前后对比，对源视频与成片各提交一次评测。
- 评测任务与转码任务相互独立，没有字段互相引用，需要通过存储空间与路径自行关联。
- 同一账号下任务名称可重复，请以 `TaskId` 作为唯一标识。
- 任务创建后无法取消或修改参数，需要调整请重新创建。
