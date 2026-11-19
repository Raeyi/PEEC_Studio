# GDS2GEO 错误码登记

本模块各注册阶段使用 manifest 的 `errorContract.type=none`：程序以进程退出码表达结果，不输出 `qs-json-stderr` 结构化错误行，也不自行定义或伪造 QS 细分码。task_layer 将业务非零退出统一归一为 `QS-TL-MOD-EXEC`，并保留原始 `exitCode`、参数、完整 stdout/stderr、程序版本与诊断。退出码优先于残留文件与 JSON 中的 `success` 字段；stderr 非空不等于失败。阶段完成要同时核对本次调用应产出的全部正式工件（`both` 须同时核对两侧）。

六个程序的裸退出码如下。成功一律 `0`；失败为非零。诊断主要是带程序名的文本，机器流程应先检查进程退出码，再保留完整输出。

| 程序 | 退出码 | 触发条件 | 可恢复性与处置 |
| --- | --- | --- | --- |
| GDS2GEO | `0` | 所选命令成功；帮助/版本查询也返回 0 | 核对本次请求的全部正式件；`both` 须同时核对两侧。等待进程结束后再读取 |
| GDS2GEO | `2` | 参数、输入、路径或配置无效（含直出误传 `--runtime-dir`、GDS/工艺初检不合法） | 按首条诊断修改后重试；受损模型从源输入重建，不手改摘要或删除单位声明 |
| GDS2GEO | `5` | 运行、几何、Gmsh、互斥或发布失败 | 检查路径权限、可用空间、共享库锁与原几何后重试 |
| GDS2GEO | `6` | 内部异常 | 保留最小复现输入与日志 |
| GEO2MSH | `0` | 请求成功 | 核对 MSH 与配套 mapping |
| GEO2MSH | `2` | 请求、输入映射或设置无效（目标、输入包、单位/摘要初检不符） | 按诊断修改后重试；保持输入配套 |
| GEO2MSH | `5` | Gmsh、几何/网格校验、发布或互斥失败 | 保留原 GEO、mapping、库身份和对应诊断再重试 |
| GEO2MSH | `6` | 兼容子命令 `export-thermal-entities` 的内部异常 | 保留最小复现输入与日志 |
| GEOEDIT | `0` | 已发布两件（geo + mapping） | 核对两件配套 |
| GEOEDIT | `2` | 请求或输入非法 | 修正输入后重试 |
| GEOEDIT | `5` | 几何判定、Gmsh、互斥或成对发布失败 | 核实坐标、几何归属和配套的 mapping 后重试，失败后检查发布事务诊断 |
| MSHCHECK | `0` | 已完成检测（可以发现问题，issueCount 可非零） | 完成 ≠ 网格干净；仅 Tri3 表面 + 连通性检查（`--check all`） |
| MSHCHECK | `2` | 参数或路径无效 | 修正后重试 |
| MSHCHECK | `3` | 读取、解析或检测失败 | 核对输入类型、读写权限 |
| MSHCHECK | `4` | 输出失败 | 核对目标路径、写权限 |
| MSHFIX | `0` | 命令完成 | 仅在 verify 通过后才接受修复网格 |
| MSHFIX | `2` | 参数、计划或操作无效 | 按诊断修正 |
| MSHFIX | `3` | 输入/协议/绑定不符 | 核对源 MSH 与协议 |
| MSHFIX | `4` | Gmsh 运行失败 | 检查 gmsh.exe 与 PATH |
| MSHFIX | `5` | 缺少受支持的安全修复 | 无可执行动作，保留原网格、不调 heal |
| MSHFIX | `6` | 验证失败 | 不采用修复结果 |
| MSHFIX | `7` | 输出/事务冲突或恢复失败 | 检查发布事务诊断 |
| MSHFIX | `8` | 检测器定位、版本或执行失败 | 检查 mshcheck/mshfix 版本与安装 |
| MDBMS | `0` | 完成 | 核对库文件与归档 |
| MDBMS | `1` | 参数、库文件、操作或输出失败 | 检查 `--materials-library`、可写目录、ID、输入 JSON 及锁占用，保留原库与归档 |

Windows 启动失败、异常退出、取消，与已成功启动程序的业务退出码分别记录；平台将业务非零退出归一为 `QS-TL-MOD-EXEC`。mshfix 的 plan/heal/verify 在 manifest 分别为 mshfix_plan/mshfix_heal/mshfix_verify。
