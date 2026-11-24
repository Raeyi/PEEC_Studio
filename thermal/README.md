# thermal 2.0.3 / API 11：基础热路与条件更新

Windows x64 C++17 原生模块。基于 thermal 1.0.9 的 FEM 导热组装，按 docs_1.9 交付。包含 `ThermalExtract.exe`、`ThermalSimulate.exe` 和 `ThermalPostProcess.exe`；ALPS 由平台提供。三个程序分别负责基础热路提取、网表修正和 OP0 后处理。

## 运行顺序

```text
ThermalExtract.exe [网格、映射、材料、设置、输出目录参数]
    → 基础 ThermalCore.sp 与映射缓存
ThermalSimulate.exe [基础目录、边界、热源、输出目录参数]
    → 加边界/热源后的 ThermalNetList.sp
ALPS → thermal.op0
ThermalPostProcess.exe [阶段目录、OP0、输出目录参数]
    → 温度 CSV 与 MSH
```

所有输入路径、各阶段输出目录、OP0 路径和日志目录均由 `module.manifest.json` 的 `argsTemplate` 传入 CLI；EXE 不假定 `Model/`、`Setting/` 或 `Result/thermal/<阶段>/` 路径。正式热网格由 `Result/gds2geo/thermal_msh/model_thermal.msh` 直读，映射由 `Result/gds2geo/thermal_geo/model_thermal_mapping.json` 直读，材料由共享库 `mdbms/materials.json`（schemaVersion 2）直读。改变目录时须同步修改 manifest 中对应的 `argsTemplate` 和 `artifacts.produced.path`。各输出文件的**文件名**是当前工件格式契约，保持固定。直接调用时需提供 `--data-root`、`--runtime-dir`、`--output-dir`，以及该阶段所需的输入路径；完整参数见 manifest。三个 EXE 都必须提供 `--mapping`，且映射变化须重跑 extract。

电学提供坐标功率点时，`apply` 额外传 `--joule-source <坐标功率文件>`。路径必须在同一 dataRoot 内。提取阶段不读取热源或边界；网格、映射、材料及尺度不变时只运行一次。边界、手动热源、电学功率变化时只重新运行 `apply`；每次都从基础网表生成新网表，不叠加旧激励。

`--materials` 可显式传入工程 `dataRoot` 外的共享库绝对路径，例如平台统一管理的 `mdbms/materials.json`；相对路径仍须位于当前工程内。`extract`、`apply`、`post` 应传同一份材料库，后两步会校验输入指纹。

## 输入

| 阶段 | 文件 | 用途 |
| --- | --- | --- |
| extract | 网格（manifest 指向 `Result/gds2geo/thermal_msh/model_thermal.msh`） | Gmsh ASCII 4.1/2.2，一阶三角形与四面体 |
| extract / apply / post | 映射（manifest 指向 `Result/gds2geo/thermal_geo/model_thermal_mapping.json`） | gds2geo schema 2；体材料及面薄膜材料/厚度的依据，后两步校验 SHA256 |
| extract | 材料（manifest 指向 `mdbms/materials.json`） | 共享库 schema 2；材料 ID 由映射指定 |
| extract / apply / post | 求解设置（当前指向 `Setting/set_thermal.json`） | schema 1，`analysis:op` 与 `probe` |
| apply / post | `Model/source_thermal.json` | schema 3，手动体功率或面功率 |
| apply / post | `Model/boundary_thermal.json` | schema 2，定温或对流边界 |
| apply（可选） | `joule_source.json` | schema 1，坐标功率点，见下文 |
| post | `Result/thermal/alps/thermal.op0` | ALPS 工作点；平台负责导入 |

sv2 材料项以 `id` 标识，热导率、密度、比热从 `properties.<name>.model.type/value` 和 `unit` 读取；保留旧 sv3 解析供直接调用兼容，正式 manifest 只接受 sv2。映射 `entities` 中 `dimension=3` 的 `id/materialId` 指定体域材料；`dimension=2` 且带正数 `thickness` 的条目指定面薄膜及材料。`thickness` 与 MSH 坐标使用相同长度单位，并与坐标一同换算为米；不再读取 `thinfilm_thermal.json` 或以 MSH Physical 标签确定材料。若 MSH 包含 `$GDS2GEOUnits` 的 `dim`，以该值作为网格坐标到米的比例。旧 MSH 无 `dim` 时沿用 `set_thermal.json` 的 `mesh_length_unit`；本交付回归案例使用此旧格式。所有坐标功率点的字段名以 `_m` 结尾，单位固定为米；功率单位为 W，温度为 K，热阻为 K/W。

体域和薄膜材料 ID 以 mapping 为准。正常 geo2msh 输出即使没有体域 Physical 材料标签，也应直接通过提取；mapping 中缺少对应体域或材料 ID 时才报错。2.0.3 已用移除全部二维/三维 Physical 标签的 MSH 回归 extract、apply、post。

`source_thermal.json` 支持原有体功率，以及新增的面功率：

```json
{"schemaVersion":3,"sources":[
  {"name":"heater","type":"surface_total_power","surface_ids":[3],"power_W":1e-6},
  {"name":"substrate","type":"total_power","volume_ids":[1],"power_W":2e-6}
]}
```

面/体 ID 均属于**热网格**，程序按面积/体积把指定总功率分配到热节点。无手动源时使用 `{"schemaVersion":3,"sources":[]}`。定温或对流边界格式沿用 1.0.9；稳态 `apply` 至少要求一处定温或对流。绝热为默认条件，无需逐面指定。

电学坐标功率文件格式：

```json
{"schemaVersion":1,"max_distance_m":1e-9,"points":[
  {"x_m":0.0012,"y_m":0.0019,"z_m":0.00000985,"power_W":2e-6}
]}
```

热程序在热薄膜三角形中按三维坐标定位该点，使用三角形形函数权重将功率分配到热节点。`max_distance_m` 是到目标热面的最大允许距离。有映射薄膜面时只在这些面中搜索；没有映射薄膜面时搜索热网格所有三角形。无法定位或多层位置歧义时失败，不以最近节点强行吸收功率。电学与热学 ID 无须相同。当前坐标源只支持**热面**上的功率点，不支持体内坐标功率点。

## 输出与使用方

| 阶段 | 输出 | 用途 |
| --- | --- | --- |
| `Result/thermal/extract/` | `ThermalCore.sp`、`ThermalCore_RC.sp` | 无源、无边界的基础导热网表；不可直接稳态求解 |
| 同上 | `thermal_K.mtx`、`thermal_nodes.csv`、`thermal_elements.csv`、`ThermalTemperatureMap.csv` | 导热矩阵、节点坐标、单元连接缓存、后处理映射 |
| 同上 | `extraction_report.json`、`thermal_binding.json` | 基础热路统计和输入指纹 |
| `Result/thermal/apply/` | `ThermalNetList.sp`、`ThermalNetList_RC.sp` | 加入边界与热源后的最终网表；ALPS 读取 DC 版 |
| 同上 | `ThermalNodePower.csv`、`source_transfer.json` | 各热节点功率及总功率守恒、映射距离 |
| 同上 | `thermal_apply_binding.json` | 本轮条件、基础热路及最终网表指纹 |
| `Result/thermal/post/` | `NodeTemperatureAtOperatingPoint.csv`、`VolumeTemperatureAtOperatingPoint.msh` | 节点坐标温度与可视化网格；也供热→电输入 |
| 同上 | `MaximumTemperature.txt`、`TemperatureProcessReport.txt` | 温度摘要及后处理报告 |

ALPSRunner 通过 `{artifact:thermal/netlist.dc}` 直接读取 **apply 阶段**的 `Result/thermal/apply/ThermalNetList.sp`；manifest 无 `publishTo`，不生成 `Model/ThermalNetList.sp` 副本。模块本身不写 `Model/`、`Setting/`、`Result/tasks/`。`thermal_nodes.csv` 是基础表，`source_W` 为 0；本轮实际节点功率读取 `apply/ThermalNodePower.csv`。

## 数值方法与限制

基础热路沿用 1.0.9 的四面体 FEM、可选面薄膜导热、热容与带符号 `Gcorr`。`extract` 缓存热单元的节点连接关系；`apply` 不再解析 MSH 或重组导热矩阵。它对面功率按三角形面积、体功率按四面体体积分配；坐标点功率按热三角形形函数分配。对流边界同时生成节点至环境的热阻及一致质量矩阵产生的修正项。检查手动功率、电学功率、节点功率之和一致。`post` 检查基础绑定、条件绑定和最终网表指纹；OP0 是否来自该网表仍由平台的 ALPS 导入新鲜度机制确认。

本版仅支持简化 source schema 3、boundary schema 2；旧版 schema 2/1 案例继续使用 1.0.9。电学功率文件必须由电学侧从**局部电阻矩阵与支路电流**计算，等效电阻或单条支路 `I²R` 不足以形成可靠空间功率源。此交付不包含电学 EXE，也不生成等效电阻或 `.va`。

## 构建与自测

源码在独立源码包，使用 VS2022 v143、Windows SDK、C++17 `/MT`：

```powershell
.\build.ps1
```

2026-11-20 本地验证：交付案例 extract/apply/post 均退出 0。最终 DC 网表 SHA-256 为 `7da064302ead1850148f5a6ef3ed51f3308d74e2de432c96050409b4c54073c5`，与 1.0.9 原网表逐字节一致；节点温度 CSV SHA-256 为 `3fabc5f01f56e315cacbd6b89dc6ecc609427e05489e8ebf534367c64448b5e7`，亦逐字节一致。另测手动面功率 1 µW + 坐标点功率 2 µW，节点总功率 3 µW；体功率加对流边界的新旧导热矩阵最大绝对差约 `5.1e-21`。本机使用案例预置 OP0 验证 post，未调用远端 ALPS。

