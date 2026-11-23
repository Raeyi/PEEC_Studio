# task_layer 对接说明（供 UI 集成）

本文件是**给前端/UI 侧**的对接文档：任务层以 `task_layer.exe` 形式交付，
UI 通过 `QProcess` 启动它，双方用 **stdin/stdout 上的 JSON-RPC 2.0** 通信。
UI 不需要、也不要直接调用计算层的 exe（`compact_em\`、`gds2geo\`）。

任务层职责：接收 UI 的算例目录与流水线名 → 按依赖调度后端程序 → 实时回传进度 → 回传结果文件清单。

---

## 一、交付物与部署

### 1.1 交付目录（UI 直接拿这个）

用打包脚本产出，一条命令：

```powershell
cd PEEC_Stdio\task_layer
powershell -ExecutionPolicy Bypass -File .\tools\package.ps1     # 产出 dist\
```

```text
dist\                     ← 整个目录交给 UI，拷走即用
├── task_layer.exe        ~935 KB  UI 唯一需要启动的进程
├── Qt6Core.dll           6.8 MB   必须与 exe 同目录
├── libstdc++-6.dll                 MinGW 运行时（MSVC 构建时没有这三项）
├── libgcc_s_seh-1.dll
├── libwinpthread-1.dll
├── config\                         必须：模块注册表 + 流水线定义
│   ├── modules.json
│   └── pipelines.json
├── bin\
│   ├── worker_host.exe             DLL 形态模块的宿主（当前流水线用不到，可删）
│   └── Qt6Core.dll
├── UI_API.md                       本文档
├── ERROR_CODES.md                  任务层自有错误码登记（QS-TL-*）
└── README.md
```

重新打包会**清空重建** `dist\`，不会残留旧产物；若 `task_layer.exe` 正被运行中的实例占用导致复制失败，脚本会直接报错中止（不会打出缺主程序的残包）。

**与 compact_em 打包规则的差异**：`compact_em` 的 4 个 exe 是纯静态的（只依赖 `KERNEL32.dll` / `bcrypt.dll`），单文件拷走即可；任务层用了 Qt 核心库，因此需要额外带上 `Qt6Core.dll` 等 4 个 DLL，**不能只拷 `task_layer.exe` 一个文件**。

`config\` 里的两个 JSON 是**可调配置**：后端 exe 换目录、改流水线编排时改它们即可，不用重新编译。

### 1.2 部署布局：程序与数据分离

```text
<部署根>\
├── compact_em\            程序：电磁计算 exe（只读）
├── gds2geo\               程序：建模与网格 exe（只读）
├── task_layer\
│   └── dist\              程序：任务层（UI 启动它）
└── cases\                 数据：dataRoot 只指向这里
    ├── demo\DATA\
    └── <其它项目>\DATA\
```

任务层启动时**从 exe 所在目录逐级向上**查找含 `compact_em` / `gds2geo` 的目录作为模块根。
`dist\` 在 `task_layer\` 下时会自动找到，已实测无需额外参数。

**算例数据不放在程序目录里**，理由：

- 后端程序目录保持"只有程序"，不会被网格、端口、求解结果污染（`model.peec` 单个文件可达 GB 级）；
- 多个版图项目各占一个 `cases\<项目>\DATA`，互不覆盖；
- 不会误删后端自带的示例算例。

已实测：`dataRoot` 指向 `cases\demo\DATA`（在后端目录之外）时，`gds_full` 正常跑完，
产物全部落在该算例目录，两个程序目录没有新增任何算例文件。
如果 UI 侧把 `task_layer\` 单独拷到别处，后端就找不到了，此时必须显式指定：

```powershell
task_layer.exe serve --module-root D:\app\backend
```

`--module-root` 指向**后端包的父目录**（上例中的 `<模块根>`）。

---

## 二、启动与进程管理

```powershell
task_layer.exe serve [--config <目录>] [--bin <目录>] [--module-root <目录>]
```

- `serve` 是固定子命令，缺了会走命令行模式（跑一次就退出），UI 集成时不要漏；
- 三个可选参数都有自动推导，正常部署下不用传；
- 工作目录建议设为 **exe 所在目录**；
- **通道模式必须是 `SeparateChannels`**：stdout 是纯 JSON 消息流，stderr 是任务层自身的告警/崩溃信息，两者不能合并；
- 退出：先发 `shutdown` 请求，再等待进程结束；超时（>10s）才 `kill`。
  任务层也监听了 stdin 关闭，UI 进程崩溃时它会自行退出，不会留僵尸进程。

---

## 三、通信协议

- 传输：stdio，UTF-8，**一行一个 JSON 消息**，以 `\n` 结尾（Compact 契约）；
- 方向：UI 写 stdin 发请求，任务层写 stdout 回响应/通知；
- 三种消息：
  - **请求**：含 `id` + `method` → 必有响应；
  - **响应**：`{jsonrpc, id, result}` 或 `{jsonrpc, id, error}`；
  - **通知**：含 `method` 无 `id` → 任务层主动推送，UI 不应回复；
- 配对：UI 自增 `id`，按 `id` 匹配响应；通知按 `method` 分发。

---

## 四、API 一览

| method | params | 返回 |
|---|---|---|
| `ping` | — | `{pong, app, schemaVersion}` |
| `modules.list` | — | `{modules:[{id,displayName,kind,command,available,resolvedPath}]}` |
| `pipelines.list` | — | `{pipelines:[{id,source,displayName,maxParallel,stages:[...]}]}`（`source`：builtin / local，P3） |
| `inputs.validate` | `{dataRoot, pipeline?, module?, inputs?, selection?}` | `{valid, checked, issues, warnings}` |
| `task.run` | `{pipeline, dataRoot, taskId?, inputs?, selection?, overrides?}` | `{taskId, pipeline, selection?}` |
| `task.provideInput`（P1.5） | `{taskId, stageId, values?}` | `{taskId, stageId, accepted}` |
| `module.run` | `{moduleId, dataRoot, taskId?, inputs?, stageRef?}` | `{taskId, pipeline}` ← **单独启动一个模块**（P3：接线自动路由 + 多候选 stageRef 消歧） |
| `task.cancel` | `{taskId}` | `{cancelled}` |
| `task.status` | `{taskId}` | `state.json` 内容 |
| `task.result` | `{taskId}` | `state` + `resultFiles` |
| `alps.importOp0`（2026-11-12 起） | `{dataRoot, runDir, op0Dest?}` | 成功 `{ok:true, runId, op0Dest, op0Sha256, inputSha256, receipt}`；失败 -32005（`message` 含 `QS-TL-ALPS-*` 码）+ `data:{errorCode, dataRoot, runDir}`（与流水线 `op0Import` 同一导入逻辑，见 §6.2 与 ERROR_CODES §2.8/§3.5） |
| `shutdown` | — | `{bye}` 后退出 |

### 4.1 ping（握手）

```json
{"jsonrpc":"2.0","id":1,"method":"ping","params":{}}
```
```json
{"jsonrpc":"2.0","id":1,"result":{"pong":true,"app":"task_layer","schemaVersion":1}}
```

### 4.2 modules.list（拿到模块与可用性）

```json
{"jsonrpc":"2.0","id":2,"method":"modules.list","params":{}}
```

返回片段：

```json
{"id":2,"result":{"modules":[
  {"id":"phys.model_parse","displayName":"物理模型解析（GDS2GEO 源模型）",
   "kind":"external","command":"gds2geo.exe",
   "available":true,"resolvedPath":"C:\\...\\gds2geo\\gds2geo.exe"},
  {"id":"sim.solver","displayName":"仿真求解（MNA/ALPS，待接入）",
   "kind":"dll","command":"sim_solver.dll","available":false,"resolvedPath":""}
]}}
```

- `available: true` 表示当前部署下能真的找到程序；`false` 是尚未接入的占位模块；
- UI 的"单独运行某个模块"列表请只展示 `available: true` 的项。

### 4.3 pipelines.list（拿到可跑的流水线）

```json
{"jsonrpc":"2.0","id":2,"method":"pipelines.list","params":{}}
```

返回片段（P2 起内置配置为 schemaVersion 2，阶段带 `ref` 物化溯源）：

```json
{"jsonrpc":"2.0","id":2,"result":{"pipelines":[
  {"id":"peec_basic","displayName":"电磁基本链路","maxParallel":1,
   "stages":[{"id":"extract","module":"peec.model_extract","name":"PEEC 模型提取",
              "ref":"em.model_extract","optional":false,"dependsOn":[]},
             {"id":"solve","module":"peec.solver","name":"频域求解",
              "ref":"em.solver","optional":false,"dependsOn":["extract"],
              "requires":["Result/compact_em/extract/model.peec"]},
             {"id":"post","module":"peec.post","name":"源/场后处理",
              "ref":"em.post","optional":true,"dependsOn":["solve"],
              "requires":["Result/compact_em/extract/model.peec",
                          "Result/compact_em/solve/S_parameter.csv"]}]},
  {"id":"thermal_basic","displayName":"热基本链路",
   "stages":[{"id":"extract","module":"thermal.extract","name":"热路提取",
              "ref":"thermal.extract","optional":false,"dependsOn":[],
              "artifacts":{"user/thermal.mesh":"Result/gds2geo/thermal_msh/model_thermal.msh"}},
              {"id":"apply","module":"thermal.apply","name":"热网表条件更新（边界/热源）",
              "ref":"thermal.apply","optional":false,"dependsOn":["extract"],
              "requires":["Result/thermal/extract/ThermalCore.sp"]},
              {"id":"alps","module":"alps.simulate","name":"ALPS 远端仿真",
              "ref":"alps.simulate","optional":true,"dependsOn":["apply"],
              "requires":["Result/thermal/apply/ThermalNetList.sp","Setting/ALPSRunner.json","Setting/alpsrunner.key"],
              "op0Import":{"to":"Result/thermal/alps/thermal.op0"}},
              {"id":"post","module":"thermal.post","name":"温度后处理",
              "ref":"thermal.post","optional":true,"dependsOn":["apply","alps"],
              "artifacts":{"user/thermal.mesh":"Result/gds2geo/thermal_msh/model_thermal.msh"},
              "requires":["Result/thermal/alps/thermal.op0",
                          "Result/thermal/apply/ThermalNetList.sp"]}]}}

**thermal_basic 两个 .sp 的归属（UI 交付口径，2026-11-20 thermal 2.0.1）**：
- `extract` 产 **`Result/thermal/extract/ThermalCore.sp`**（无源无边界**基础网表**）→ 供**厦大可视化展示**接入（外部工具，后续接入；平台不消费此件）。
- `apply` 产 **`Result/thermal/apply/ThermalNetList.sp`**（加了边界/热源的**最终 ALPS 网表**）→ 供 **alpsrunner 远端求解**（alps 阶段的 `--input`）。
- 「只出基础网表给可视化」= 跑 `extract`（selection 子集）；「出最终网表给求解」= 跑 `extract`+`apply`。alps/post 为 optional（缺 ALPS 配置/私钥或 OP0 时按 `QS-TL-SKIP-NOINPUT` 跳过，不阻断主链）。
]}}
```

stage 对象字段：`id / module / name / optional / dependsOn` 必有；以下仅当非空才出现：
- `artifacts`：`{ref: dataRoot 相对路径}`，跨模块工件路由——该阶段启动时，ref 对应的输入文件按此路径解析（覆盖模块 manifest 的默认位置）；
- `requires`：dataRoot 相对路径数组，可选阶段的启动前置文件，缺失时该阶段以 `QS-TL-SKIP-NOINPUT` 跳过（不阻断主链）；
- `ref`（P2 起）：阶段库引用（schemaVersion 2 形态的物化溯源；v1 内联形态无此字段）；
- `params`（P2 起）：object，阶段参数（阶段库 + 本地覆盖按键级合并的物化结果），启动时按 `--key value` 追加进模块 CLI；
- `userGate`（P1.5 起）：闸门定义（结构与 `task.provideInput` 见下文“用户闸门”小节）。
- `publishes`（2026-11-12 起）：对象按键合并，本地键赢；键 = 模块 artifact ref，值 = dataRoot 相对落位路径——阶段 exit 0 后平台按 copy 语义落位。这是 schema 机制（模块 manifest `produced[].publishTo` 或阶段库/阶段 `publishes` 均可声明）。**docs_1.9 直读模式起，EM 网格与热网表都不再走此机制**（gds2geo mesh 与 thermal apply 产物均无 publishTo，模块直接读 `Result/` 下产物），当前 `pipelines.json` 各流水线均不声明 `publishes`；保留此字段是为兼容仍需 copy 落位的模块。
- `op0Import`（2026-11-12 起）：对象 `{to}`（OP0 目标，dataRoot 相对路径，须为 `Model/`/`Setting/`/`Result/` 下）——阶段模块 exit 0 后平台执行 OP0 导入：run bundle 前后差集 + `run_summary.json` 8 字段门 + `SHA256SUMS.txt` 逐条复核 + I7 三向新鲜度守卫；成功落位 OP0 并在同目录写审计件 `import_receipt.json`，失败该阶段置 Failed、下游阻断（`QS-TL-ALPS-*`，见 §6.2 与 ERROR_CODES §2.8/§3.5）；库定义为默认，本地有则整对象赢（无按键合并）。

#### 阶段库与 ref 组合（`pipelines.json` schemaVersion 2，P2 起）

`pipelines.json` 顶层可定义 `stages` 对象（阶段库）：key = ref，条目为同一模块接线的**库级默认**：`{module(必填), name?, params?, artifacts?, requires?, optional?, userGate?, publishes?, op0Import?}`（末两者 2026-11-12 起）。
pipeline 的阶段条目此时写 `{id, ref, dependsOn, [本地覆盖]}`；`ref`（引用库）与 `module`（v1 内联形态）必须恰有其一，同时出现或缺失 → 加载期拒绝。
物化规则（加载期完成，运行期行为与 v1 内联完全一致）：

| 字段 | 规则 |
|---|---|
| `params` / `artifacts` / `publishes` | 对象按键合并，本地键赢（2026-11-12 起含 `publishes`） |
| `op0Import` | 库定义为默认；本地有则整对象赢（**无按键合并**）；`to` 须为 `Model/`/`Setting/`/`Result/` 下非空相对路径（阶段 exit 0 后平台执行 OP0 导入，见 §6.2 与 ERROR_CODES §2.8/§3.5） |
| `requires` / `optional` / `name` | 本地有则本地，否则库定义（name 再兜底 stage id） |
| `userGate` | 库定义为默认；本地可 extends（新增键），**库级闸门键不可被本地覆盖/取消** |
| `dependsOn` / `id` | 恒为本地（DAG 局部信息） |

- 未知 `ref` → **加载期 fail-fast**（config error；serve 启动即返回 `ErrConfig` 并以退出码 2 结束）。
- `params` 键在加载期对照模块 manifest `allowedArgs` 白名单校验（fail-fast）；模块注册存在性仍留启动期（`QS-TL-CFG-UNKNOWNMODULE`，现状）。
- `params` CLI 化：按 `--key value` 追加，与 overrides / 闸门值同一机制；同键时最具体者赢（顺序：闸门值 > 任务级 overrides > 阶段 params，ModuleRunner 去重保留尾随出现，模块 CLI 与 job.json 中只出现一次）。
- 同一 ref 可被多条链引用，各自本地覆盖互不串扰（物化在引用处完成）。
- `schemaVersion >= 3` → 加载期拒绝。内置三流水线已迁移 v2 形态（接线全部上收阶段库，本地仅留 DAG），物化结果与 v1 逐字段等价（见 task_layer/README.md 变更记录 P2 条）。
- `pipelines.list` 每个 pipeline 带 `source` 字段（`"builtin"` / `"local"`，见下）。

#### 部署级覆盖 `pipelines.local.json`（P3 起，L1 层）

`config/pipelines.local.json`（**可选文件**，与 `pipelines.json` 同目录）供集成商/客户 IT 用阶段库组合自定义流水线：

- 格式与主文件相同（schemaVersion 1/2；自带 `stages` 库条目与 `pipelines`）；
- **同名 pipeline id → local 赢**（覆盖整条内置流水线；启动日志留痕，`pipelines.list` 该条目标 `source:"local"`）；同名阶段库 ref 亦 local 赢；local pipeline 的 ref 可跨主/local 两个库解析；
- 与主文件同一套**加载期校验**（ref/module 互斥、未知 ref、DAG、userGate 结构、params 白名单），任何错误**整文件拒载**（fail-fast：serve 启动即 `ErrConfig` 退出 2，错误带 `pipelines.local.json` 前缀）——部署级配置错误要响，不静默忽略；
- 算例级（dataRoot）**不允许**定义流水线（用户区可写性考量）：要"自己的流程"用本文件（L1），要"这次少跑两步"用 `selection`（L2，P1）。

**当前可用状态**（重要）：

| pipeline | 说明 |
|---|---|
| `gds_full` | **建模**：源模型 → 几何准备 → 电磁网格 → 热网格（r2 四段接线：geo_em/geo_thermal/mesh_em/mesh_thermal）；EM 主网格产出 `Result/gds2geo/em_msh/model_em.msh`、材料走共享库 `mdbms/materials.json`（sv2，docs_1.9 直读，无 publisher 落位 `Model/`）；热网格保留在 `Result/gds2geo/thermal_msh/`（docs_1.9 布局，无 handoff）。gmsh 4.11.1（随模块位于 tools/gmsh/）由 task_layer 经子进程环境变量 `GDS2GEO_GMSH_EXECUTABLE` 自动注入，UI 无需处理 |
| `peec_basic` | **电磁**：PEEC 提取 → 频域求解 → 源/场后处理（post 段可选）；S 参数绘图由前端完成（plot 阶段自 2026-11-04 / v1.1 起移除；绘图程序与 Touchstone 导出随 compact_em v1.3 一并取消，2026-11-05 起生效） |
| `thermal_basic` | **热**：热路提取（thermal.extract，必需；产基础网表 `Result/thermal/extract/ThermalCore.sp` 供厦大可视化）→ 条件更新（thermal.apply，必需；加边界/热源产最终网表 `Result/thermal/apply/ThermalNetList.sp`，无 publishTo，docs_1.9 直读）→ ALPS 远端仿真（alps.simulate，可选：ALPS 三件 `Result/thermal/apply/ThermalNetList.sp` + `Setting/ALPSRunner.json` + `Setting/alpsrunner.key` 缺失 → `QS-TL-SKIP-NOINPUT`，可选上游跳过不连带阻断）→ 温度后处理（thermal.post，可选；requires `Result/thermal/alps/thermal.op0`（**thermal 1.0.9 起标准位置**，无旧路径回退）+ `Result/thermal/apply/ThermalNetList.sp`）。输入全部来自上游：热网格经 stage `artifacts` 路由到 `Result/gds2geo/thermal_msh/model_thermal.msh`，材料用共享库 `mdbms/materials.json`（sv2，docs_1.9 直读），热链三件由 UI 写入：`Model/source_thermal.json`（**thermal 1.0.7 起支持简化 schemaVersion 3**（仅 sources：volume_ids 上 total_power，允许空数组，体材料按 mesh Physical 标签 + matdb 自动装配，无需 thermal 提取对象）**与原 schemaVersion 2**（热源 + thermal 提取对象（体域/薄层/材料关联），1.0.6 起引入；1.0.5 时代提取控制为独立文件 `Result/thermal/thermal_extract_control.json`，已取消））+ `Model/boundary_thermal.json`（必需；**1.0.7 起支持 schemaVersion 2**（default adiabatic + boundaries：fixed_temperature（任意面，含内部面）/ convection（h_W_m2K + ambient_temperature_K））**与原 schemaVersion 1**（1.0.5 起独立文件；1.0.1 时代内嵌于 source_thermal.json））+ `Setting/set_thermal.json`（SPICE 仿真设置 analysis/probe，thermal 1.0.5 起；1.0.9 起含可选 `mesh_length_unit`：m/mm/um，两阶段读取；1.0.9 起另支持可选薄膜覆写件 `Model/thinfilm_thermal.json`，缺位 = 不覆写）；程序按成对版本解析（source 2 配 boundary 1、3 配 2；错配 → 模块 exit 2 QS-TH-FMT-INPUT）；最简单算例（无热源、两个固定温度面）= `dev/cases/thermal/heater`（schema 3 空 sources + schema 2 边界；验收 6089 节点 / 608 @500 K / 1961 @293.15 K / 0 W；post 6089/6089，max 500 K，min 293.145 K）；OP0 标准位置（**1.0.9 起 `Result/thermal/alps/thermal.op0`**，`Model/thermal.op0` 废止；1.0.5 时代 `Result/thermal/post/` 早已废止）：alps 缺位时用预置工作点（离线/回归形态），alps 成功时由平台导入步骤落位（run_summary 8 字段门 + SHA256SUMS 复核 + I7 三向新鲜度守卫，同目录审计件 `import_receipt.json`）；post 不检查网表来源（1.0.7 起，1.0.9 延续），1.0.8 起映射缺温用最近已知温度网格节点就近填补（CSV `value_source` 列标记，不自动补值 → 无法填补 exit 2 `QS-TH-FMT-INPUT`；1.0.7 严格校验为旧版行为） |
| `dc_basic` | **直流电阻（dc_resistance 2.0.1，apiVersion 13，docs_1.9 直读）**：基础几何 + 基础电阻网表提取（extract，产 `Result/dc_resistance/DCGeometryExtract/` 的 `DC_Base.sp` + `geometry.dcbin` 缓存 + `RWGGeometryCoefficients.csv`/`RWGB2N.csv`/`geometry_report.json`）→ 内部 DC 求解（solve，产 `Result/dc_resistance/DCResistanceSolve/` 的支路电流/节点电压/三角形功率 + `RWG_GlobalResistance.mtx` + `solve_report.json`）。仅用材料库标称电导率（不消费温度/传感器公式）；**`DC_Base.sp` 是模型输出（内部求解不读，网表与实际电路求解器的兼容性由集成方验证）**；改电源/容差只重跑 solve，改材料/厚度/网格须重跑 extract+solve。输入：`Model/model_dc.msh` + 共享库 `mdbms/materials.json`（sv2，docs_1.9 直读，无 publisher 落位 `Model/`）+ `Model/mapping.json`（sv2）+ `Model/source_dc.json`（UI 写 source/return 的 surfaceId + voltageV）+ `Setting/set_dc.json`（3 求解容差；`meshLengthScaleToM` 为 UI 保留字段，EXE 不读，长度比例只取 MSH 的 `$GDS2GEOUnits dim`）。UI 从 `solve_report.json` 读 `sourceCurrentA`/`returnCurrentA`/`totalJoulePowerW`，逐三角形坐标与功率从 `RWG_TrianglePower.csv`。算例 `dev/cases/dc_resistance`（8666 电三角形 / 12734 支路，1 V 下源电流 ≈0.0276237708843 A） |
| `gds_geoedit` | **几何编辑（按需，gds2geo 1.3.0_fix，2026-11-16 hotfix 起）**：单阶段 `geoedit`（geoedit.exe；gmsh 4.11.1 与 gds_full 同口径注入：子进程 env `GDS2GEO_GMSH_EXECUTABLE` 指 `tools/gmsh/gmsh.exe` + PATH 前置 `tools/gmsh/`）。前置：UI 在 `Model/geoedit/` 备妥正式导出三件（`model.geo` / `model.json` / `matdb.json`——由 `gds2geo --target em|thermal --geo-name model.geo` 正式导出后宿主放入；**勿手改签名包成员**）+ `Model/geoedit_request.json`（add-point / add-line / add-surface，坐标按输入 dim）后触发；输出 = `Result/gds2geo/geoedit/` 同名三件（GEO/JSON schemaVersion 4、MATDB 3，坐标沿用输入 dim）；输入缺失 → 阶段跳过（`QS-TL-SKIP-NOINPUT`，不阻断）；编辑后须重绑/重网格（vendor acceptance）；平台不自动发布 `Model/`（重绑由 UI 负责） |
| `gds_repair` | **网格检测与修复（按需，gds2geo 1.3.0_fix，2026-11-16 hotfix 起）**：四阶段严格串行 `mshcheck` → `mshfix_plan` → `mshfix_heal` → `mshfix_verify`（mshcheck.exe 0.23.0 / mshfix.exe 1.5.0；mshfix 直接 PE 依赖 `tools/gmsh/gmsh-4.11.dll`——平台经 modules.json 声明式 `pathPrepend` 前置子进程 PATH，`GDS2GEO_GMSH_EXECUTABLE` 仅选 exe、不解决 DLL 加载）。前置：UI 在 `Model/mshfix/` 备妥 `input.msh`（源 MSH）+ `input.geo`（与 input.msh **同源配对**的正式导出 GEO）后触发；输出 = `Result/gds2geo/mshcheck/detection.json` → `mshfix_plan/plan.json` → `mshfix_heal/healed.msh` + `healing_report.json` → `mshfix_verify/verification.json`（各阶段输出父目录平台宿主预建）。边界：mshfix **拒绝含 `$GDS2GEOUnits`/Tet4 的源 MSH**（勿将 geo2msh 常规带 dim 产出直接接入、勿剥离单位/体单元绕过校验）；计划后检查 unsupported 与可执行动作——无改动/无 connect 计划保留原网格、**不调 heal**（plan exit 2）；mshcheck exit 0 = 完成（issueCount 可非零，**完成 ≠ 网格干净**，仅 Tri3 表面检查）；**acceptance：verify exit 0 且 success=true、detectorIssueCount / detectorTopologyIssueCount 均为 0、validationGates 全过**方接受修复结果；`--detector` 已随 manifest 绑定包内 mshcheck.exe；输入缺失 → 对应阶段跳过（`QS-TL-SKIP-NOINPUT`，不阻断）；发布/材料/端口/热边界重绑由平台（UI 侧）负责 |

进度说明：计算层模块没有百分比/进度条接口，任务层的进度是**阶段级**的（`task.stage.started` / `task.stage.log` / `task.stage.finished`），详见下文"五（补充）、进度与日志的边界"。
模块能否真正运行（程序是否找得到）用 `modules.list` 的 `available` 字段判断（见 4.2）。

### 典型业务流程（四步，中间插着 UI 选端口）

端口只能由人在网格上选，所以**不是一条流水线跑到底**，而是四步：

```text
① UI: task.run gds_full          → 电磁网格产出 Result/gds2geo/em_msh/model_em.msh（docs_1.9 直读，不再 publisher 落位 Model/）
                                   （此时还没有端口文件，建模照样成功；材料走共享库 mdbms/materials.json sv2，不再产案例专属 matdb.json）
② UI: 加载 Result/gds2geo/em_msh/model_em.msh 渲染 → 用户选三角面 → 写 Model/source_em.json（meshFile 指向该 Result 网格 + 其 SHA-256）
                                   同时写求解设置（EM 链只读 Setting/set_em.json，平铺 schemaVersion=1；compact_em v1.3 起生效（2026-11-05），旧 set.json 不再读取）
                                   （格式见 DATA_LAYOUT §八；样例随平台交付包 templates/ 与案例包提供）
③ UI: inputs.validate（可选）     → 跑前体检：文件存在 + 端口↔网格 SHA-256 绑定
④ UI: task.run peec_basic        → 提取 → 求解 → S 参数
```

热链同样在 gds_full 之后展开（热网格不经过 `Model/`，直接引用 gds2geo 的产物）：

```text
① UI: task.run gds_full              → 热网格产出在 Result/gds2geo/thermal_msh/（热物性走共享库 mdbms/materials.json sv2）
② UI: 写求解设置            → v1.2 时代：set.json 增加 "thermal" 对象；thermal 1.0.6 起：写 Setting/set_thermal.json（SPICE 仿真设置）；提取控制（thermal 对象）内嵌于 Model/source_thermal.json（schemaVersion 2；1.0.7 起亦可用简化 schemaVersion 3——无 thermal 对象，见 heater 算例）
                                        （tetrahedral_domains / thin_layers，elementary 实体 ID；
                                        薄层 material_footprints 必须完整铺满 reference_surfaces）
                                        写 Model/source_thermal.json        → meshFile 指向
                                        Result/gds2geo/thermal_msh/model_thermal.msh + 其 SHA-256，
                                        sources/fixed_temperature 用网格 elementary ID
③ UI: task.run thermal_basic         → 热路提取 →（alps 可选：ALPSRunner.json / alpsrunner.key 缺失则跳过）→ 温度后处理（post 无 OP0 时自动跳过；alps 缺位时用预置工作点）
④ 工作点动态化（thermal 2.0.1 起）：alps 阶段提交 Result/thermal/apply/ThermalNetList.sp（apply 产物，
            无 publishTo 直读）经 SSH 到远端 IC618 做 ALPS 仿真；exit 0 后任务层导入步骤（run_summary 门 +
            SHA256SUMS 复核 + I7 三向新鲜度守卫，改核 apply 绑定件 thermal_apply_binding.json）把 OP0 落位 Result/thermal/alps/thermal.op0
            （无旧路径回退；独立通道 alps.importOp0 / CLI alps-import-op0；
            thermal_run.json / 独立控制件均已取消）
```

```json
// ① 建模（不需要端口文件）
{"method":"task.run","params":{"pipeline":"gds_full","dataRoot":"D:/cases/demo/DATA"}}

// ② UI 自己写 D:/cases/demo/DATA/Model/source_em.json 和求解设置（不经过 task_layer）

// ③ 跑前体检（可选但推荐；issues 直接可展示给用户）
{"method":"inputs.validate","params":{"pipeline":"peec_basic","dataRoot":"D:/cases/demo/DATA"}}

// ④ 跑电磁
{"method":"task.run","params":{"pipeline":"peec_basic","dataRoot":"D:/cases/demo/DATA"}}

// 热链：建模完成后（求解设置 / source_thermal.json 已由 UI 写好）
{"method":"task.run","params":{"pipeline":"thermal_basic","dataRoot":"D:/cases/demo/DATA"}}
```

几点约定：

- ① ~ ④ 必须用**同一个 `dataRoot`**；
- **docs_1.9 直读模式**：模块直接从 `Result/<providerId>/<stageId>/` 读输入（电磁网格 `Result/gds2geo/em_msh/model_em.msh`、材料 `mdbms/materials.json`），**不再有 publisher 落位 `Model/` 环节、也不再有「`Model/` 下只有一份 `*.msh`」约束**（正式件不进 `Model/`，`Model/` 只放用户输入件）；
  旧版的 `internal.handoff` 模块与 publisher 落位均已移除，UI 不需要再触发任何交接动作；
- ③ 不是必须的，但强烈推荐——否则端口与网格的 SHA-256 绑定错误要到后端运行中才会被发现
  （报 `QS-IO-FILE-CORRUPTED`）。

### 4.4 inputs.validate（跑之前先体检）

```json
{"jsonrpc":"2.0","id":3,"method":"inputs.validate","params":{
  "pipeline":"peec_basic",
  "dataRoot":"D:/cases/demo/DATA",
  "selection":{"mode":"stages","stages":["post"]}
}}
```

```json
{"jsonrpc":"2.0","id":3,"result":{
  "valid":false,
  "checked":["D:/cases/demo/DATA/Result/gds2geo/em_msh/model_em.msh", "D:/cases/demo/DATA/mdbms/materials.json"],
  "issues":[{"path":"D:/cases/demo/DATA/Model/source_em.json",
             "reason":"missing","detail":"file does not exist"}],
  "warnings":[]
}}
```

UI 应在点击"开始计算"前调用它，把 `issues` 直接展示给用户（路径 + 原因），`warnings` 以次要样式提示。

`selection`（P1 起，可选，语义与 `task.run` 相同）：带选择时只校验**执行入口**——
"依赖不都在选中集"的阶段（resume 先归一为待跑集）——的模块契约输入，加上这些入口
阶段在流水线 `requires` 中声明的上游中间产物（dataRoot 相对路径，如
`Result/compact_em/extract/model.peec`）。全链校验（不带 `selection`）行为不变。
假定完成阶段的产出不在 validate 期重复核验（`task.run` 期预检保证）。

注意：这是**静态输入检查**（文件存在性、source_em.json 与网格的 SHA-256 绑定等）。后端模块在运行中还会做自己的深度校验（格式、物理一致性等），失败时通过 `task.stage.finished` 的 `errorCode` 透传回来（见"六、错误码"与 [ERROR_CODES.md](ERROR_CODES.md)）。

2026-11-10 起体检还包含**执行前契约守卫**：若模块解析后的契约产出路径（outputChecks / publishes）
越出当前 dataRoot，返回 `valid:false`，`issues` 中 `reason=QS-TL-PATH-ESCAPE`（配置级错误；
`task.run` 同样以 `-32004` 拒绝且不创建任务；合法 manifest 不会触发，见 ERROR_CODES.md §2.7）。

### 4.5 task.run（启动任务）

```json
{"jsonrpc":"2.0","id":4,"method":"task.run","params":{
  "pipeline":"peec_basic",
  "dataRoot":"D:/cases/demo/DATA",
  "selection":{"mode":"stages","stages":["post"]}
}}
```
```json
{"jsonrpc":"2.0","id":4,"result":{"taskId":"t-20261028-104233-7f3a1c",
  "selection":{"mode":"stages","stages":["post"]}}}
```

- `dataRoot` **必须是绝对路径**（任务层会把后端进程的工作目录设为它，传相对路径会被二次拼接）；
- `taskId` 可省略，由任务层生成；UI 若要自己管理任务号，可传入（须唯一）；
- 一个任务层进程**同时只能跑一个任务**，重复调用返回 `-32002`；
- 该请求只是"启动"，真正完成靠 `task.finished` 通知。

#### 执行选择 `selection`（P1 起；省略或 `{"mode":"full"}` 即全链运行，行为与 P1 前一致）

| selection | 语义 |
|---|---|
| 省略 / `{"mode":"full"}` | 全流水线运行（默认） |
| `{"mode":"stages","stages":["solve","post"]}` | 只跑指定阶段（可为空集）。未选中的上游阶段记为**假定完成**：`status=done` + `assumed:true` + `errorCode=QS-TL-ASSUMED-DONE`，不执行、不参与失败/阻塞统计；其产出按**在盘工件**作为下游输入 |
| `{"mode":"resume","resumeTaskId":"t-..."}` | 续跑历史任务：历史任务中 `done` 且**记录产出全部在盘**的阶段假定完成，其余真实执行；历史任务中的 `assumed` 阶段不信任、重新执行；`resumeTaskId` 须在同一 dataRoot 下且 `pipelineId` 一致 |

行为约定：

- **创建前预检**：子集/续跑在创建任务**之前**校验"未选中上游产出在盘存在"（流水线 `requires` 声明的中间产物 + 模块契约输入）。不满足 → 直接返回 `QS-TL-SEL-DEP-MISSING`（`errorMessage` 列出具体路径），**不创建任务、不留目录**；
- **阶段内复检**：每个阶段 launch 前再检一次（防运行期间文件被删）。可选阶段缺输入 → `QS-TL-SKIP-NOINPUT` 跳过；必需阶段缺输入 → `QS-TL-SEL-DEP-MISSING` 失败；
- **状态落盘**：`state.json` 顶层增加 `selection`（用户原样传入的选择）与每阶段 `assumed` 标记；全链运行不写这两个字段（旧形态不变）；
- **通知**：非全链时 `task.started` 带 `selection`；每个假定阶段在 `task.started` 后各发一条 `task.stage.finished`（`status=done`、`assumed:true`、`errorCode=QS-TL-ASSUMED-DONE`、`outputs=[]`）；`task.finished` 的 `summary` 末尾追加 `| assumed: <阶段列表>`；
- **路由**：假定完成阶段按其在流水线中的 `artifacts` 路由照常生效；
- **CLI**：`task_layer.exe run`（CLI 子命令）仍只支持全链；`selection` 仅通过 JSON-RPC（UI 侧）传入。

续跑相关错误：pipeline 不匹配 → `resume: pipeline mismatch (state is for '<id>')`；历史阶段不在当前流水线 → `QS-TL-SEL-UNKNOWNSTAGE`；历史阶段记录产出在盘缺失 → `QS-TL-SEL-DEP-MISSING`。

#### 用户闸门 `userGate`（P1.5 起）与 `task.provideInput`

流水线阶段可声明 `userGate`（`pipelines.json` 阶段级可选键；缺省 = 无闸门，行为不变），
让流水线**跑到一半停下来等 UI**（三种交互形态按需组合）：

| 形态 | 键 | 说明 |
|---|---|---|
| F1 产出文件 | `"waitForFiles": ["Model/source_em.json"]` | 等文件出现（dataRoot 相对；**无文件监听**——UI 写完文件后必须调 `task.provideInput` 作为唤醒事件，平台只在收到调用时复检） |
| F2 产出 CLI 参数 | `"inputs": [{"name":"nfp","type":"number","required":true,"description":"频点数"}]` | 值经 `task.provideInput` 的 `values` 传入，**每个键过 manifest `allowedArgs` 白名单**（与 overrides 同一校验路径），拼为该阶段 CLI `--name value` |
| F3 纯确认 | `"confirm": true` | 等显式确认（调用 `task.provideInput` 即确认，`values` 可为空对象） |

运行语义：阶段就绪（依赖全 done）但闸门未满足 → 阶段置 `WaitingInput`（序列化名
`"waiting"`，非终态）、**不启动**、任务保持 busy，发新通知 `task.stage.awaiting`；
闸门全满足后该阶段才真正启动。等待时间**不计入**模块超时（超时自启动起算）；任务级
idle 上限 v1 不设。等待中的阶段可被 `task.cancel`（→ Skipped/`QS-TL-CANCEL`）；
UI 断连按既有 inputClosed→cancel 逻辑收尾。

```json
// 阶段进入/保持等待（可多次：每次 provideInput 后仍未满足会重发，携带最新缺失明细）
{"jsonrpc":"2.0","method":"task.stage.awaiting","params":{
  "taskId":"t-...","stageId":"extract","name":"PEEC 模型提取","module":"peec.model_extract",
  "gate":{"waitForFiles":["Model/source_em.json"],"confirm":true,
          "inputs":[{"name":"nfp","type":"number","required":true,"description":"频点数"}]},
  "missing":{"files":["Model/source_em.json"],"confirmed":true,"inputs":["nfp"]}}}
```

`missing` 字段：`files` = 尚缺的 waitForFiles；`confirmed` = `true` 表示仍需确认
（闸门未开 confirm 或已确认时为 `false`）；`inputs` = 尚缺的 required 输入名。

```json
{"jsonrpc":"2.0","id":8,"method":"task.provideInput","params":{
  "taskId":"t-...","stageId":"extract",
  "values":{"nfp":41}
}}
```
```json
{"jsonrpc":"2.0","id":8,"result":{"taskId":"t-...","stageId":"extract","accepted":true}}
```

- 任务必须活动且该阶段处于 `waiting` → 否则 `QS-TL-INPUT-NOTWAITING`（任务已结束/阶段已启动/未声明闸门）；
- `values` 校验：已提供的键按 `gate.inputs` 类型校验（number/string/bool），且每个键过 manifest `allowedArgs` 白名单（非法键/类型错整体拒绝，错误信息与 overrides 同语义）；required 输入的**完整性**由闸门满足判定承担（未齐则继续等待并重发 `awaiting`）——因此 `provideInput` 支持增量提供，`values` 可为空对象（文件出现后的唤醒事件 / 纯确认）；
- 可**增量提供**：值先存任务记录，闸门全满足后阶段才启动。`values` 拼进该阶段 CLI（`--key value`，与 overrides 同机制）；**与 manifest 模板同键时覆盖模板默认**（模板侧出现被移除，不产生重复 flag）；可见于阶段 `[launch]` 日志 / `job.json` `args`（DllWorker 模块）；
- 留痕：`state.json` 顶层 `providedInputs`（`{stageId: {values, ts, confirmed?}}`，审计）。
- `selection` 与闸门正交：被 gate 的阶段可在 selection 子集中；resume 一个"因等待被 cancel 的任务"→ 该阶段重新进入等待。

### 4.6 模块独立执行（module.run）

不走流水线、单独跑一个模块时用这个（例如只重建网格、只跑一次源模型解析）：

```json
{"jsonrpc":"2.0","id":4,"method":"module.run","params":{
  "moduleId":"phys.model_parse",
  "dataRoot":"D:/cases/demo/DATA"
}}
```
```json
{"jsonrpc":"2.0","id":4,"result":{"taskId":"t1793168978448","pipeline":"single:phys.model_parse"}}
```

要点：

- `moduleId` 取 `modules.list` 里的 `id`；
- **与流水线执行完全一致**：同样收到 `task.started` / `task.stage.*` / `task.finished` 通知，
  同样能用 `task.status` / `task.result` / `task.cancel`；
- 返回的 `pipeline` 字段形如 `single:<moduleId>`，便于 UI 区分"流水线任务"与"单模块任务"；
- 同一进程仍然一次只能跑一个任务（`-32002`）；
- 模块自身的输入契约照常生效，缺输入时报 `QS-TL-INPUT-MISSING`；
- **接线路由（P3 起）**：单模块任务的阶段接线（`artifacts` 工件路由 / `requires` / `params` / `userGate`）从该模块在**所有流水线（含 local）中的物化阶段条目**自动采用——恰好 1 处接线时直接用其库级默认（例如 `thermal.extract` 单跑时 `user/thermal.mesh` 自动路由到 `Result/gds2geo/thermal_msh/model_thermal.msh`，而非 manifest 默认的 `Model/model_thermal.msh`）；0 处 = 无路由（manifest 默认位置）；**>=2 处**时报错并列出候选（形如 `peec_basic/extract, dup_chain/x`），调用方传 `stageRef`（值 = 候选之一，`"pipelineId/stageId"` 格式）消歧后放行：

```json
{"jsonrpc":"2.0","id":5,"method":"module.run","params":{
  "moduleId":"peec.model_extract",
  "dataRoot":"D:/cases/demo/DATA",
  "stageRef":"peec_basic/extract"
}}
```

同一个模块既可以用 `module.run` 单独启动，也可以作为 `task.run` 流水线里的一个阶段，
两种方式走的是同一套执行与状态逻辑，UI 不需要写两套处理。

### 4.7 端口（源）定义（UI 负责写进 `Model/`；规范名 `source_em.json`）

端口只能由用户在网格上选取，任务层既生成不了也猜不出来，所以**端口文件由 UI 直接写到
`{dataRoot}/Model/`**，不经过 task_layer。按 DATA_LAYOUT v1.2 D3，EM 链路规范名为 **`source_em.json`**
（热链路 `source_thermal.json`；`boundary_em.json` / `boundary_thermal.json` 为预留槽位，
暂无消费方、格式待定，UI 可不写）。**UI 只写 `source_em.json`**（当前交付的 compact_em v1.4
版 2026-11-10 起实读新名、不回退旧名）；平台预检仍兼容旧名 `port_em.json`
（新名优先），用于过渡存量算例：

```json
{
  "meshFile": "model_em.msh",
  "meshSha256": "<网格原始字节的 SHA-256>",
  "ports": [
    {"direction": [0,0,1],  "impedanceOhm": 50, "triangleIds": [1, 2]},
    {"direction": [0,0,-1], "impedanceOhm": 50, "triangleIds": [3, 4]}
  ]
}
```

要点：

- `triangleIds` 必须取自**当前这份网格**（UI 加载 `Result/gds2geo/em_msh/model_em.msh` 渲染后让用户选，docs_1.9 直读）；
- `direction` 必须指向从 `triangleIds[0]` 到 `triangleIds[1]` 的方向，否则 EM 报 `QS-BC-PORT-MAPPING_AMBIGUOUS`；
- **`meshSha256` 必须非空且等于实际网格的 SHA-256**，EM 会逐个校验：

  | 填法 | EM 反应 |
  |---|---|
  | 留空 `""` | `QS-FMT-JSON-SCHEMA_VIOLATION`：`meshSha256 must be a non-empty JSON string` |
  | 非空但不匹配 | `QS-IO-FILE-CORRUPTED`：`meshSha256 does not match the selected mesh` |

  **推荐做法**：UI 写文件时自己算好网格 SHA-256（网格文件就是 UI 自己渲染的来源，
  算哈希很便宜），写完再调一次 `inputs.validate` 复核（绑定不符会直接报 issue）。

- **docs_1.9 直读模式**：EM 网格不再落位 `Model/`（正式件不进 `Model/`，`Model/` 只放用户输入件），compact_em 直接读 `Result/gds2geo/em_msh/model_em.msh`。版图迭代产出新网格时，旧网格由 gds2geo 在 `Result/gds2geo/em_msh/` 内自动覆盖，UI 不需要手动清理。

**版图迭代时的失效检测**（重要）：网格重新生成后，端口文件里记的 `triangleIds` 可能与新网格
不再对应。当前由 SHA-256 绑定检查兜底：`inputs.validate` 会报 `source_em.json` 绑定不符
（后端运行时则报 `QS-IO-FILE-CORRUPTED`），此时 UI 应提示用户**重新选端口**；
建模任务本身仍会成功完成。

### 4.8 inputs：可选的动态输入（预留通道）

`task.run` / `inputs.validate` 都接受 `inputs` 对象，会写入 `state.json` 的 `inputs` 字段留痕。
该通道支持通用动态变量（驼峰键转大写下划线：`portJson` → `{PORT_JSON}`、`setFile` →
`{SET_FILE}`），供模块 `argsTemplate` 引用。**当前流水线的模块 manifest 一律走固定路径
（DATA_LAYOUT：`Model/source_em.json`、`Setting/` 求解设置 等），不经过该通道**——
为后续模块预留。

- 当前 `peec_basic` 的输入全部是固定名：`Result/gds2geo/em_msh/model_em.msh`（docs_1.9 直读）、`mdbms/materials.json`（schemaVersion 2 共享库）、
  求解设置（`Setting/set_em.json`，平铺 schemaVersion=1，compact_em v1.3 起生效（2026-11-05）；旧 set.json 不再读取；
  compact_em v1.2 版起 set.txt 弃用；样例随平台交付包 templates/ 提供）；**v1.4（2026-11-10）起严格 schema 校验**：
  DIM/FS/FE 必填（计点模式另需 N_FP）；Solver_SET 仅 0；SAVE_BIN/SAVE_TXT/Taylor/MNA_WEIGHT/SOLVER_MEMORY_MB/SOLVER_THREADS
  出现即拒绝（0 值亦不允许）；GROUND_PLANE_ENABLED=1 需 GROUND_PLANE_Z_METERS；POST_* 控制后处理（POST_FREQ_INDEX -1=最后频点）。
- UI 要改求解设置（FS/FE/N_FP 等）直接写 dataRoot 的 `Setting/`，不经任务层代理；设置文件整体纳入模块 artifacts/receipt 指纹，内容变化后旧上游结果不可复用（需重新提取/求解）；
- v1.4（2026-11-10）起输出列**固定 RI**（`--s-columns` 已移除）：solve 产出 `S_parameter.csv` / `Y_parameter.csv` / `Z_parameter.csv`（`frequency_Hz` + `<i>_<j>_real`/`<i>_<j>_imag`，1-based，i=响应端口、j=激励端口，SI 赫兹）+ `Solver_Diagnostics.csv`；前端自行换算 dB/相位（dB = 20·log10(|Sij|)、相位 = atan2(imag, real)）；
- **post（v1.4 merged-post-20261111）**：产出合并视图 `Result/compact_em/post/Source.msh`（14 视图 J/Qe/Ve/M/Qm/Vm × _real/_imag/_mag）+ `Field.msh`（6 视图 E/H），取 1 个频点（POST_FREQ_INDEX，-1=最后）+ 1 个端口（POST_PORT）；旧版拆分文件（`.msh_Re` 等）不再产出；这两个文件仅列于阶段回执，**不进入平台 resultFiles**（UI 按需读算例目录或回执）。
- `inputs.validate` 会校验必需输入文件存在、`meshFile` 存在且哈希与主网格一致。

### 4.9 task.status / task.result

```json
{"jsonrpc":"2.0","id":5,"method":"task.status","params":{"taskId":"t-20261028-104233-7f3a1c"}}
```

返回 `state.json` 内容：

```json
{"taskId":"t-20261028-104233-7f3a1c","pipeline":"peec_basic","status":"running",
 "startedAt":"2026-10-28T10:42:33","elapsedMs":0,
 "inputs":{},
 "stages":[
   {"id":"extract","moduleId":"peec.model_extract","name":"PEEC 模型提取",
    "status":"done","exitCode":0,"startedAt":...,"finishedAt":...,
    "outputs":["D:/cases/demo/DATA/Result/compact_em/extract/model.peec"],"errorCode":"","errorMessage":""},
   {"id":"solve","moduleId":"peec.solver","name":"频域求解","status":"running",...}
 ]}
```

`task.result` 在其基础上多一个 `resultFiles`（所有阶段产出的并集，均已确认存在）：

```json
{"taskId":"...","status":"done","resultFiles":[
  "D:/cases/demo/DATA/Result/compact_em/extract/model.peec",
  "D:/cases/demo/DATA/Result/compact_em/solve/S_parameter.csv"]}
```

P1 起（仅非全链任务）：顶层多 `selection`（用户原样传入），阶段记录多 `assumed` 布尔（假定完成阶段为 `true`，伴随 `errorCode=QS-TL-ASSUMED-DONE`、`outputs=[]`）。

任务结束后仍可查询（任务层保留最近一次任务），UI 不必在运行中抢答。

### 4.10 task.cancel / shutdown

```json
{"jsonrpc":"2.0","id":6,"method":"task.cancel","params":{"taskId":"..."}}
{"jsonrpc":"2.0","id":7,"method":"shutdown","params":{}}
```

---

## 五、通知（任务层 → UI，实时状态）

| method | params |
|---|---|
| `task.started` | `{taskId, pipeline, ts, selection?}` | `selection` 仅非全链时携带（用户原样传入的选择） |
| `task.stage.started` | `{taskId, stageId, name}` |
| `task.stage.log` | `{taskId, stageId, line}` | 后端 stdout/stderr 逐行转发（非结构化，见"五（补充）"） |
| `task.stage.finished` | `{taskId, stageId, status, exitCode, errorCode, errorMessage, outputs[], assumed?}` | 假定完成阶段（P1 执行选择）带 `assumed:true`，在 `task.started` 后即时发出 |
| `task.stage.awaiting` | `{taskId, stageId, name, module, gate, missing}` | P1.5 用户闸门：阶段进入/保持等待输入（非终态；provideInput 后仍缺会重发） |
| `task.finished` | `{taskId, status, summary, elapsedMs}` |
| `task.cancelled` | `{taskId}` |

UI 建议映射：`task.stage.started` → 阶段打点；`task.stage.log` → 日志窗（后端 stdout/stderr 逐行转发，非结构化文本，高频，注意限流）；
`task.finished` → 收尾，随后调用 `task.result` 拉清单。

阶段 `status`：`pending` / `running` / `done` / `failed` / `skipped` / `notConfigured` / `waiting`（P1.5 用户闸门等待中，非终态）。

---

## 五（补充）、进度与日志的边界

计算层模块（gds2geo / compact_em）目前**没有结构化的进度接口**：它们只在 stdout/stderr 输出人可读文本，机器侧只有进程退出码（2026-11-12 起两模块 errorContract=none，不再提供结构化 stderr JSON）。因此任务层回传给 UI 的"进度"是三层信息，UI 需要区分使用：

| 来源 | 内容 | 性质 |
|---|---|---|
| `task.stage.started` / `task.stage.finished` | 阶段打点与终态（含 exitCode/errorCode/outputs） | **结构化**，可驱动进度条骨架与阶段状态 |
| `task.stage.log` | 后端 stdout/stderr 逐行转发（UTF-8 优先，出现替换字符回退本地代码页） | **非结构化文本**；失败原因在此 + `exitCode` |
| `state.json`（`task.status` / `task.result`） | 全量阶段记录 + 结果文件清单 | 结构化，可随时拉取兜底 |

要点：

1. 任务层**不会解析**后端的百分比/进度行（当前后端也没有这种输出），不做假进度；UI 进度条建议按"阶段数"打点，用 `task.stage.log` 填充日志窗（高频，需限流）。
2. 2026-11-12 起**两模块 errorContract=none**（无结构化 stderr JSON）：失败 `errorCode` 固定 `QS-TL-MOD-EXEC` + 进程 `exitCode`（compact_em：extract 0/1/2、solve 0/1、post 0/1/2；gds2geo：0/2/5）；失败原因在 `task.stage.log` 文本与 `errorMessage`。
3. **v1.4（2026-11-10）起不再写 stderr JSON / jsonl 诊断文件**：失败原因在 `task.stage.log` 文本 + 进程退出码（见第 2 条）；各阶段运行回执 `stage_receipt.json`（best effort，与产出同目录落盘）可按需读取。
4. gds2geo 的日志由任务层经 `--runtime-dir` 写到算例目录的 `Result/logs/gds2geo/`（符合 DATA_LAYOUT R2）；当前版本（r2/1.3.0）以系统命名互斥量控制并发、不创建 `.lock` 文件（不得与旧版文件锁程序混用同一算例）；任务层的 `task.log`/`state.json` 在 `Result/tasks/<taskId>/`。

---


## 六、错误码

### 6.1 RPC 层（`error.code`）

| code | 含义 | UI 建议 |
|---|---|---|
| -32000 | 已取消 | 提示用户已取消 |
| -32001 | 任务不存在 | 刷新任务列表 |
| -32002 | 已有任务在运行 | 禁用"开始"按钮，等 `task.finished` |
| -32003 | 输入非法 | 展示 `error.data` 里的 `issues` |
| -32004 | 配置错误（modules.json/pipelines.json 加载失败；2026-11-10 起含执行前契约守卫拒绝：rebind 的契约路径越出 dataRoot 时 `task.run` 直接拒绝，`message` 含 `QS-TL-PATH-ESCAPE` + 越界路径） | 提示部署/配置异常，看 stderr / `message` |
| -32005 | 模块执行失败 | 展示 `errorCode` |

### 6.2 阶段层（通知里的 `errorCode`）

机器按 `errorCode` 分支，**不要解析文本**。格式为 `QS-TL-<域>-<错误名>`（2026-11-12 起三模块 errorContract=none：compact_em v1.4 / gds2geo 1.3.0 / alpsrunner 1.1.2，模块自身 QS 码不再存在；失败原因在 `errorMessage` 文本 + `exitCode`）。ALPS 结果导入码（`QS-TL-ALPS-*`）为任务层自有域（见下）。

| errorCode | 含义 |
|---|---|
| `QS-TL-INPUT-MISSING` | 必需输入缺失（`errorMessage` 含具体路径） |
| `QS-TL-MOD-NOTFOUND` | 后端程序未找到（部署路径不对） |
| `QS-TL-MOD-EXEC` | 后端程序非 0 退出（compact_em/gds2geo/alpsrunner 均 errorContract=none：平台固定本码 + 携带进程退出码，模块不产生结构化 stderr JSON；alpsrunner 退出码 0/2/3/4/5/124/130 见 ERROR_CODES 3.5） |
| `QS-TL-OUTPUT-MISSING` | 宣告成功但没有产出文件 |
| `QS-TL-MOD-TIMEOUT` | 阶段超时 |
| `QS-TL-CANCEL` | 用户取消 |
| `QS-TL-DEP-BLOCKED` | 上游失败导致跳过 |
| `QS-TL-DEP-SKIPPED` | 上游被跳过导致跳过（2026-11-12 起：**可选**上游跳过/取消不连带阻断，下游按自身 `requires` 判定；ALPS 场景：alps 阶段缺用户件 → `QS-TL-SKIP-NOINPUT`，post 用预置工作点） |
| `QS-TL-SKIP-NOINPUT` | 可选阶段自身输入缺失 |
| `QS-TL-INPUT-NOTWAITING` | 用户闸门（P1.5）：provideInput 时任务非活动、阶段不在等待、或未声明闸门 |
| `QS-TL-SEL-UNKNOWNSTAGE` | 执行选择/stages 含流水线中不存在的阶段（或续跑的历史阶段不在当前流水线） |
| `QS-TL-SEL-DEP-MISSING` | 未选中上游产出在盘缺失（创建前预检或阶段内复检；`errorMessage` 含具体路径） |
| `QS-TL-ASSUMED-DONE` | 假定完成标记（非错误：执行选择下未选中阶段/续跑信任阶段不执行，直接按在盘产出记账） |
| `QS-TL-CFG-UNKNOWNMODULE` | 流水线引用了未注册的模块（配置错误） |
| `QS-TL-CFG-DEADLOCK` | 依赖无法解析/成环，任务被强制收尾（配置错误） |
| `QS-TL-MOD-NOTCONFIGURED` | 内建动作未识别（internal 模块 command 配置错误） |
| `QS-TL-WORKER-NOTFOUND` | DLL 模块的 worker_host 宿主未找到 |
| `QS-TL-IO-JOB` | job JSON 写入失败（DLL 模块任务定义落盘失败） |
| `QS-TL-PATH-ESCAPE` | 执行前契约守卫（2026-11-10）：模块 outputChecks / publishes 经 rebind 解析越出当前 dataRoot → `task.run` 以 -32004 直接拒绝（不创建任务）；`inputs.validate` 报本 issue。不出现在 `task.stage.finished` |
| `QS-TL-ALPS-NORUN / MULTIRUN / BADSUMMARY / BADSHA / STALE / IO` | ALPS 结果导入（2026-11-12 起；任务层自有域，抛出点 `io/AlpsImport.cpp`）：流水线形态阶段模块 exit 0 后经 `op0Import` 触发，失败该阶段置 Failed、下游阻断；独立通道 `alps.importOp0` / CLI `alps-import-op0` 失败 -32005 + `data.errorCode`；成功落位 `Result/thermal/alps/thermal.op0` + 同目录 `import_receipt.json`，I7 三向新鲜度守卫（run_summary.input_sha256 = 现 `Model/ThermalNetList.sp` sha = `thermal_binding.json.netlistSha256`，否则 STALE） |
| ~~`QS-FMT-* / QS-SOLV-* / ...`~~ | （历史行，已失效）计算层模块自身错误码原样透传；**2026-11-12 起三模块 errorContract=none** |

---

## 七、算例目录约定（UI 需要准备的 dataRoot）

**`dataRoot` 是唯一的数据根。** 所有后端模块——gds2geo（建模）、compact_em（电磁），
以及后续接入的任何模块——输入与输出都在这个目录里完成；任务层不会往后端程序目录写算例数据。
UI 侧只需要维护这一个目录，新增模块也不会改变这个约定。

```
dataRoot = <部署根>/cases/<项目名>/DATA
```

**`peec_basic` 的算例布局**（按 DATA_LAYOUT v1.2）：

```text
<case>\DATA\
├── Model\        主网格 *.msh（恰好一份）、matdb.json、source_em.json（规范名，v1.2）
│                 + boundary_em.json（预留）；平台预检仍兼容旧名 port_em.json（compact_em 不再读旧名）
├── Setting\      求解设置：set_em.json（EM，compact_em v1.3 起生效；v1.4（2026-11-10）起严格 schema 校验，见 4.8）+ set_thermal.json（SPICE 仿真设置）；v1.2 时代合并件 set.json 已废止
├── Result\
│   ├── compact_em\  模块产物区（按 stage 子目录）：extract\（model.peec）solve\（S/Y/Z_parameter.csv + Solver_Diagnostics.csv）post\（Source.msh/Field.msh 合并视图，仅回执列出）
│   ├── logs\compact_em\  运行日志（--runtime-dir 写入，人可读文本；v1.4 起不再写 jsonl）
│   └── tasks\<taskId>\  state.json + task.log（仅任务层写）
└── .locks\       锁文件（规范位置）
```

`source_em.json` 必须与主网格绑定（`meshFile` + `meshSha256`），改动网格后要重新生成源文件，
否则提取阶段会报文件损坏类错误（`QS-IO-FILE-CORRUPTED`）。

注意：当前交付 compact_em v1.4（2026-11-10）产物按阶段落到 `Result/compact_em/<stage>/`，
二进制实读 `source_em.json`（不再读旧名 `port_em.json`，见 4.7）。v1.4 模型为 FreeSpace `PEECFS02`/version2
（2026.11.10-v1.4），与旧 Compact `PEECPK01` 模型二进制不兼容——旧版本算例需重新提取；set_em.json 严格 schema 见 4.8。

**`gds_full` 的算例布局**（输入是版图而不是网格）：

```text
<case>\DATA\
├── Model\        输入：model.gds + model_info.csv（平台契约仅 CSV，不接受 XTF；原生 CLI 的 XTF 子集平台不使用）
│                 输出（docs_1.9 直读）：model_em.msh（Result/gds2geo/em_msh/）+ 材料共享库 mdbms/materials.json（sv2）
├── Result\
│   ├── gds2geo\
│   │   ├── em_geo\      电磁几何：model_em.geo / model_em.json / matdb.json
│   │   ├── thermal_geo\ 热几何：model_thermal.geo / model_thermal.json / matdb.json
│   │   ├── em_msh\      电磁网格：model_em.msh（docs_1.9 直读，无 publisher 落位 Model/；材料走共享库 mdbms/）
│   │   └── thermal_msh\ 热网格：model_thermal.msh / matdb.json（r2 起必需）
│   ├── logs\gds2geo\  日志/诊断/私有暂存（无锁文件，系统命名互斥量；任务层经 --runtime-dir 写入）
│   └── tasks\<taskId>\  state.json + task.log
└── .locks\       锁文件（规范位置）
```

注意：gds2geo（r2 / 1.3.0）以系统命名互斥量做并发保护、不创建锁文件（旧版文件锁位于
`Result/gds2geo/runtime/`，不得与旧版混用同一算例）；任务层自己的 `task.log` 和 `state.json` 始终在算例的
`Result\tasks\<taskId>\` 下。r3 另随附辅助工具 geoedit / mshcheck / mshfix（平台默认不接入流水线，仅以辅助命令暴露）。

### `thermal_basic` 算例布局（按 DATA_LAYOUT v1.7）

（dataRoot 下；以 dev 算例 heater_reextract_20261109 为例）

```text
case\
├─ Model\
│  ├─ source_thermal.json             # 热源（schema 3 空 sources 或 schema 2）
│  ├─ boundary_thermal.json           # 边界（schema 2）
│  ├─ matdb.json                      # 材料库（gds_full 发布）
│  ├─ model_thermal.msh               # 热网格（gds2geo 产出）
│  ├─ ThermalNetList.sp               # apply 产物：最终 ALPS 网表（Result/thermal/apply/，无 publishTo；alps --input 直读）
│  └─ thinfilm_thermal.json（可选）   # 1.0.9 薄膜覆写件，缺位 = 不覆写
├─ Setting\
│  ├─ set_thermal.json                # SPICE 设置（+ 可选 mesh_length_unit：m/mm/um）
│  ├─ ALPSRunner.json                 # ALPS 远端配置（schema 2；随算例提交，用户确认）
│  └─ alpsrunner.key                  # SSH 私钥（随算例提交，用户确认 2026-11-12）
└─ Result\
   ├─ thermal\extract\                # 发布源：ThermalNetList.sp / ThermalNetList.rc / ExtractReport + thermal_binding.json
   ├─ thermal\alps\                   # 平台 ALPS 导入区（D1a）：thermal.op0 + import_receipt.json（同目录审计件）
   ├─ thermal\post\                   # 7 产物：NodeTemperatureAtOperatingPoint.csv（value_source 列）/ VolumeTemperatureAtOperatingPoint.msh / MaximumTemperature.txt / 报告
   ├─ alpsrunner\simulate\            # run bundle 镜像：<runId>\{console.log, run_summary.json, SHA256SUMS.txt, <netlist>.sp, <netlist>.sp.sim\}
   ├─ logs\thermal\、logs\alpsrunner\  # 模块日志
   └─ tasks\、.locks\                 # 任务状态与锁
```

工作点链路（2026-11-20 起，thermal 2.0.1）：extract 产基础网表 `ThermalCore.sp`（供厦大可视化）→ apply 加边界/热源产最终网表 `Result/thermal/apply/ThermalNetList.sp`（无 publishTo）→ alps 可选（读 apply 网表 --input；ALPS 三件缺位 → `QS-TL-SKIP-NOINPUT`，可选上游跳过不阻断；运行时经 SSH 远端 IC618 仿真，exit 0 后平台导入步骤落位 OP0 + 同目录 `import_receipt.json`，I7 三向新鲜度守卫改核 apply 绑定件 `thermal_apply_binding.json`）→ post 读标准位置 `Result/thermal/alps/thermal.op0`（无旧路径回退）+ apply 网表。独立通道：JSON-RPC `alps.importOp0` / CLI `alps-import-op0`（同一导入逻辑）。

---


### `dc_basic` 算例布局（按 DATA_LAYOUT v1.8 / docs_1.9）

（dataRoot 下；以 vendor 算例 `dev/cases/dc_resistance` 为例）

```text
case\
├─ Model\
│  ├─ model_dc.msh                # 直流网格（dim=1e-6；$GDS2GEOUnits dim 为唯一长度比例源）
│  ├─ mapping.json                # 几何→材料映射（schemaVersion 2：dimension/id/materialId/thickness）
│  └─ source_dc.json              # UI 写：source/return 的 surfaceId + voltageV
├─ Setting\
│  └─ set_dc.json                 # 3 求解容差（meshLengthScaleToM 为 UI 保留字段，EXE 不读）
├─ mdbms\
│  └─ materials.json              # 共享材料库（schemaVersion 2；EM/热/dc 同库同 ID）
└─ Result\
   ├─ dc_resistance\DCGeometryExtract\   # extract：DC_Base.sp（模型输出，求解不读）+ geometry.dcbin（缓存）+ RWGGeometryCoefficients.csv / RWGB2N.csv / geometry_report.json / stage_receipt.json
   ├─ dc_resistance\DCResistanceSolve\   # solve：RWGPortTriangles / RWG_LocalResistance / RWG_GlobalResistance.mtx / RWG_BranchCurrents / RWG_TriangleVoltages / RWG_TrianglePower.csv / solve_report.json / stage_receipt.json
   ├─ logs\dc_resistance\          # 模块日志（extract/solve）
   └─ tasks\、.locks\               # 任务状态与锁
```

重跑口径（dc_resistance）：改 `source_dc.json`（电源）或 `set_dc.json`（容差）→ **只重跑 solve**；改材料（materials.json 属性/ID）、厚度（mapping.json）或网格（model_dc.msh）→ **重跑 extract + solve**。判断依据同共享材料库口径：materialId 是否变化。
## 八、Qt 客户端骨架（可直接抄）

```cpp
// TaskLayerClient.h
class TaskLayerClient : public QObject {
    Q_OBJECT
public:
    void start(const QString& exePath) {
        m_proc.setProgram(exePath);
        m_proc.setArguments({"serve"});
        m_proc.setWorkingDirectory(QFileInfo(exePath).absolutePath());
        m_proc.setProcessChannelMode(QProcess::SeparateChannels);   // 必须
        connect(&m_proc, &QProcess::readyReadStandardOutput, this, &TaskLayerClient::onStdout);
        connect(&m_proc, &QProcess::readyReadStandardError,  this, &TaskLayerClient::onStderr);
        m_proc.start();
    }
    void stop() {
        send("shutdown");
        m_proc.waitForFinished(10000);
        if (m_proc.state() != QProcess::NotRunning) m_proc.kill();
    }

    int runTask(const QString& pipeline, const QString& dataRoot,
                const QJsonObject& inputs = {}) {
        return send("task.run", QJsonObject{{"pipeline", pipeline},
                                            {"dataRoot", dataRoot},
                                            {"inputs", inputs}});
    }
    int query(const QString& method, const QJsonObject& params = {}) {
        return send(method, params);
    }

signals:
    void response(int id, const QJsonValue& result);
    void error(int id, int code, const QString& message, const QJsonObject& data);
    void notified(const QString& method, const QJsonObject& params);

private:
    int send(const QString& method, const QJsonObject& params = {}) {
        const int id = ++m_nextId;
        m_proc.write(QJsonDocument(QJsonObject{{"jsonrpc","2.0"}, {"id",id},
                                               {"method",method}, {"params",params}})
                         .toJson(QJsonDocument::Compact) + '\n');
        return id;
    }
    void onStdout() {
        while (m_proc.canReadLine()) {
            const QJsonObject o = QJsonDocument::fromJson(m_proc.readLine()).object();
            if (o.contains("method")) {           // 通知
                emit notified(o["method"].toString(), o["params"].toObject());
            } else if (o.contains("error")) {     // 错误响应
                const QJsonObject e = o["error"].toObject();
                emit error(o["id"].toInt(), e["code"].toInt(),
                           e["message"].toString(), e["data"].toObject());
            } else {                              // 成功响应
                emit response(o["id"].toInt(), o["result"]);
            }
        }
    }
    void onStderr() { qWarning() << "[task_layer]" << m_proc.readAllStandardError(); }

    QProcess m_proc;
    int m_nextId = 0;
};
```

---

## 九、对接注意事项（容易踩的坑）

1. `dataRoot` 传绝对路径；路径里可以用 `/`，任务层会按平台转换分隔符。
2. 一条 `task.run` 只负责启动；完成判定看 `task.finished`，不要同步等待。
3. 同一进程不支持并发任务，UI 要么串行，要么为每个任务起一个 `task_layer.exe` 进程。
4. `task.stage.log` 频率高，UI 侧要做缓冲/限流，避免日志窗卡死主线程。
5. 退出前发 `shutdown`；直接杀进程后端程序可能残留。
6. 后端程序报的错是**中文文本 + 错误码**，UI 用错误码分支，文本只用于展示。
7. 进度只有"阶段级"：计算层没有百分比进度接口，任务层也不做假进度；详见"五（补充）"节。
8. 部署到中文目录没问题，但不要把 `config\` 改名或拆散。

---

## 十、联调自查

```powershell
# 1) 任务层自检（工作目录 = dist\）
.\task_layer.exe modules
.\task_layer.exe pipelines
# 2) 算例自检（用交付包自带 cases，或按"七"自建的算例目录）
.\task_layer.exe run --pipeline gds_full --data-root <包根>\cases\demo\DATA
```

`rpc_smoke.py` 走完 ping / modules.list / pipelines.list / inputs.validate /
task.run / task.finished / task.status / task.result 八项断言并打印 `RESULT: PASS`，
UI 侧可用它先确认部署没问题，再接自己的进程封装。
