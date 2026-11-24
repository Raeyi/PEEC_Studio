# PEEC Studio 数据布局规范（DATA_LAYOUT）

v1.8 · 2026-11-23 · 适用：所有计算层模块与 UI、task_layer。路径与目录的唯一事实源；manifest 中所有 path 以本文件为基准；冲突时以本文件为准。
变更（v1.2）：`port_em.json` → `source_em.json`、`port_thermal.json` → `source_thermal.json`；新增预留件 `boundary_em.json`、`boundary_thermal.json`（均 UI 输入）；模块包不再携带 examples//templates/（案例改为包外单独交付，见 ONBOARDING §1.1）。
变更（v1.3）：求解设置拆分为 `Setting/set_em.json`（EM 字段，compact_em 消费）与 `Setting/set_thermal.json`（热对象，热模块消费）；原合并件 `set.json` 为 v1.2 时代格式（见 §八）。生效条件：thermal ≥1.0.2 与 compact_em ≥v1.3 重发版集成起（模块按各自 manifest consumed 声明读取，平台代码不改）。
变更（v1.4）：热侧设置定形按 thermal 1.0.5 重发版（2026-11-02，按用户最新指示实施，优先于 v1.3 热侧稿）：`Setting/set_thermal.json` 为 SPICE 仿真设置（analysis/probe，§八.1）；`thermal` 对象移入 `Result/thermal/thermal_extract_control.json`（提取控制，暂存于此、拆分位置待定）；`Model/boundary_thermal.json` 为必需输入（§八.2）；OP0 默认路径 `Result/thermal/post/thermal.op0`。EM 侧 `set_em.json` 改名不变（compact_em ≥v1.3 重发版待到位）。
变更（v1.4 修订 1，2026-11-04，布局不变、交付细化）：① 明确**设置默认件**（set_em.json / set_thermal.json）归**平台管理**：初值在平台交付包 `templates/` 目录，平台负责最终内容并传给 UI 作默认值；模块包**无需携带** set_*.json——模块发版若改动设置格式/默认值，在发版说明中注明即可，平台据此更新 templates/ 文件并传给 UI（2026-11-04 会议定）；② peec_basic 流水线移除 plot 阶段（S 参数绘图由前端完成；平台 2026-11-04 起不跑 plot，`Result/compact_em/plot\` 不再生成；compact_em v1.3 重发版起不再提供 plotter exe）。
变更（v1.5，2026-11-04，thermal 下一版布局定形，用户与 thermal 侧确认）：① OP0 默认路径 = `Model/thermal.op0`（程序去 `source_thermal.json` 所在目录（Model/）读取）；② 移除 `Result/thermal/thermal_extract_control.json` 独立文件（程序不再消费；提取控制数据（四面体域/薄层/材料关联）的载体以 vendor 下一版 manifest/README 声明为准，若移入 source_thermal.json 须发版说明明确格式）；③ OP0 与 SPICE 网表暂不做校验（1.0.1 时代绑定校验不恢复）。自 thermal 下一版重发版集成起生效（**已集成：thermal 1.0.6，2026-11-04**）。
变更（v1.5 修订 1，2026-11-04，thermal 1.0.6 集成立项）：① 提取控制数据载体定形 = 内嵌于 `Model/source_thermal.json`（schemaVersion 2，新增必需顶层 `thermal` 对象，按 v1.5 ② 由 vendor 声明并 1.0.6 实施；独立控制文件与 `--settings` 参数取消，传入报 exit=2）；② OP0 标准位置 `Model/thermal.op0` 落地（1.0.6 默认随 source 目录，显式 `--op0` 优先，无旧路径回退；1.0.5 时代 `Result/thermal/post/` 路径废止）；③ thermal 1.0.6（apiVersion 7）集成：模块目录替换、平台 post 预检 → `Model/thermal.op0`、templates 清理、E2E 双通道实测通过（见 REPACK/thermal.md 第 2 轮回执）。
变更（v1.5 修订 2，2026-11-05，EM 侧设置定形，compact_em v1.3 集成）：① EM 链唯一 JSON 设置 = `Setting/set_em.json`（平铺 schemaVersion=1；旧平铺 `set.json` 不再读取，v1.2 时代合并件废止，templates/ 的 set.json 初值件删除）；② 绘图程序与全部 Touchstone sNp 导出（含 legacy 隐式导出）取消，S 参数由前端自 `S_parameter.csv` 计算（平台 peec.plotter 路由同步移除）；③ 新增设置字段 `GROUND_PLANE_ENABLED`/`GROUND_PLANE_Z_METERS`（无限 PEC 参考地，默认关闭，约束见 compact_em README）与设置指纹规则（设置文件整体纳入 artifacts/receipt 指纹，内容变化不可复用旧上游结果），见 §八。
变更（v1.5 修订 3，2026-11-06，thermal 1.0.7 集成，布局不变、输入格式接受）：① source_thermal.json 新增**简化 schemaVersion 3**（仅 sources：volume_ids 上 total_power，空数组 = 无热源允许；体材料按 mesh Physical 标签 + matdb 自动装配，无 thermal 提取对象、无 meshFile/meshSha256 绑定）与原 schemaVersion 2 并存；② boundary_thermal.json 新增 **schemaVersion 2**（default adiabatic + boundaries：fixed_temperature（surface_ids 为任意现有 Elementary Surface，含内部面）/ convection（h_W_m2K>0 + ambient_temperature_K））与原 schemaVersion 1 并存；③ 程序按成对版本解析（source 2 配 boundary 1、3 配 2；错配 → 模块 exit 2 QS-TH-FMT-INPUT）；④ 最简单算例（零热源 + 两个固定温度面）= dev/cases/thermal/heater（schema 3 空 sources + schema 2 边界；验收 6089 节点 / 0 W / post 6089 行、max 500 K、min 293.145 K）；⑤ OP0 后处理严格校验映射节点温度齐备（不自动补全，1.0.7 起不变）；⑥ 目录布局与 §四 所有权表不变（模块输入接受能力扩展，task_layer 零代码改动）。
变更（v1.6，2026-11-09，gds2geo V1.2 r2 集成，Result/gds2geo 布局重构，EM 正式件落位机制改为平台声明）：① gds2geo V1.2 r2（GDS2GEO-V1.2-20261107-r2，manifest apiVersion 1 → 4）：包内 4 EXE 收敛为 2 EXE（gds2geo.exe 几何准备 / geo2msh.exe 网格化，`--target em|thermal` 区分两链）；`Result/gds2geo/` 二级目录由 source/prepared/em/thermal 改为 **em_geo / thermal_geo / em_msh / thermal_msh**（EM/热 两条链并行：geo_em→mesh_em ∥ geo_thermal→mesh_thermal）；② 对外产物 10 件（geo 链每链 3 件：.geo/.json/matdb.json + msh 链每链 2 件：.msh/matdb.json；**receipt 类 .msh.json 不再产出**）；EM 正式件 = `em_msh/model_em.msh` + `em_msh/matdb.json`，热网格 = `thermal_msh/model_thermal.msh`（热链输入路由改指此路径）；③ **EM 正式件落位机制变更**：r2 manifest 移除 `publishTo`（manifest capabilities 声明 publicationPolicy = 阶段产物留在 Result/gds2geo，若宿主配置 publication 须用同 target 同一次成功生成的 mesh 与 MATDB；platformIntegration = 注册与路由由宿主负责），落位改由**平台侧** `pipelines.json` 阶段条目 `publishes` 声明（`<gds2geo produced ref> → Model/|Setting/ 落点`），task_layer publisher 按两机制之一执行（manifest `publishTo` 或阶段条目 `publishes`，D7；manifest 无 publishTo 时以阶段条目 publishes 为准）；task_layer 为此做一处增量代码改动（平台零代码策略例外项，模块零改动，见 task_layer README 2026-11-09 条目）；④ r2 MSH 为**保留全部原生 CAD 实体**的交付件（Delivery API 4：dimensions 0–3，Point1/Line2/Tri3/Tet4，vendor 多行记录方言，非经典 gmsh 4.1 单记录行格式），EM/热网格均含线元素；GEO 坐标为 GDS 布局用户单位（GEO 头 `coordinates.dim` 声明每 GEO 单位米数），MSH 长度单位 mm（GEO→MSH 比例 = dim×1000）；⑤ 模块日志收敛为 `Result/logs/gds2geo/geo2msh.log`（仅 msh 阶段写日志，em_msh/thermal_msh 两阶段共享追加同一文件；geo 阶段不写模块日志）；⑥ **网格重生成后绑定件必须重做**：`source_em.json` 的 meshFile/meshSha256 与 port triangleIds、`boundary_thermal.json` 的 surface_ids 均绑定具体网格（r2 网格编号重排，旧算例绑定件不能复用于新网格；属 UI 算例制备责任，非模块缺陷）；⑦ 工艺文件仍**仅接受 CSV**（manifest nativeTechnologyFormats 含 xtf，但平台 profile profileTechnologyFormat = csv，即可执行文件仅接受 CSV）；⑧ 已知问题：r2 em MSH 的激励线元素被 compact_em v1.3 标准 MATDB/source 输入契约拒绝（QS-FMT-MSH-INVALID "must not contain excitation line elements"），GDS→PEEC 生成网格全流阻塞，REPACK 轮已开（REPACK/gds2geo.md 第 3 轮 / REPACK/compact_em.md 第 2 轮，待 vendor 回执）；预烘焙网格算例（红线算例）不受影响。
变更（v1.7，2026-11-12，thermal 1.0.9 + ALPSRunner 1.1.2 集成，ALPS 远端仿真接入平台，用户确认）：① **OP0 默认路径 = `Result/thermal/alps/thermal.op0`**（thermal 1.0.9 交付覆写：post 阶段 `--op0` 模板默认由 v1.5 标准位置 `Model/thermal.op0`（**自此废止**）改为 `Result/thermal/alps/thermal.op0`；显式 `--op0` 仍优先、无旧路径回退；vendor manifest `dataLayoutRevision` 维持 1.5 不变——本项为**平台侧交付覆写**，不改 vendor manifest）；`Result/thermal/alps/` 为**平台 ALPS 导入区**（task_layer 写、非 thermal 模块写；thermal post 阶段只读其内 op0；D1 例外见 §三 D1a）；② **ALPSRunner 1.1.2 接入**（新模块，provider `alpsrunner`，stage `simulate`，`bundled:false` = 平台环境依赖、EXE 不随模块包交付）：自由区 `Result/alpsrunner/simulate/`（远端运行结果 run bundle 镜像，目录名 = runId）；日志 `Result/logs/alpsrunner/`；thermal_basic 流水线重排为 extract →（可选）alps → post，alps 阶段用户件缺位（`Setting/ALPSRunner.json` / `Setting/alpsrunner.key`）跳过（QS-TL-SKIP-NOINPUT）；**可选上游跳过不再阻断下游**（平台调度语义变更：非可选上游跳过仍按 QS-TL-DEP-SKIPPED 阻断，见 task_layer README 2026-11-12 条目）；alps 成功后平台导入 OP0（三向新鲜度守卫 I7）并写 `Result/thermal/alps/import_receipt.json`（审计件）；离线回归 = 预置 `Result/thermal/alps/thermal.op0` 形态（alps 阶段跳过、post 用现有 OP0）；③ **extract 发布 netlist**：`Result/thermal/extract/ThermalNetList.sp` → `Model/ThermalNetList.sp`（平台侧 `pipelines.json` 阶段库 `publishes` 声明，机制②/D7，复制语义，Result/ 源保留；RC netlist 仍留 Result/ 内区）；`Model/ThermalNetList.sp` 为平台发布正式件（alpsrunner 固定输入位），写者 = task_layer publisher，读者 = alpsrunner 与平台导入校验；④ `set_thermal.json` 增可选字段 `mesh_length_unit`（m/mm/um，thermal 1.0.9 两阶段读取）与新增可选输入 `Model/thinfilm_thermal.json`（thermal 1.0.9 薄膜覆写件，缺位 = 不覆写，§八.1）；⑤ I7 新增（ALPS 导入三向 netlist sha 守卫，QS-TL-ALPS-STALE）。回执：REPACK/thermal.md 第 4 轮、REPACK/alpsrunner.md 第 1 轮。
变更（v1.8，2026-11-20，thermal 2.0.1 集成，docs_1.9 契约，3 EXE + 新增 apply 阶段）：① **extract 产无源无边界基础网表 `ThermalCore.sp`**（不再产 `ThermalNetList.sp`），`thermal_binding.json` 只记基础网表指纹；② **新增 apply 阶段**（ThermalSimulate.exe）在基础网表上加边界/热源，产最终 ALPS 网表 `Result/thermal/apply/ThermalNetList.sp` + `thermal_apply_binding.json`（记最终网表指纹 `netlistSha256`）；③ **consumed 直指共享库 `mdbms/materials.json`（schemaVersion 2）**（废止 `Model/matdb.json` sv3 硬消费）+ 网格直读 `Result/gds2geo/thermal_msh/model_thermal.msh`；④ 网表无 `publishTo`（alpsrunner 经 {artifact:thermal/netlist.dc} 直读 apply 网表）；⑤ I7 新鲜度守卫改核 apply 网表 + apply 绑定件（`thermal_apply_binding.json.netlistSha256`）。回执：REPACK/thermal.md 第 6 轮。

## 一、总则

1. **dataRoot 单根**：一个算例的全部输入/配置/产物/日志/锁在同一数据根下。位置与目录名由 UI/用户定（约定：目录名=项目名，禁空格特殊字符）。
2. **安装目录只读**：模块不得向 EXE 所在目录树写任何运行数据。
3. **所有权即隔离**：每个目录/文件唯一写者（见 §四表）；跨模块数据交换只经"契约工件 + publisher 落位"，禁止读写他人目录。
4. **相对路径**：本文所有路径相对 dataRoot（POSIX 风格）；实际使用时 task_layer 展开为绝对路径传给模块 CLI。

## 二、目录结构

```
<dataRoot>\
├── Model\            【输入与共享资产】跨任务持久
│   ├── model.gds             [UI]       版图（UI 选取放入，固定名）
│   ├── model_info.csv          [UI]       工艺（固定名；gds2geo 仅接受 CSV（r2 manifest nativeTechnologyFormats 含 xtf，但平台 profile = csv））
│   ├── <主网格>.msh           [已废止]    EM 主网格正式件（V1.2 r2 起经 publisher 落位；**compact_em 2.0.0 起不再落位**：经 {artifact:gds2geo/mesh.em} 直读 Result/gds2geo/em_msh/model_em.msh，源：gds2geo em_msh 阶段）
│   ├── matdb.json            [已废止]    材料库正式件（V1.2 r2 起经 publisher 落位；**gds2geo 1.4.0 起停产 matdb.model，compact_em 2.0.0 直读共享库 mdbms/materials.json**）
│   ├── source_em.json         [UI]       EM 源定义（compact_em 消费；v1.1 名 port_em.json）
│   ├── source_thermal.json    [UI]       热源定义（热模块消费；v1.1 名 port_thermal.json；
│                                             thermal 1.0.6 起 schemaVersion 2，含 thermal 提取对象，§八.1）
│   ├── boundary_em.json       [UI]       EM 边界定义（预留，格式 TBD，暂无消费方）
│   ├── boundary_thermal.json  [UI]       热边界定义（热模块消费，格式见 §八.2；
│                                             2026-11-02 前内嵌于 source_thermal.json）
│   ├── thermal.op0            [UI 导入]  OP0 工作点（post 输入；**v1.7 起废止**：1.0.6-1.0.8 时代标准位置、v1.5 定形；
│                                             thermal 1.0.9 起默认 OP0 位置改 Result/thermal/alps\，变更 v1.7 ①）
│   ├── ThermalNetList.sp      [已废止]    extract 发布网表（v1.7 新增；**2026-11-19 起不再落位**：alpsrunner 经 {artifact:thermal/netlist.dc} 直读 Result/thermal/extract/ThermalNetList.sp，读者：alpsrunner、平台导入校验 I7）
│   ├── thinfilm_thermal.json  [UI] 可选  薄膜覆写件（thermal 1.0.9；v1.7 新增，缺位 = 不覆写）
│   └── source_dc.json         [UI]       直流电源（dc_resistance solve 消费；schemaVersion 1，surfaceId+voltageV；**dc 2.0.2 起 model_dc.msh / mapping.json 不再入 Model/**：dc extract 直读 gds2geo EM 链产物 {artifact:gds2geo/mesh.em} + {artifact:gds2geo/mapping.em} + 共享库 mdbms/materials.json，设计 B）
├── Setting\          【配置】跨任务持久
│   ├── set_em.json           [UI]       EM 求解设置（compact_em 消费；v1.3 起生效，2026-11-05）
│   ├── set_thermal.json      [UI]       SPICE 仿真设置（analysis/probe；热模块消费；thermal 1.0.5 起；
│                                 v1.7 增可选字段 mesh_length_unit；v1.2 时代为合并单件 set.json，2026-11-05 起废止，格式与作用域见 §八）
│   ├── ALPSRunner.json       [用户]     ALPS 远端连接设置（alpsrunner 读取；缺位 → alps 阶段跳过）
│   ├── alpsrunner.key        [用户]     ALPS SSH 私钥（alpsrunner 读取；缺位 → alps 阶段跳过）
│   └── set_dc.json           [UI]       直流求解设置（dc_resistance solve 消费；schemaVersion 1，3 求解容差 + meshLengthScaleToM UI 保留 EXE 不读）
├── Result\
│   ├── gds2geo\        【模块产物区：gds2geo 独占】
│   │   ├── em_geo\      model_em.geo / model_em_mapping.json（material trio：geo + mapping + 材料库注册）
│   │   ├── thermal_geo\ model_thermal.geo / model_thermal_mapping.json（material trio）
│   │   ├── em_msh\      model_em.msh
│   │   ├── thermal_msh\ model_thermal.msh（必需）
│   │   ├── geoedit\     model.geo / mapping.json（可选，geoedit 阶段）
│   │   ├── mshcheck\    detection.json（可选，mshcheck 阶段）
│   │   ├── mshfix_plan\ plan.json（可选，mshfix_plan 阶段）
│   │   ├── mshfix_heal\ healed.msh / healing_report.json（可选，mshfix_heal 阶段）
│   │   └── mshfix_verify\ verification.json（可选，mshfix_verify 阶段）
│   ├── compact_em\     【模块产物区：compact_em 独占】
│   │   ├── extract\   model.peec / stage_receipt.json
│   │   ├── solve\     S_parameter.csv / stage_receipt.json
│   │   ├── plot\      *.svg（平台 2026-11-04 起不再跑此阶段；目录不再生成，旧算例可残留）
│   │   └── post\      Source.msh / Post_Model.txt / Post_Source.txt（可选）
│   ├── thermal\       【模块产物区：thermal 独占】
│   │   ├── thermal_extract_control.json  [1.0.5 时代] 提取控制（**1.0.6 起取消**：数据内嵌 source_thermal.json，v1.5 ②/修订 1）
│   │   ├── extract\  ThermalCore.sp / ThermalCore_RC.sp / thermal_nodes.csv /
│   │   │              thermal_K.mtx / ThermalTemperatureMap.csv / thermal_elements.csv /
│   │   │              extraction_report.json / thermal_binding.json / stage_receipt.json
│   │   │              （2.0.1 起 extract 产无源无边界基础网表 ThermalCore.sp，不再产 ThermalNetList.sp）
│   │   ├── apply\    ThermalNetList.sp / ThermalNetList_RC.sp / ThermalNodePower.csv /
│   │   │              source_transfer.json / thermal_apply_binding.json / stage_receipt.json
│   │   │              （2.0.1 新增：apply 在基础网表上加边界/热源，产最终 ALPS 网表）
│   │   ├── post\      VolumeTemperatureAtOperatingPoint.msh / NodeTemperatureAtOperatingPoint.csv /
│   │   │               MaximumTemperature.txt / TemperatureProcessReport.txt /
│   │                   post_binding.json / stage_receipt.json
│   │   └── alps\      【平台导入区（v1.7）：task_layer 写、thermal post 读，§三 D1a】
│   │                   thermal.op0（post 默认 op0 位置）/ import_receipt.json（审计件）
│   ├── alpsrunner\     【模块产物区：alpsrunner 独占】
│   │   └── simulate\ <runId>\  run bundle（run_summary.json / SHA256SUMS.txt / console.log /
│   │                      ThermalNetList.sp / ThermalNetList.sp.sim\ / .op0 …）
│   ├── dc_resistance\  【模块产物区：dc_resistance 独占】
│   │   ├── DCGeometryExtract\  DC_Base.sp（模型输出，内部求解不读）/ geometry.dcbin / RWGGeometryCoefficients.csv /
│   │   │                        RWGB2N.csv / geometry_report.json / stage_receipt.json（extract 产）
│   │   └── DCResistanceSolve\  RWGPortTriangles.csv / RWG_LocalResistance.csv / RWG_GlobalResistance.mtx /
│   │                            RWG_BranchCurrents.csv / RWG_TriangleVoltages.csv / RWG_TrianglePower.csv /
│   │                            solve_report.json / stage_receipt.json（solve 产）
│   ├── logs\           【模块诊断日志】按模块子目录隔离
│   │   ├── gds2geo\   geo2msh.log（两 msh 阶段共享追加；geo 阶段不写模块日志）
│   │   ├── compact_em\<exe>-<trace_id>.jsonl
│   │   ├── thermal\   extract-<trace_id>.jsonl / post-<trace_id>.jsonl
│   │   ├── alpsrunner\ <exe>-<trace_id>.jsonl
│   │   └── dc_resistance\ <exe>-<trace_id>.jsonl
│   └── tasks\          【任务编排记录：task_layer 独占，模块不写不读】
│       └── <taskId>\  state.json / task.log / job.<stageId>.json
└── .locks\         【锁集中处】<providerId>.*.lock
```

注：
- 模块交付包**只含四件套**（manifest / exe / README / ERROR_CODES），不含输入文件、DATA/ 或 examples//templates/：设置默认件（set_em.json / set_thermal.json）**归平台管理**——初值在平台交付包 `templates/`，平台负责最终内容并传给 UI；模块包无需携带 set_*.json，设置格式/默认值变更在发版说明注明即可（变更 v1.4 修订 1 ①）；UI 选取的输入直接写入 `<dataRoot>\Model\`，自测案例改为**包外案例包单独交付**（ONBOARDING §1.1），平台方归档 `dev/cases/<模块>/`。
- `Result/tasks/` 下的 `state.json` 是 **task_layer 的任务编排记录**（阶段状态/errorCode/outputs/providers 版本快照），模块不写、不读、不依赖其内容做调度判断。详见 §七。

## 三、分区规则

| # | 规则 |
|---|---|
| D1 | `Result/<providerId>/` 模块独占；providerId = manifest 的 id（= 模块包目录名，小写） |
| D1a | **平台导入区例外**（v1.7）：`Result/thermal/alps/` 由 task_layer 写入（ALPS 结果导入：`thermal.op0` / `import_receipt.json`）、thermal post 阶段读取；唯一“模块不写、平台写”的 `Result/<providerId>/<subdir>` 例外区（thermal 模块只读该目录） |
| D2 | 模块内二级目录 = 子阶段名（manifest.stages[].id），一一对应 |
| D3 | `Model/` 是唯一跨模块共享区；源/边界文件按链路命名（source_em.json / source_thermal.json，boundary_em.json / boundary_thermal.json），各消费方只认自己那份；热边界条件一律写 boundary_thermal.json，不得内嵌 source_thermal.json（格式见 §八.2） |
| D4 | 模块诊断日志 → `Result/logs/<providerId>/`；任务编排记录 → `Result/tasks/`（task_layer 所有） |
| D5 | 锁机制按模块：compact_em / thermal 用 `.locks/` 文件锁（命名 `<providerId>.*.lock`，锁文件存在不代表正在运行，陈旧锁由模块自行处理）；gds2geo V1.1 曾用系统命名互斥量、不创建锁文件（不得与旧版文件锁混用同一算例）；**gds2geo V1.2 r2 的 manifest 与 README 均未声明锁/互斥机制**，并发控制以 vendor 程序自身行为为准，平台不额外做锁仲裁。运行中禁止手工干预 |
| D6 | 模块阶段自证文件统一命名 `stage_receipt.json`（可选，放各自阶段目录内）；取代历史上的 extract.state / solve.state |
| D7 | **publisher 机制（docs_1.9 起废止，保留向后兼容）**：正式件落位（如 `Result/gds2geo/em_msh/model_em.msh` → `Model/model_em.msh`）历史上由 **task_layer 统一执行**，落位声明有两机制：① 模块 manifest `produced[].publishTo`；② 平台侧 `pipelines.json` 阶段条目 `publishes`。**docs_1.9 契约起废止**：下游模块经 argsTemplate 的 `{artifact:<ref>}` token 直读上游 `Result/<providerId>/<stageId>/`，平台不再 copy（compact_em 2.0.0 / alpsrunner 1.1.2 修订 / gds2geo 1.4.0 均已直读）。task_layer publisher 代码保留（向后兼容旧模块），但无模块再声明 publishTo/publishes。模块只负责把阶段产物正确写到 `Result/<providerId>/<stageId>/`，**不自己往 Model//Setting/ 搬文件** |

## 四、所有权表

| 目录/文件 | 写者 | 读者 |
|---|---|---|
| `Model/model.gds`、`model_info.*` | UI | gds2geo |
| `Model/*.msh`、`matdb.json` | ~~task_layer publisher（源：gds2geo）~~（**publisher 落位废止**：compact_em 2.0.0 经 {artifact:gds2geo/mesh.em} 直读 Result/gds2geo/em_msh/model_em.msh；matdb.model 自 gds2geo 1.4.0 停产） | ~~compact_em~~、UI（渲染，待确认改读 Result/） |
| `Model/source_em.json` | UI | compact_em（sha 校验） |
| `Model/source_thermal.json` | UI | 热模块（1.0.1 起消费；meshFile 指向热网格实际落位路径） |
| `Model/boundary_em.json` | UI | 预留（暂无消费方） |
| `Model/boundary_thermal.json` | UI | 热模块（边界条件，**必需输入**；格式见 §八.2；thermal 1.0.5 起经 --boundary 传入、SHA 入内部绑定；1.0.1 时代内嵌于 source_thermal.json） |
| `Model/thermal.op0` | ~~UI~~ | ~~热模块（1.0.6-1.0.8 标准位置）~~（**v1.7 起废止**：默认 OP0 位置改 `Result/thermal/alps/thermal.op0`，变更 v1.7 ①） |
| `Model/ThermalNetList.sp` | ~~task_layer publisher（源：thermal extract 阶段）~~（**publisher 落位废止，2026-11-19**：alpsrunner 经 {artifact:thermal/netlist.dc} 直读 Result/thermal/extract/ThermalNetList.sp） | ~~alpsrunner、task_layer（导入新鲜度校验）~~（I7 守卫改核 Result/ 源） |
| `Model/thinfilm_thermal.json` | UI（可选） | 热模块（1.0.9 起） |
| `Setting/ALPSRunner.json`、`Setting/alpsrunner.key` | 用户 | alpsrunner（缺位 → alps 阶段跳过） |
| `Result/thermal/alps/` | task_layer（ALPS 结果导入，v1.7） | 热模块（post 读 op0）、task_layer |
| `Result/alpsrunner/**` | alpsrunner | task_layer（导入校验）、排错 |
| `Setting/set_em.json` | UI | compact_em（v1.3 起生效，2026-11-05；v1.2 时代读合并件 set.json，已废止） |
| `Setting/set_thermal.json` | UI | 热模块（SPICE 仿真设置；thermal 1.0.5 起，格式见 §八.1） |
| ~~`Result/thermal/thermal_extract_control.json`~~ | — | 热模块（**1.0.6 起取消**：提取控制内嵌 `source_thermal.json`（schemaVersion 2）的 `thermal` 对象；1.0.5 时代曾暂存此处，见 §八.1 沿革） |
| `Result/gds2geo/**` | gds2geo | 其下游阶段、task_layer publisher |
| `Result/compact_em/**` | compact_em | 其下游阶段、UI |
| `Result/logs/<providerId>/` | 对应模块 | 排错 |
| `Result/tasks/` | task_layer | 排错、UI |
| `.locks/` | 各后端 | —（禁手工操作） |

## 五、CLI 规则（R1-R3）

| # | 规则 | 说明 |
|---|---|---|
| R1 | **数据根入口**：每个可执行单元必须有一个参数指定 dataRoot（推荐名 `--data-root`；允许别名但须在 manifest 的 `cli.dataRootArg` 字段登记）。其读取的所有相对路径按 dataRoot 解析。**禁止**按 EXE 所在目录解析数据路径 | 已有散参数设计（如 gds2geo 的 --gds/--tech/--output-dir）可通过 argsTemplate 显式传绝对路径适配，不必强行改 CLI |
| R2 | **运行痕迹出口**：日志/私有锁/临时文件经 `--runtime-dir` 指定（task_layer 统一指到 `<dataRoot>/Result/logs/<providerId>/`）；不支持该参数的模块日志固定落此处 |
| R3 | **安装目录只读**：安装目录完全只读时可正常工作（静态链接，不依赖安装目录内 DLL） |

**历史兼容命令约束**：
- 无参模式（双击默认）、EXE 旁 input//output/ 缺省回退、gds2geo_setting.json 等历史行为：**交付版中废弃**（不再作为文档化接口）；
- 若二进制仍保留这些代码路径（未物理删除），manifest 可在 `cli.deprecatedModes` 数组中声明（如 `["no-arg-default", "exe-relative-fallback"]`），task_layer 注册期给出警告；
- 约束范围仅限**数据路径解析**；纯功能性兼容入口（如 gds2geo 的 `convert` 子命令）不受影响，但须单独登记为独立 stage。

## 六、命名与不变式

固定名工件（名字定死，模块不得改）：`model.gds`、`model_info.csv/.xtf`、`matdb.json`、`source_em.json`、`source_thermal.json`、`boundary_em.json`、`boundary_thermal.json`、`set.json`（v1.2 时代）/ `set_em.json` / `set_thermal.json`（v1.3 起）、`thermal_extract_control.json`（Result/thermal/，thermal 1.0.5 起）、`ThermalNetList.sp`（Model/ 发布网表 与 Result/thermal/extract/ 源，v1.7）、`thermal.op0`（Result/thermal/alps/ 平台导入区，v1.7）、`stage_receipt.json`。
模块内部自由区：`Result/<providerId>/<stageId>/` 之内中间产物命名自定，须以 internal ref 登记（MANIFEST_SPEC §五）。

| # | 不变式 | 违反时报 |
|---|---|---|
| I1 | peec_basic 入口时 `Model/*.msh` 数量 == 1 | QS-FMT-INPUT-AMBIGUOUS / 预检 warning |
| I2 | 建模链产物坐标单位 = mm（set_em.json 的 DIM=1000 依赖此条；v1.2 时代为 set.json） | 模块自检 |
| I3 | `source_em.json.meshSha256` == 当前主网格实际 SHA-256（过渡期旧名 port_em.json 同样适用） | QS-IO-FILE-CORRUPTED / 预检 |
| I4 | receipt schemaVersion 在消费者 accept 区间内 | 消费者自报 QS-FMT-* |
| I5 | 锁文件存在 ≠ 错误；运行中不得删除 `.locks/` 内文件 | — |
| I6 | 求解设置文件（按消费者 manifest consumed 声明：set_em.json / set_thermal.json；v1.2 时代为 set.json）存在且 schemaVersion 在消费者 accept 区间内 | 消费者自报 / 预检 |
| I7 | ALPS 导入三向 netlist sha 一致：`run_summary.input_sha256` == sha256(`Result/thermal/apply/ThermalNetList.sp`) == `thermal_apply_binding.json.netlistSha256`（平台导入步骤执行；违例 → 导入中止、op0 不落位，v1.7；thermal 2.0.1 起核 apply 网表 + apply 绑定件，extract 的 thermal_binding.json 只记基础网表指纹不再用于 I7） | QS-TL-ALPS-STALE |

## 七、状态文件职责划分（消除双源）

| 文件 | 写者 | 用途 | 模块是否感知 |
|---|---|---|---|
| `Result/tasks/<taskId>/state.json` | **task_layer** | 任务编排记录：阶段状态机（pending/running/done/failed/skipped）、errorCode、outputs 清单、providers 版本快照、时间戳。UI 通过 task.status/task.result API 读取 | **否**。模块不写、不读、不依赖 |
| `Result/<providerId>/<stageId>/stage_receipt.json` | **模块**（可选） | 模块自证：本阶段执行摘要（输入指纹、输出指纹、关键参数、耗时）。排错与复现用 | 是。模块自愿写；task_layer 不解析内容、不校验、不作为调度依据 |

规则：
1. **调度事实只有一个来源**：task_layer 的 state.json。模块退出码 + task_layer 浅检决定阶段成败，receipt 不影响调度；
2. receipt 是**增强信息**（有更好，没有不影响链路）；写了就按 §七 schema 写，不写也合法；
3. 模块**禁止**写 `Result/tasks/` 下任何文件；
4. 模块**禁止**读其他任务的 state.json 做判断（每次调用是独立的）。

### stage_receipt.json schema（v1，模块可选遵循）

```jsonc
{
  "schemaVersion": 1,
  "provider": "compact_em",        // providerId
  "stage": "extract",              // stage id
  "startedAt": "2026-10-30T14:30:00+08:00",
  "finishedAt": "2026-10-30T14:31:22+08:00",
  "exitCode": 0,
  "inputs": {                      // 本阶段实际消费的工件指纹
    "Model/model_em.msh": { "sha256": "ab12...", "size": 50436 },
    "Setting/set_em.json": { "sha256": "cd34..." }
  },
  "outputs": {                     // 本阶段产出的工件指纹
    "Result/compact_em/extract/model.peec": { "sha256": "ef56...", "size": 102400 }
  },
  "params": { "export": "post,report" },   // 关键运行参数（人可读）
  "notes": []                       // 可选备注（warning 级别信息）
}
```

写入时机：阶段成功或失败后、进程退出前写入（失败时也写，exitCode 非 0）。
失败恢复：写 receipt 失败**不改变**退出码（receipt 是增强信息，丢了不阻塞）；stderr 打一条 warning 即可。

## 八、求解设置（set 文件）格式（取代 set.txt）

**v1.3 起按链路拆分**：EM 侧为 `Setting/set_em.json`（下文 EM 字段样例，compact_em 消费；compact_em ≥v1.3 重发版起生效，2026-11-05 集成落地）；热侧：`Setting/set_thermal.json`（SPICE 仿真设置，thermal 1.0.5 起重发版定形，v1.4）+ 提取控制（thermal 对象：1.0.5 时代独立文件 `Result/thermal/thermal_extract_control.json`，**1.0.6 起内嵌于 `Model/source_thermal.json`（schemaVersion 2，v1.5 修订 1）**），格式见 §八.1。v1.2 时代（compact_em v1.2 / thermal 1.0.1 读合并件 `Setting/set.json` = EM 字段 + `thermal` 对象）在重发版集成前继续有效。以下样例为 `set_em.json` 内容（= v1.2 时代 set.json 的 EM 字段部分）：

```jsonc
{
  "schemaVersion": 1,
  "Solver_SET": 0,
  "MNA_WEIGHT": 1,
  "FS": "1e9",
  "FE": "10e9",
  "N_FP": 100,
  "DIM": 1000,
  "Taylor": 0,
  "SAVE_BIN": 1,
  "SAVE_TXT": 0,
  "SAVE_SP": 0,
  "POST_PROCESSING": 1,
  "POST_FREQ_INDEX": -1,
  "POST_PORT": 1,
  "POST_PLOT_J": 1,
  "POST_PLOT_QE": 1,
  "POST_PLOT_VE": 1,
  "POST_FIELD": 1
}
```

- 键名与原 set.txt 一致（大写蛇形），值为 JSON number/string/bool；
- `schemaVersion` 必填；新增键向后兼容（消费者忽略未知键），删键/改语义 → schemaVersion +1；
- 过渡期：compact_em 下一版 CLI 同时接受 JSON 设置（新）与 `set.txt`（旧，deprecated）；两个文件同时存在时 JSON 优先并打 warning；
- 设置文件样例随**平台交付包的 `templates/` 目录**与案例包提供（ONBOARDING §1.1）；模块包不携带模板（v1.1 的 defaultTemplate 机制从未实现，一并废止）。
- **compact_em v1.3（2026-11-05 集成）**：`set_em.json` 为唯一 JSON 设置名（旧 `set.json` 不再读取；`set.txt` 单独存在仍可读取并打弃用 warning，与新 JSON 并存时 JSON 优先、坏 JSON 不回退）；新增字段 `GROUND_PLANE_ENABLED`（0/1，默认 0）与 `GROUND_PLANE_Z_METERS`（开启参考地时必填，全局 SI 米，与 DIM 无关），约束见 compact_em README「无限 PEC 参考地」；设置文件**整体纳入** artifacts/receipt 指纹——选件变化或内容任意字节变化、历史 set.json 索引均不能复用旧上游结果（设置迁移后需重新提取、求解）；绘图程序与全部 Touchstone sNp 导出（含 legacy 隐式导出）取消，`touchstone` 不是受支持导出名（显式旧导出报 QS-FMT-SETTING-INVALID），S 参数由前端自 `S_parameter.csv` 计算；模块支持 `--s-columns full`（S CSV 附加模块计算的 dB/相位列），平台默认 RI 列。

### 八.1 热侧设置文件格式（set_thermal.json + 提取控制；1.0.5 时代 = 独立控制文件，1.0.6 起内嵌 source_thermal.json）

**`Setting/set_thermal.json`（SPICE 仿真设置，用户交互产生）**：

````jsonc
{
  "schemaVersion": 1,
  "analysis": "op",            // 当前仅支持 op；其他类型明确报错，瞬态暂不支持
  "probe": [ "V(*)" ],         // V(*) = 全部节点（完整温度可视化须保留）；或 V(Tn) 单节点
  "mesh_length_unit": "mm"     // 可选（v1.7 / 1.0.9 起）：m | mm | um，网格长度单位；缺位 = 程序默认
}
````

- 提取程序将其写入两份网表的 `.op` 与 `.probe` 指令（末尾 `.end` 由程序生成）；后处理校验设置指纹——仿真设置更改后需重新生成网表并使用相应求解结果；
- 文件是输入，程序不覆写；默认路径 `Setting/set_thermal.json`（CLI `--simulation-settings` 可指别处）。
- **v1.7（1.0.9）**：新增可选字段 `mesh_length_unit`（m/mm/um，网格长度单位；提取/后处理两阶段均读，缺位 = 程序默认）；新增可选输入 `Model/thinfilm_thermal.json`（薄膜覆写件；缺位 = 不覆写，格式以 vendor 1.0.9 交付件为准）。

**提取控制（thermal 对象）**：1.0.5 时代为独立文件 `Result/thermal/thermal_extract_control.json`（暂存于此，**1.0.6 起取消**）；1.0.6 起内嵌于 `Model/source_thermal.json` 顶层 `thermal` 字段（schemaVersion 2，必需）。内容为原 `thermal` 对象（v1.2 时代合并件 set.json 去掉全部 EM 字段）：

````jsonc
{
  "schemaVersion": 1,
  "thermal": {
    "name": "demo1_4.1",                       // 可选标识
    "selection_id_type": "elementary_entity",  // 固定值（实体选择一律 Elementary ID）
    "mesh_length_scale_to_m": 0.001,           // 网格坐标 → m 比例（mm 网格 = 0.001）
    "tetrahedral_domains": [ { "elementary_volume": 4,
      "material": { "dimension": "volume", "physical_material_id": 3 } } ],
    "thin_layers": [ { "name": "upper",
      "visualization_volume": 2,
      "reference_surfaces": [ 3, 10 ],          // 必须完整铺满（覆盖性检查）
      "reference_position": "bottom",           // bottom | top
      "thickness_m": 5e-07,
      "material_footprints": [ { "surfaces": [ 3 ],
        "material": { "dimension": "surface", "physical_material_id": 4 } } ] } ]
  }
}
````

- 1.0.5 默认路径 `Result/thermal/thermal_extract_control.json`（CLI `--settings`）；**1.0.6 起独立文件与 `--settings` 参数取消**（传入报 exit=2，未知参数）；程序不覆写；
- **暂存说明**：1.0.5 按用户最新指示将该文件置于模块产物区（Result/thermal/），后续拆分/迁移位置由用户再定，届时本规范升版本；
- **最终定形（2026-11-04，用户与 thermal 侧确认，v1.5）**：thermal 下一版起本独立文件**移除**（程序不再消费）；提取控制数据的载体以 vendor 下一版 manifest/README 声明为准（若移入 `source_thermal.json`，格式须发版说明明确，平台预检随 manifest consumed 走）；OP0 默认路径定形为 `Model/thermal.op0`（程序去 source_thermal.json 所在目录读取；1.0.5 时代 `Result/thermal/post/thermal.op0` 自下一版起不再使用）；OP0 与 SPICE 网表暂不做校验。**已落地（thermal 1.0.6，2026-11-04 集成，v1.5 修订 1）**：`thermal` 对象内嵌 `Model/source_thermal.json`（schemaVersion 2：原 sources 字段保留 + 新增 `thermal` = name / selection_id_type / mesh_length_scale_to_m / tetrahedral_domains[] / thin_layers[]）；OP0 标准位置 `Model/thermal.op0` 落地（默认随 source 目录、无旧路径回退）；`boundary_thermal.json`（schemaVersion 1）与 `set_thermal.json`（schemaVersion 1）格式不变。详见 REPACK/thermal.md 第 2 轮回执。 **v1.7 覆写（2026-11-12，thermal 1.0.9 交付覆写，用户确认）**：OP0 默认路径改 `Result/thermal/alps/thermal.op0`（post `--op0` 模板内置该路径、显式 `--op0` 可覆盖、无旧路径回退）；`Model/thermal.op0` 自本版起为历史位置（废止），详见变更 v1.7 ①。
- **版本沿革**：v1.3（2026-11-02 上午稿）曾将 set_thermal.json 定义为 thermal 对象独立件；thermal 1.0.5 重发版（2026-11-02）按用户最新指示将 set_thermal.json 改为 SPICE 仿真设置、thermal 对象移入 thermal_extract_control.json，本条（v1.4）按 1.0.5 实况定形；
- v1.2 过渡期作用域规则（纯热算例 set.json 不复制 EM 字段）自 1.0.5 起随热侧定形取消：热链 set.json 不再存在，set_thermal.json 为纯仿真设置、提取控制无 EM 字段（20261102 案例 set.json 混入 EM 字段的问题已解决）。

### 八.2 `boundary_thermal.json` 格式（热边界条件，独立文件）

````jsonc
{
  "schemaVersion": 1,
  "default_external_boundary": "adiabatic",     // 未声明边界面的默认处理
  "fixed_temperature": [ { "name": "bottom_293p15K",
    "location": "global_bottom_plane",
    "surface_entities": [ 18, 22 ],              // 网格 elementary ID
    "temperature_K": 293.15 } ]
}
````

- **热边界条件（外部边界默认 + 固定温度面）一律写入 `Model/boundary_thermal.json`，不得内嵌于 `source_thermal.json`**；source_thermal.json 只含源定义（meshFile / meshSha256 / total_power_W / sources 等）。20261102 交付的 source_thermal.json 内含 `default_external_boundary` 与 `fixed_temperature` 字段，重发版时移出（见 REPACK/thermal.md 第 1 轮）；
- 热链算例必须提供 boundary_thermal.json（至少声明 default_external_boundary）；热模块经 CLI `--boundary` 读取（固定名 Model/boundary_thermal.json）；
- `boundary_em.json` 仍为预留件（格式 TBD、暂无消费方），与 boundary_thermal.json 互不包含内容；
- `fixed_temperature.surface_entities` 与 sources 的实体选择同为 Elementary ID（不是 Physical ID）。

## 九、禁止事项

1. 写非自己声明的目录（拦截码 `QS-TL-CFG-LAYOUT-VIOLATION`）；
2. 代码硬编码其他模块的目录名/providerId 字符串；
3. 假设 dataRoot 之外路径存在；
4. 交付包携带可读写 `DATA/` 或测试案例（`examples/` 等）——案例包外单独交付（ONBOARDING §1.1）;
5. UI 改写 `Result/` 内文件（UI 只写 `Model/`、`Setting/` 中归它的文件）；
6. 模块写 `Result/tasks/` 下任何文件；
7. 模块自行往 `Model/`、`Setting/` 复制正式件（publisher 职责归 task_layer）。

## 十、版本

本规范带版本（当前 v1.8），manifest 的 `capabilities.dataLayout` 声明遵循版本。破坏性变更（移动契约件/改固定名/改 set 格式）→ 版本 +1，窗口期内全模块适配；新增模块或自由区目录不升版本。
版本记录：v1.1（2026-10-30）→ v1.2（2026-11-02）：port_* → source_* 改名、新增 boundary_* 预留件、包内 examples//templates/ 改为包外案例包交付 → v1.3（2026-11-02）：Setting/set.json 拆分为 set_em.json + set_thermal.json；自 thermal ≥1.0.2 与 compact_em ≥v1.3 重发版集成起生效（模块读取由 manifest consumed 驱动，平台代码不变；v1.2 时代模块继续读合并件 set.json） → v1.4（2026-11-03）：热侧设置按 thermal 1.0.5 重发版定形（set_thermal.json = SPICE 仿真设置；thermal 对象 → Result/thermal/thermal_extract_control.json 暂存；boundary_thermal.json 必需；OP0 默认路径 Result/thermal/post/thermal.op0）；按用户最新指示实施，优先于 v1.3 热侧稿（§八.1）；EM 侧 set_em.json 不变（compact_em v1.3 重发版待到位）→ v1.5（2026-11-04）：thermal 下一版布局定形（用户与 thermal 侧确认）：OP0 默认路径 = Model/thermal.op0（程序去 source_thermal.json 所在目录读取）；移除 thermal_extract_control.json 独立文件（程序不再消费，载体以 vendor 下一版声明为准）；OP0 与 SPICE 网表暂不做校验；自 thermal 下一版重发版集成起生效（**已集成：1.0.6，2026-11-04，见 v1.5 修订 1**） → v1.5 修订 2（2026-11-05）：EM 侧设置定形（compact_em v1.3 集成）：set_em.json 为唯一 JSON 设置（旧 set.json 废止）；绘图程序/Touchstone 导出取消；新增 PEC 参考地字段与设置指纹规则（§八） → v1.5 修订 3（2026-11-06）：thermal 1.0.7 集成（source_thermal.json schema 3 / boundary_thermal.json schema 2 成对接受，布局不变） → v1.6（2026-11-09）：gds2geo V1.2 r2 集成（Result/gds2geo 四目录 em_geo/thermal_geo/em_msh/thermal_msh、10 件产物、receipt 取消、日志收敛 geo2msh.log；EM 正式件落位改为平台侧 pipelines.json `publishes` 声明（机制②），manifest `publishTo`（机制①）保留并存；网格重生成后绑定件重做规则；已知问题：生成网格全流被 compact_em 线元素契约阻塞，见 REPACK）。 → v1.7（2026-11-12）：thermal 1.0.9 + ALPSRunner 1.1.2 集成（OP0 默认位置 → `Result/thermal/alps/thermal.op0`（交付覆写，v1.5 `Model/thermal.op0` 废止；`Result/thermal/alps/` = 平台导入区 D1a）；`Result/alpsrunner/simulate/` 自由区 + `Result/logs/alpsrunner/` 日志 + thermal_basic 重排 extract →（可选）alps → post + 平台 ALPS 导入（I7 三向新鲜度守卫 + `import_receipt.json` 审计件）；`Model/ThermalNetList.sp` 发布网表（机制②）；set_thermal.json `mesh_length_unit` 可选字段 + `Model/thinfilm_thermal.json` 可选输入；I7 新增）→ v1.8（2026-11-20，thermal 2.0.1 集成，docs_1.9 契约）：extract 产基础网表 ThermalCore.sp（不再产 ThermalNetList.sp）+ 新增 apply 阶段产最终网表 Result/thermal/apply/ThermalNetList.sp + thermal_apply_binding.json；consumed 直指共享库 mdbms/materials.json（sv2，废止 Model/matdb.json sv3）+ 网格直读 Result/gds2geo/thermal_msh/；网表无 publishTo；I7 改核 apply 网表 + apply 绑定件。

v1.8 修订（2026-11-23，dc_resistance 2.0.1 集成，新增模块不升版本，§十 规则「新增模块或自由区目录不升版本」）：① **新增模块 dc_resistance**（provider `dc_resistance`，两段 extract→solve，apiVersion 13，docs_1.9 直读契约）；② **输入件**：`Model/model_dc.msh`（电网格，gds2geo 热链产物复用 / 独立生成）+ `Model/mapping.json`（schemaVersion 2，实体→材料 ID 映射）+ `Model/source_dc.json`（schemaVersion 1，直流电源 surfaceId+voltageV）+ `Setting/set_dc.json`（schemaVersion 1，3 求解容差 + `meshLengthScaleToM` UI 保留 EXE 不读）；③ **consumed 直指共享库** `mdbms/materials.json`（schemaVersion 2，EM/热/dc 同库同 ID）；④ **产物区** `Result/dc_resistance/DCGeometryExtract/`（extract 产：DC_Base.sp 模型输出 / geometry.dcbin 几何缓存 / RWGGeometryCoefficients.csv / RWGB2N.csv / geometry_report.json / stage_receipt.json）+ `Result/dc_resistance/DCResistanceSolve/`（solve 产：RWGPortTriangles.csv / RWG_LocalResistance.csv / RWG_GlobalResistance.mtx / RWG_BranchCurrents.csv / RWG_TriangleVoltages.csv / RWG_TrianglePower.csv / solve_report.json / stage_receipt.json）；日志 `Result/logs/dc_resistance/`；⑤ **DC_Base.sp 归属**：是模型输出（标称电导率基础电阻网表），内部求解不读，只作起点/集成方参考；⑥ **重跑口径**：改 source_dc.json（电源）或 set_dc.json（容差）→ 只重跑 solve（extract 缓存复用）；改材料/厚度/网格 → 重跑 extract+solve（判断依据：materialId 是否变化）。回执：REPACK/dc_resistance.md 第 1 轮。

v1.8 修订 2（2026-11-23，dc_resistance 2.0.2 / apiVersion 14 重发，设计 B：dc 直读 gds2geo EM 链产物，不升版本）：① **Model/ 下 model_dc.msh + mapping.json 废止**（不再入 Model/）：dc extract 阶段 consumed ref 由 `{artifact:user/dc.mesh}` + `{artifact:user/dc.mapping}` 改为 `{artifact:gds2geo/mesh.em}` + `{artifact:gds2geo/mapping.em}`（直读 gds2geo EM 链产物 Result/gds2geo/em_msh/model_em.msh + Result/gds2geo/em_geo/model_em_mapping.json）；② **共享库 consumed**：`{artifact:user/dc.materials}` → 共享库 `mdbms/materials.json`（schemaVersion 2，EM/热/dc 同库同 ID）；③ **source_dc.json 仍入 Model/**（user 给的直流电源，schemaVersion 1，surfaceId+voltageV）；④ **EXE 零改动**（DCGeometryExtract.exe / DCResistanceSolve.exe 的 --mesh / --mapping / --materials 参数行为不变，只改 manifest consumed ref）；⑤ **manifest 残留项**：extract/solve 的 `--mesh` 仍指 `{artifact:user/dc.mesh}`（应改 `{artifact:gds2geo/mesh.em}`）、`--materials` 仍指 `{artifact:user/dc.materials}`（应指共享库）——待 dc 下一版修。回执：REPACK/dc_resistance.md 第 2 轮。

v1.7（2026-11-12，thermal 1.0.9 + ALPSRunner 1.1.2 集成，ALPS 远端仿真接入平台，用户确认）：① OP0 默认路径 = `Result/thermal/alps/thermal.op0`（thermal 1.0.9 交付覆写：post `--op0` 模板内置该路径、显式 `--op0` 可覆盖、无旧路径回退；vendor manifest `dataLayoutRevision` 维持 1.5 不变——平台侧覆写不改 vendor 件；v1.5 `Model/thermal.op0` 自此废止，v1.4 时代 `Result/thermal/post/thermal.op0` 早已废止）；`Result/thermal/alps/` = 平台 ALPS 导入区（D1a：task_layer 写、thermal post 读；含 `import_receipt.json` 审计件）；② ALPSRunner 1.1.2（provider `alpsrunner`、stage `simulate`、`bundled:false` 平台环境依赖、EXE 不随模块包）：`Result/alpsrunner/simulate/` 自由区（run bundle 镜像，目录名 = runId）+ `Result/logs/alpsrunner/` 日志；thermal_basic 流水线重排 extract →（可选）alps → post；alps 用户件（`Setting/ALPSRunner.json` / `Setting/alpsrunner.key`）缺位 → 跳过（QS-TL-SKIP-NOINPUT）；**可选上游跳过不再阻断下游**（非可选上游跳过仍阻断，QS-TL-DEP-SKIPPED 语义细化；平台调度变更，见 task_layer README 2026-11-12 条目）；alps 成功后平台导入 OP0：三向新鲜度守卫（I7）+ 导入回执；离线回归 = 预置 `Result/thermal/alps/thermal.op0` 形态；③ `Model/ThermalNetList.sp` 发布网表（extract `thermal/netlist.dc` 经平台阶段库 `publishes` 机制②落位，复制语义、Result/ 源保留；alpsrunner 固定输入位）；④ `set_thermal.json` 增可选字段 `mesh_length_unit`（m/mm/um）+ `Model/thinfilm_thermal.json` 可选输入（§八.1）；⑤ I7 新增（三向 netlist sha 守卫，QS-TL-ALPS-STALE）。

v1.2 修订 2（2026-11-02 下午，布局不变、契约细化）：① 定义 boundary_thermal.json 格式（§八.2），热边界条件移出 source_thermal.json（thermal 重发版起落地）；② 明确 set.json 作用域（§八.1）：纯热算例不携带 EM 字段；③ 目录树补 Result/thermal 产物区与 logs/thermal 日志行；④ gds2geo 热网格标记为必需（V1.1 起）；⑤ 工艺文件固定为 model_info.csv（gds2geo V1.1 仅接受 CSV，XTF 不再支持）；⑥ D5 锁机制按模块细化（gds2geo V1.1 为系统命名互斥量、无锁文件）。

v1.5 修订 2（2026-11-05，EM 侧设置定形，compact_em v1.3 集成）：① EM 链唯一 JSON 设置 = `Setting/set_em.json`（旧 `set.json` 不再读取、合并件废止，templates/ set.json 初值件删除）；② 绘图程序与全部 Touchstone sNp 导出（含 legacy 隐式导出）取消，S 参数由前端自 `S_parameter.csv` 计算（平台 peec.plotter 路由同步移除；模块 `--s-columns full` 可选输出 dB/相位列，平台默认 RI 列）；③ 新增设置字段 `GROUND_PLANE_ENABLED`/`GROUND_PLANE_Z_METERS`（无限 PEC 参考地，默认关闭）与设置指纹规则（设置文件整体纳入 artifacts/receipt 指纹，内容变化不可复用旧上游结果，§八）。

v1.4 修订 1（2026-11-04，布局不变、交付细化）：① 设置默认件（set_em.json / set_thermal.json）归**平台管理**（初值在平台包 templates/，平台负责最终内容并传给 UI；模块包无需携带 set_*.json，设置格式/默认值变更在发版说明注明，平台更新并传 UI；2026-11-04 会议定）；② peec_basic 移除 plot 阶段（S 参数绘图交前端；平台不再生成 `Result/compact_em/plot\`；compact_em v1.3 重发版起不再提供 plotter exe）。

v1.5（2026-11-04，thermal 下一版布局定形，用户与 thermal 侧确认）：① OP0 默认路径 = `Model/thermal.op0`（程序去 `source_thermal.json` 所在目录（Model/）读取；1.0.5 时代 `Result/thermal/post/thermal.op0` 自下一版起不再使用）；② 移除 `thermal_extract_control.json` 独立文件（程序不再消费；提取控制数据载体以 vendor 下一版 manifest/README 声明为准，若移入 source_thermal.json 须发版说明明确格式）；③ OP0 与 SPICE 网表暂不做校验（1.0.1 时代绑定校验不恢复）。自 thermal 下一版重发版集成起生效（1.0.5 时代包行为不变）；平台侧动作（预检路径、templates、交付说明）**已随 1.0.6 集成执行（2026-11-04）**，见 REPACK/thermal.md 第 2 轮回执。
