# GDS2GEO 1.4.1 阶段错误码

九个注册阶段均声明 `errorContract.type=qs-json-stderr`。平台启动 manifest 中的阶段入口。子进程正常结束时，退出码 0 表示命令完成，非零表示失败。失败时 stderr 输出一行 UTF-8 JSON。平台按 `code` 归因，并保留退出码、stdout、stderr 和产物。网格检测返回 0 时仍可能发现问题，应读取检测报告。

## 记录字段

| 字段 | 类型 | 内容 |
| --- | --- | --- |
| `code` | string | 本表对应的 `QS-GDS-*` 模块码。 |
| `severity` | string | `error` 或 `fatal`。 |
| `message_dev` | string | 程序或阶段、退出码及底层诊断，诊断过长时保留末尾约 4 KiB。 |
| `message_user_zh` | string | 可显示给用户的中文说明。 |
| `user_action` | string | 用户下一步可以采取的操作。 |
| `module` | string | 固定值 `gds2geo`。 |
| `trace_id` | string | 本次错误的追踪标识。 |
| `file_refs` | array | 关联文件列表，本版返回空数组。诊断中可能包含实际路径。 |
| `recoverable` | boolean | `true` 表示用户处理提示事项后可重试。`false` 时保留复现资料交给维护方。 |

## 退出码与处理

先按阶段，再按退出码查表。同一退出码在不同程序中可以表示不同问题。`em_geo`、`thermal_geo` 由 gds2geo 直接报告。`em_msh`、`thermal_msh` 由 geo2msh 直接报告。以下“修复三阶段”指 `mshfix_plan`、`mshfix_heal`、`mshfix_verify`，共享修复引擎错误分类。

| 阶段 | 退出码 | QS 码 | 含义 | user_action | 可恢复 |
| --- | ---: | --- | --- | --- | --- |
| em_geo、thermal_geo | 2 | QS-GDS-CFG-GEOMETRY | 参数、输入、路径或配置无效 | 核对 GDS、叠层、材料库及输出路径。 | 是 |
| em_geo、thermal_geo | 5 | QS-GDS-RUN-GEOMETRY | 构建、几何处理、Gmsh、互斥或发布失败 | 查看源模型、Gmsh 和输出事务诊断后重试。 | 是 |
| em_geo、thermal_geo | 6 | QS-GDS-RUN-INTERNAL | 程序内部异常 | 保留输入、程序版本和日志并联系模块维护方。 | 否 |
| em_msh、thermal_msh | 2 | QS-GDS-CFG-MESH | 请求、几何、输入映射或网格设置无效 | 核对目标、GEO、材料映射和网格尺寸设置。 | 是 |
| em_msh、thermal_msh | 5 | QS-GDS-RUN-MESH | Gmsh、几何或网格校验、互斥或发布失败 | 核对几何与材料映射、Gmsh 运行时及输出诊断。 | 是 |
| geoedit | 2 | QS-GDS-CFG-EDIT | 请求、参数或输入路径无效 | 核对输入 GEO、映射和编辑请求。 | 是 |
| geoedit | 5 | QS-GDS-RUN-EDIT | 几何判定、Gmsh、互斥或成对发布失败 | 核对编辑坐标、所属实体和输出事务诊断。 | 是 |
| mshcheck | 2 | QS-GDS-CFG-CHECK | 命令参数、路径选项或检查项无效 | 核对输入网格、检测选项和输出位置。 | 是 |
| mshcheck | 3 | QS-GDS-RUN-CHECK | 输入网格读取、解析或检测失败 | 检查网格是否完整并查看检测诊断。 | 是 |
| mshcheck | 4 | QS-GDS-IO-CHECK | 检测报告输出失败 | 确认输出目录存在、可写且空间足够。 | 是 |
| 修复三阶段 | 2 | QS-GDS-CFG-REPAIR | 参数、操作、计划无效或没有可执行的连接动作 | 核对所选修复操作和计划中可执行的动作。 | 是 |
| 修复三阶段 | 3 | QS-GDS-CFG-BINDING | 输入格式、报告版本、来源或工件绑定不符 | 核对源网格、检测报告、计划及其对应的路径和哈希。 | 是 |
| 修复三阶段 | 4 | QS-GDS-RUN-GMSH | 旧修复程序将 Gmsh 执行和部分内部异常均归于 4。例如 verify 在计算缺失输入的哈希时也返回 4。 | 查看底层诊断，核对工件可读性、源几何及 Gmsh 运行时。 | 是 |
| 修复三阶段 | 5 | QS-GDS-RUN-UNSUPPORTED | 找不到受支持的安全修复操作 | 查看检测报告并调整几何或网格，再生成修复计划。 | 是 |
| 修复三阶段 | 6 | QS-GDS-RUN-VERIFY | 修复后验证未通过 | 保留原网格，核对验证报告后重新规划修复。 | 是 |
| 修复三阶段 | 7 | QS-GDS-IO-REPAIR | 输出事务、发布冲突或恢复失败 | 核对输出权限、事务诊断和原文件，再重试。 | 是 |
| 修复三阶段 | 8 | QS-GDS-RUN-DETECTOR | 无法定位、校验版本或运行检测器 | 核对 --detector 路径、检测程序版本及其执行权限。 | 是 |
| qs-stage | 2 | QS-GDS-RUN-ADAPTER | 阶段选择器缺失或未注册，平台应按 manifest 的 executable 和 argsTemplate 调用 | 核对启动器和配套程序的安装、访问权限和系统运行环境。 | 是 |
| qs-stage | 5（geoedit）、3（mshcheck）、8（修复三阶段） | QS-GDS-RUN-ADAPTER | 适配程序无法建立调用、启动配套程序或转发诊断 | 核对启动器和配套程序的安装、访问权限和系统运行环境。 | 是 |
| 全部注册阶段 | 其他非零值 | QS-GDS-RUN-UNEXPECTED | 子程序返回了该阶段未登记的状态 | 保留退出码、输入及诊断日志并联系模块维护方。 | 否 |

## Windows 集成

`geoedit`、`mshcheck` 和修复三阶段由 manifest 启动同目录的 `qs-stage.exe`，阶段选择器后的参数按原 CLI 传递。适配程序继承进程工作目录和环境，转发 stdin、stdout，返回子程序退出码。成功时原始 stderr 在子程序结束后转发，失败时将底层诊断尾部写入单行错误记录。直接执行上述旧工具时仍使用各自原生的诊断格式。

启动子进程前将包中 `tools/gmsh` 的绝对目录加入 PATH，使原版 mshfix 能加载 Gmsh DLL。Windows 加载器因缺少 DLL 终止子进程时，数值为 0xC0000135（3221225781），适配程序按 `QS-GDS-RUN-UNEXPECTED` 透传该数值。如果平台无法创建阶段进程，或进程被外部终止且来不及输出记录，应由平台记录启动或终止原因。MDBMS 和 ALPSRunner 使用各自模块的契约与码段。
