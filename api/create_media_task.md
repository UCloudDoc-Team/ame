# CreateUFileMediaTask — 创建转码任务

提交一个视频超分转码任务。接口为异步接口，返回任务 ID 后任务在后台执行，需通过查询接口获取进度。任务创建后的初始状态为 `init`。

## 请求参数

| 参数 | 类型 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- | --- |
| TaskName | string | 是 | — | 任务名称，便于识别，不要求唯一 |
| BucketName | string | 是 | — | 源视频所在存储空间名称 |
| SourceObject | string | 是 | — | 源视频完整路径，如 `testvideo/a.mp4` |
| OutputObject | string | 是 | — | 输出视频完整路径，如 `testvideo/a_output.mp4` |
| OutputBucket | string | 否 | 同 BucketName | 输出存储空间，必须与源存储空间在同一地域 |
| Template | string | 是 | — | 转码模板，取值见「转码模板」 |
| ProjectId | string | 否 | — | 项目标识 |

任务所属地域由 `BucketName` 自动确定，无需指定。

## 返回字段

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| TaskId | string | 任务 ID（UUID v4），用于后续查询 |

## 校验规则

1. `Template` 必须在支持名单内，否则返回 15117。
2. 同一存储空间内，`OutputObject` 不可与 `SourceObject` 相同，否则返回 15017。
3. `OutputBucket` 与 `BucketName` 必须属于同一地域，否则返回 15017。
4. 源存储空间与输出存储空间都要通过归属权限校验，否则返回 15010。
5. 源文件按后缀校验格式，后缀不在支持列表内返回 15122。

!> 接口**不校验源视频是否真实存在**。源视频不存在时任务仍会创建成功，失败要到转码阶段才暴露。

## 转码模板

模板同时决定**输出分辨率**与**超分版本**。三个版本互不通用，模板名不能混填。

| 版本 | 模板 | 输出分辨率 |
| --- | --- | --- |
| 标准版 | `MP4-720P-UHD-UMedia` | 720P |
| 标准版 | `MP4-1080P-UHD-UMedia` | 1080P |
| 标准版 | `MP4-2K-UHD-UMedia` | 2K |
| 标准版 | `MP4-4K-UHD-UMedia` | 4K |
| 大模型版 | `VIS-720P-UMedia` | 720P |
| 大模型版 | `VIS-1080P-UMedia` | 1080P |
| 大模型版 | `VIS-2K-UMedia` | 2K |
| 大模型版 | `VIS-4K-UMedia` | 4K |
| 专业版 | `VIS-720P-UMedia_Pro` | 720P |
| 专业版 | `VIS-1080P-UMedia_Pro` | 1080P |
| 专业版 | `VIS-2K-UMedia_Pro` | 2K |
| 专业版 | `VIS-4K-UMedia_Pro` | 4K |

输出分辨率高于源视频分辨率时执行超分处理。输出文件体积通常显著大于源文件，分辨率越高增幅越大。

!> 三个版本的单价差异很大（专业版约为标准版的 11 倍），提交前请确认模板名与预期版本一致。不带后缀的 `VIS-` 是大模型版，容易被误认为专业版的变体。

## 请求示例

```json
{
    "Action": "CreateUFileMediaTask",
    "TaskName": "video-upscale-001",
    "BucketName": "my-bucket",
    "SourceObject": "video/input.mp4",
    "OutputBucket": "my-bucket",
    "OutputObject": "video/output-1080p.mp4",
    "Template": "VIS-1080P-UMedia",
    "ProjectId": "org-xxxxxx"
}
```

## 返回示例

```json
{
    "Action": "CreateUFileMediaTaskResponse",
    "RetCode": 0,
    "TaskId": "d935de87-e591-4b89-a1e4-2544a36457e4"
}
```

## 注意事项

- 返回 `RetCode: 0` 仅表示任务已成功创建，不代表转码完成。
- 转码完成后，输出文件会覆盖输出路径上的同名文件，请确认该路径可写。
- 任务创建后无法取消或修改参数，需要调整请重新创建。
- 同一账号下任务名称可重复，请以 `TaskId` 作为唯一标识。
