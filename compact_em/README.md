# Compact EM（FreeSpace PEC）

模块 `compact_em` · 软件 3.0.0 · API 8 · 平台数据布局 1.9

本模块使用 FreeSpace 表面 PEEC 实现，计算真空中的理想导体多端口频域响应。`extract` 从 EM 网格、材料和端口输入生成模型，`solve` 输出复数 S/Y/Z 参数，`post` 按设置输出导体表面源量和空间采样场。

## 输入

| 文件 | 位置与约束 |
| --- | --- |
| EM 主网格 | `Result/gds2geo/em_msh/model_em.msh`，直读上游 `gds2geo/mesh.em`。要求 ASCII Gmsh MSH 4.1、一阶三角面和有效的 `$GDS2GEOUnits.dim`（每网格长度单位对应的米数）。Point1 和 Line2 是几何记录，网格中的体实体、体单元和曲线赋材超出当前模块的计算范围。 |
| 共享材料库 | 平台部署根的 `mdbms/materials.json`，`schemaVersion` 为整数 `2`。平台通过 `--materials` 提供实际只读路径，本地包外案例可用算例根的 `mdbms/materials.json`。 |
| 网格材料映射 | 上游生成的 `model_em_mapping.json`，`schemaVersion` 为整数 `2`。候选 manifest 使用 `Result/gds2geo/em_geo/model_em_mapping.json`，集成时以同一网格对应的实际上游 produced 路由为准。若上游映射落在 `Result/gds2geo/em_msh/model_em_mapping.json`，由 `--mapping` 明确传入。 |
| 源定义 | `Model/source_em.json`，包含 `meshFile`、`meshSha256` 和 `ports`。`meshFile` 填文件名 `model_em.msh`，`meshSha256` 绑定上游主网格的原始字节。 |
| 求解设置 | `Setting/set_em.json`，平台模板使用 `schemaVersion: 2`。`DIM`（每米对应的网格长度单位数）必须与主网格单位的倒数相符，例如 `dim = 1e-6` 米时填 `1000000`。求解使用 `Solver_SET: 0`。 |
| 空间场采样网格 | 可选用户件 `Model/Space_Mesh.msh`。有独立 `$GDS2GEOUnits` 时按该单位读取，否则沿用主模型单位。 |

模块按 Gmsh 实体的 `(dimension, id)` 匹配 mapping，再按 `materialId` 到共享库查找材料。每个参与求解的一阶三角面须有对应 Surface 分配。材料 ID 按整数解析，映射 `thickness` 用网格单位换算为米。表面 PEC 求解中，电导率和厚度作为来源信息，`mapping.entities[].type` 不参与求解。材料属性中的 `model.type` 仍用于校验属性结构。对于参与背景计算的相对介电常数和相对磁导率，只支持常量 1。

`ports` 使用原始 Gmsh 三角形标签。每个端口用 `positive` 和 `negative` 指定两端，端点使用 `triangleIds` 数组或 `groundPlane: true`。`impedanceOhm` 必须为有限正值。另可使用简单二元 `triangleIds: [a, b]` 形式指定单三角双方。端点顺序决定极性。网格再生成后，按新网格更新端口的面片编号和 SHA-256。

平台设置 schema 2 中，`GROUND_PLANE_ENABLED: 1` 启用无限水平 PEC 参考地及其镜像计算，`GROUND_PLANE_Z_METERS` 指定 SI 米位置。频率范围由 `FS` 和 `FE` 指定，单位是 Hz。按点数扫频使用 `N_FP`。后处理使用设置中的 `POST_FREQ_INDEX` 和 `POST_PORT` 选择实际采样频点及激励端口，二者从 1 计数，`POST_FREQ_INDEX: -1` 选择最后一点。

## 命令行

从已经生成网格及映射的算例启动。在同一 `dataRoot` 内按顺序调用 `extract`、`solve`、`post`，每一步成功后再运行下一步。平台为同一次运行的三个进程设置同一个 `QS_TRACE_ID`。以下 PowerShell 示例从模块安装目录运行，`$library` 指向算例内的共享材料库夹具，平台集成时替换成部署根的共享库。

```powershell
$case = (Resolve-Path 'E:\cases\compact-em').Path
$library = Join-Path $case 'mdbms\materials.json'
$env:QS_TRACE_ID = 'qs-20261119-0931-demo'

& .\PEEC_Model_Extractor.exe --data-root $case --input-format platform-1.9 --materials $library --export model
if ($LASTEXITCODE -ne 0) { throw 'extract failed' }
& .\PEEC_Solver.exe --data-root $case --input-format platform-1.9 --export csv
if ($LASTEXITCODE -ne 0) { throw 'solve failed' }
& .\PEEC_Post_Processing.exe --data-root $case --input-format platform-1.9 --export post
if ($LASTEXITCODE -ne 0) { throw 'post failed' }
```

| 参数 | 阶段 | 用法 |
| --- | --- | --- |
| `--data-root <目录>` | 全部 | 必填，指向存在的算例根。输入路径参数中的相对路径按此目录解析。 |
| `--input-format platform-1.9` | 全部 | 平台调用使用此输入协议。 |
| `--materials <文件>` | 全部 | 指向共享材料库。提取后，求解和后处理可沿用提取记录。当平台重复传入该参数时使用同一路径。 |
| `--mesh <文件>`、`--mapping <文件>` | 全部 | 绑定上游主网格和映射路由。算例可沿用本页所列路径。平台按实际产物传入，求解和后处理可沿用提取记录。 |
| `--ports <文件>`、`--settings <文件>` | 全部 | 分别明确指定本算例的 `Model/source_em.json`、`Setting/set_em.json`，省略时使用相同位置。 |
| `--runtime-dir <目录>` | 全部 | 诊断日志目录，须位于算例的 `Result/logs/compact_em/` 或其子目录。 |
| `--export model`、`--export csv`、`--export post` | 对应阶段 | 声明各阶段输出组。 |
| `--accuracy strict\|fast` | solve | 默认 `strict`。`fast` 跳过完整模型矩阵载荷的校验或部分数值复核，仍核对模型结构和输入绑定。 |
| `--workers <正整数>`、`--mkl-threads <正整数>` | solve | 可选，指定频率求解 worker 和 oneMKL 线程上限。 |
| `--self-test` | post | 独立运行内置后处理自测，供检查程序可启动。 |
| `--pause` | 全部 | 本地交互调试时在退出前等待。平台批处理省略。 |

平台按 `module.manifest.json` 将 `user/materials` 与 `gds2geo/mapping.em` 的解析路径分别传入 `--materials`、`--mapping`。`platform-1.9` 使用逐件路由，整目录选择 `--model-dir` 属开发输入模式。升级旧算例时重新准备上游网格与材料映射，并绑定平台共享材料库及源文件，再从 `extract` 开始。`Model/` 用于源文件、可选采样网格等用户输入。上游生成件留在各自 `Result/` 路径，平台移除相关 `publishTo` 和 `publishes`。

## 结果与重跑

| 阶段 | 主要结果 |
| --- | --- |
| extract | `Result/compact_em/extract/model.peec`，容器 PEECFS05/version 5。新材料协议的模型由本批三个程序配套处理。 |
| solve | `Result/compact_em/solve/` 内的 `S_parameter.csv`、`Y_parameter.csv`、`Z_parameter.csv`，为带频率的 RI 复数列。S 参数的公开 ref 为 `compact_em/sp.csv`。 |
| post | `Result/compact_em/post/Source.msh` 和 `Field.msh`，按设置生成。Gmsh 视图以 `_real`、`_imag`、`_mag` 区分分量。 |

输入网格、材料库、映射、源和设置均为只读。模块记录输入实际路径与 SHA-256。更换一项输入或重新生成网格后，先重新提取，再求解和后处理。模块内部保持规范化端口、设置和材料指派，并以原始上游路径核对网格与材料数据。

同一算例的三个阶段共用 `.locks/compact_em.run.lock`。活跃锁导致后续阶段返回 `QS-COMM-MODULE-BUSY`，等待现有进程退出后重试。模块以本阶段输入与结果保存自用状态，平台调度以退出码与 manifest 为准。`stage_receipt.json` 用于排查及记录文件指纹。

退出码 `0` 表示成功，其余表示失败。失败会在 stderr 生成 `qs-json-stderr` 诊断，`module` 为 `compact_em`，平台传入的会话追踪号原样回填。退出条件、恢复方式和 QS 码见 [ERROR_CODES.md](ERROR_CODES.md)。Windows 安装可保持只读，运行时写入算例目录。三个 EXE 使用同一批次。候选包随附 Solver 所需的 Intel OpenMP 运行库 `libiomp5md.dll`，应与 EXE 同目录。正式接入前需确认平台接受该依赖。

## 本地自测与平台联调

使用包外案例，先核对 `Model/`、`Setting/`、`Result/gds2geo/` 和材料库路径，再按命令行一节运行全部阶段。预期三个程序退出 `0`，生成模型和 S/Y/Z，后处理输出按案例约定启用。使用单独的案例副本把 mapping 的 `schemaVersion` 改为 `1`，预期提取非零退出，输出 `QS-PEEC-FMT-JSON_SCHEMA_VIOLATION` 与关联文件。结果核对值以案例说明为准。

平台联调使用附件 `docs_1.9.zip` 内 `module.manifest.schema.json`，并校验上下游 ref、路径、材料库注入和 `QS_TRACE_ID` 透传。候选的 mapping 路由与宿主查找方式须对照真实 gds2geo 1.4.0 产物及 task_layer 配置核验。
