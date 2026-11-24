# dc_resistance 2.0.2 / API 14 错误码

失败时 stderr 输出 QS JSON：`code`、`severity`、`message_dev`、`message_user_zh`、`user_action`、`module`、`trace_id`、`file_refs`、`recoverable`。

| 退出码 | QS 码 | 含义 |
| --- | --- | --- |
| 2 | `QS-DC-FMT-INPUT` | 输入格式、路径或配置无效 |
| 2 | `QS-DC-CFG-BINDING` | 网格与基础缓存不一致，重跑 extract |
| 3 | `QS-DC-IO-FILE` | 文件读写失败 |
| 4 | `QS-DC-NUM-SOLVE` | 几何或数值求解失败 |
| 5 | `QS-DC-EXEC` | 系统加密服务失败 |
