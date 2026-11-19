# Compact EM 错误码登记

模块 `compact_em` · 软件 2.0.0 · API 8 · `qs-json-stderr`

## 读取规则

模块失败时在 stderr 输出一行 UTF-8 JSON。平台取最后一条 `severity` 为 `error` 或 `fatal` 的记录。`code` 用于归因，`message_dev` 提供开发排查信息，`message_user_zh` 提供中文提示。`user_action` 为界面动作键，`file_refs` 列出相关文件路径，`recoverable` 表示修改输入或环境后是否可重试。

`module` 为 `compact_em`。平台为同一次运行设置 `QS_TRACE_ID`，推荐格式为 `qs-<yyyymmdd>-<hhmm>-<rand>`，模块在三个阶段原样回填该值。独立调用缺少有效注入时使用本地追踪号。若已建立可写日志目录，同一诊断还写入 `Result/logs/compact_em/<阶段>-<trace_id>.jsonl` 或指定的 `--runtime-dir`。含非文件名字符的追踪号仍在 JSON 中原样回填，日志文件名使用本地安全后缀。日志不可写或可选回执失败时可追加 `warning`，计算退出码取决于原有执行结果。

以下示例显示九个字段。实际记录为单行。

```json
{"code":"QS-COMM-DATA-STALE","severity":"error","message_dev":"Input fingerprint differs from extraction.","message_user_zh":"结果与上游文件或输入不一致，请重新运行。","user_action":"rerun_upstream","module":"compact_em","trace_id":"qs-20261119-0931-demo","file_refs":["Result/gds2geo/em_msh/model_em.msh"],"recoverable":true}
```

## 退出码和处理

三个阶段均以 `0` 表示成功。下表的退出码按该记录为失败主因时填写。可选回执、诊断日志失败所产生的 `warning` 保留本次已有退出码。提取退出 `2` 对应非标准异常，求解的全部失败均退出 `1`，后处理仅 `UsageError`（如未知参数或 `--data-root` 给出后缺值）退出 `2`，其余失败退出 `1`。

| 退出码 | 条件 | 处理 | QS 码 | 用户动作 | 可恢复 |
| --- | --- | --- | --- | --- | --- |
| 1 | 同一算例的另一个阶段持有模块锁。 | 等待该阶段结束再重试。 | `QS-COMM-MODULE-BUSY` | `wait_for_running_stage` | `true` |
| 1 | 缺少已完成的上游阶段、模型、索引或状态。 | 按 extract → solve → post 顺序补跑先决阶段。 | `QS-COMM-DEPS-NOT_READY` | `rerun_upstream` | `true` |
| 1 | 已绑定路径、字节指纹或阶段状态发生变化，或阶段执行时输入被更新。 | 重新提取当前网格、材料、源和设置，再运行后续阶段。 | `QS-COMM-DATA-STALE` | `rerun_upstream` | `true` |
| 1 | 发现被拒绝的旧输入或相互冲突的输入组织。 | 按本版布局准备输入，按 `file_refs` 定位旧件。 | `QS-PEEC-FMT-INPUT_LEGACY_NAME_REJECTED` | `check_input_files` | `true` |
| 1 | 必需输入或直接打开的文件缺失。 | 核对路径、上游产物和共享材料库注入。 | `QS-PEEC-IO-FILE_NOT_FOUND` | `check_input_files` | `true` |
| 1 | 文件系统明确报告访问被拒绝。 | 检查文件的访问权限和占用。 | `QS-PEEC-IO-FILE_PERMISSION_DENIED` | `check_file_permissions` | `true` |
| 1 | 文件损坏或截断，模型校验失败，或源绑定的网格 SHA-256 不符。 | 核对 `file_refs`，重新生成受影响的网格、源绑定或模型。 | `QS-PEEC-IO-FILE_CORRUPTED` | `rerun_upstream` | `true` |
| 1 | 可读取的文件标识不属于受支持容器。 | 核查文件来源并提供本模块生成的有效模型。 | `QS-PEEC-IO-FILE_MAGIC_BAD` | `check_input_files` | `false` |
| 1 | 已识别的程序产物使用不兼容的版本。 | 用本批阶段程序重新生成工件。 | `QS-PEEC-IO-FILE_VERSION_MISMATCH` | `rerun_upstream` | `true` |
| 1 | 输出目录不可写。 | 为算例提供可写输出目录并重试。 | `QS-PEEC-IO-DIR_NOT_WRITABLE` | `check_output_directory` | `true` |
| 1 | 文件系统明确报告设备空间不足。 | 释放磁盘空间后重试。 | `QS-PEEC-IO-DISK_FULL` | `check_output_directory` | `true` |
| 1 | 不能打开、写入或提交必需的输出文件。 | 检查磁盘、输出路径和权限后重试。 | `QS-PEEC-IO-FILE_WRITE_FAILED` | `check_output_directory` | `true` |
| 1 | 其他文件系统操作失败。 | 按 `message_dev` 的系统错误及 `file_refs` 检查原因。 | `QS-PEEC-IO-FILE_OPERATION_FAILED` | `check_input_files` | `true` |
| 1 | JSON 语法错误，包括重复对象键。 | 按诊断中的文件及位置修正 JSON。 | `QS-PEEC-FMT-JSON_INVALID` | `check_input_files` | `true` |
| 1 | 缺少所需字段、字段类型或取值非法，或材料库/映射版本及引用不符合要求。 | 核对 `file_refs`。材料库和映射均使用 schema 2，并核对材料 ID 和实体编号。 | `QS-PEEC-FMT-JSON_SCHEMA_VIOLATION` | `check_input_files` | `true` |
| 1 | 主网格格式、标签、单元类型或单位段非法。 | 按说明重新导出支持的 Gmsh 网格。 | `QS-PEEC-FMT-MSH_INVALID` | `check_mesh` | `true` |
| 1 | 需要的 PEC 面缺失，或兼容路径中的物理分组缺失。 | 检查网格中的求解面和对应标记。 | `QS-PEEC-FMT-MSH_PHYSICAL_TAG_MISSING` | `check_mesh_physical_groups` | `true` |
| 1，post 用法错误时 2 | 参数缺失、路径或设置非法，或平台模式收到不允许的选项。 | 按 `message_dev` 修正调用或设置。 | `QS-PEEC-FMT-SETTING_INVALID` | `edit_settings` | `true` |
| 1 | 使用已知不支持或不应出现在设置文件中的字段。 | 按设置契约纠正字段或改用对应 CLI 参数。 | `QS-PEEC-FMT-SETTING_UNKNOWN_KEY` | `edit_settings` | `true` |
| 1 | 计算或输入出现非有限数值。 | 检查输入范围、网格、材料和设置。 | `QS-PEEC-VAL-NUM_NAN_INF` | `check_numeric_inputs` | `true` |
| 1 | 数据或参数超出支持范围，包括地址、端点、扫频或场点范围。 | 按排查信息调整对应输入或设置。 | `QS-PEEC-VAL-OUT_OF_RANGE` | `edit_settings` | `true` |
| 1 | 坐标比例不可表示，或设置与网格长度单位不一致。 | 核对 `$GDS2GEOUnits.dim`、设置 `DIM` 和映射厚度单位。 | `QS-PEEC-VAL-UNIT_MISMATCH` | `edit_materials` | `true` |
| 1 | 求解用 Surface 缺少直接材料分配。 | 检查网格、映射与共享库的实体和材料 ID。 | `QS-PEEC-MAT-CODE_NOT_FOUND` | `edit_materials` | `true` |
| 1 | 网格或材料超出表面 PEC 物理范围，例如 Volume/Tet4、曲线赋材或非真空电磁背景。 | 提供适用于当前表面 PEC 模型的输入。 | `QS-PEEC-MAT-MODEL_UNSUPPORTED` | `edit_materials` | `true` |
| 1 | 端口面片无法匹配 PEC 表面，或引用未启用的参考地。 | 核对端口标签、当前网格和接地设置。 | `QS-PEEC-BC-PORT_FLOATING` | `check_port_geometry` | `true` |
| 1 | 面端子部分重叠或几何映射歧义。 | 重新选取端子面片并检查交叠。 | `QS-PEEC-BC-PORT_MAPPING_AMBIGUOUS` | `check_port_geometry` | `true` |
| 1 | 端口两端归于同一电气节点。 | 调整端口两端的面片或参考节点。 | `QS-PEEC-BC-PORT_SHORTED` | `check_port_geometry` | `true` |
| 1 | 端口数量与已读记录不符。 | 检查源描述，重新生成上游工件。 | `QS-PEEC-SRC-PORT_COUNT_MISMATCH` | `rerun_upstream` | `true` |
| 1 | 端口参考阻抗非有限或非正。 | 为对应端口提供有限正阻抗。 | `QS-PEEC-SRC-REF_IMPEDANCE_MISMATCH` | `check_input_files` | `true` |
| 1 | 扫频列表为空。 | 检查 FS、FE 和扫频点数或步进设置。 | `QS-PEEC-SRC-SWEEP_EMPTY` | `edit_settings` | `true` |
| 1 | 数值分解或求解最终报告矩阵奇异。 | 检查电路、几何和端口约束。 | `QS-PEEC-SOLV-MATRIX_SINGULAR` | `check_circuit` | `true` |
| 1 | 数值结果未通过已有残差或对照门限。 | 检查病态模型、端口和求解设置。 | `QS-PEEC-SOLV-CONVERGENCE_FAILED` | `check_circuit` | `true` |
| 1 | 内存规划、内存分配或线性代数工作区不足，含低内存应急记录。 | 减小网格或扫频规模，并按内存预算调整并行度。 | `QS-PEEC-SOLV-MEMORY_OUT_OF_MEMORY` | `reduce_mesh` | `true` |
| 1 | 平台设置请求非频域求解。 | 使用 `Solver_SET: 0`。 | `QS-PEEC-SOLV-MODE_UNSUPPORTED` | `edit_settings` | `true` |
| 1 | `POST_FREQ_INDEX` 超出实际频率采样列表。 | 选择有效的 1 起始索引，或使用 `-1` 选择末点。 | `QS-PEEC-POST-FREQ_POINT_NOT_FOUND` | `edit_settings` | `true` |
| 1 | `POST_PORT` 超出实际端口列表。 | 选择有效的 1 起始端口编号。 | `QS-PEEC-POST-PORT_OUT_OF_RANGE` | `edit_settings` | `true` |
| 1 | 缺少后处理所需源快照或结果。 | 确认求解与源量输出配置，重新运行求解。 | `QS-PEEC-POST-RESULT_NOT_FOUND` | `rerun_upstream` | `true` |
| 1，extract 非标准异常时 2 | 程序遇到未分类的内部异常。 | 保留 `trace_id`、stderr 和关联诊断，联系开发。 | `QS-PEEC-INTERNAL-UNHANDLED_EXCEPTION` | `contact_developer` | `false` |
| 1 | 内部不变式或数值库参数契约失败。 | 保留 `trace_id` 和日志，联系开发。 | `QS-PEEC-INTERNAL-ASSERTION_FAILED` | `contact_developer` | `false` |
| 原退出码 | 诊断日志或应急诊断记录不可写，输出 `warning`。 | 保留 stderr 文本并检查诊断目录。 | `QS-PEEC-INTERNAL-LOG_NOT_WRITABLE` | `check_output_directory` | `true` |

以下登记保留既有码位，在三阶段发行中没有独立触发条件。

| 退出码 | 保留语义 | 处理 | QS 码 | 用户动作 | 可恢复 |
| --- | --- | --- | --- | --- | --- |
| — | 输入选择歧义。 | 保留或指定唯一有效的输入。 | `QS-PEEC-FMT-INPUT_AMBIGUOUS` | `check_input_files` | `true` |
| — | 数据维度不匹配。 | 根据失败的上游工件重新生成。 | `QS-PEEC-VAL-DIM_MISMATCH` | `rerun_upstream` | `true` |
| — | 输入数据为空。 | 检查输入文件内容。 | `QS-PEEC-VAL-EMPTY_DATA` | `check_input_files` | `true` |
| — | 旧绘图器执行失败。 | 检查绘图程序。 | `QS-PEEC-POST-PLOT_FAILED` | `check_plotter` | `true` |
