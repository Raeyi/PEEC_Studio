# thermal 2.0.3 / API 11 错误码

失败时 stderr 输出单行 UTF-8 JSON，字段为 `code`、`severity`、`message_dev`、`message_user_zh`、`user_action`、`module`、`trace_id`、`file_refs`、`recoverable`。模块码段只使用 `QS-TH-*`。

| 退出码 | 条件 | 处理 | QS 码 | user_action | 可恢复 |
| --- | --- | --- | --- | --- | --- |
| 0 | 阶段成功 | 进入下一阶段 | — | — | — |
| 2 | 输入格式、映射实体/材料选择或参数错误 | 修正输入 | `QS-TH-FMT-INPUT` | `check_input_files` | 是 |
| 2 | 路径越界 | 调整 dataRoot 内路径 | `QS-TH-CFG-PATH` | `check_input_files` | 是 |
| 2 | 基础热路、映射、源、边界或网表指纹过期 | 重跑对应上游阶段 | `QS-TH-CFG-BINDING` | `rerun_upstream` | 是 |
| 2 | 坐标功率点不在允许热面/容差内 | 修正坐标、目标层或容差 | `QS-TH-SRC-POINT_OUTSIDE` | `check_input_files` | 是 |
| 2 | 坐标点对应多个热面，层归属不明确 | 明确目标位置 | `QS-TH-SRC-POINT_AMBIGUOUS` | `check_input_files` | 是 |
| 2 | 稳态热网表无定温或对流锚定 | 增加有效边界 | `QS-TH-BC-NO_ANCHOR` | `edit_boundaries` | 是 |
| 3 | 输入不可读或输出不可写 | 检查文件及权限 | `QS-TH-IO-FILE` | `check_input_files` | 是 |
| 4 | 几何退化或数值矩阵错误 | 修正网格 | `QS-TH-NUM-GEOMETRY`、`QS-TH-NUM-CONSERVATION` | `rerun_upstream` | 是 |
| 4 | 温度或几何映射失败 | 检查网格及 OP0 | `QS-TH-NUM-MAPPING` | `check_input_files` | 是 |
| 5 | Windows SHA-256 服务失败 | 检查运行环境 | `QS-TH-EXEC` | `check_environment` | 是 |
| 6 | 同一案例已有热阶段运行 | 等待已有运行结束 | `QS-TH-RUN-LOCKED` | `retry_later` | 是 |

遗留 1.0.9 的其他 `QS-TH-*` 细分错误名沿用原程序；上表列出新阶段和新增源格式的主要归因。错误详情及路径同时记录在 `Result/logs/thermal/`。

