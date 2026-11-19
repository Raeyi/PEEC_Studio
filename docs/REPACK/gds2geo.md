# gds2geo 模块重打包请求日志（REPACK/gds2geo）

> 本文件为长期滚动日志：每次重打包请求一轮，最新一轮在最上面。每轮固定三段：**问题清单 → 交付要求 → 回执**（E2E 结果 / 偏差 / 收口状态），回执写回即该轮关闭。
> 关联活契约：`DATA_LAYOUT.md`（v1.6）/ `MODULE_MANIFEST_SPEC.md`；包内模块当前版本：**1.4.0（GDS2GEO-1.4.0-20261119，2026-11-19 集成；apiVersion 5→6；5 EXE 全换（geo2msh 文件入口 / geoedit 两件 / mshcheck 0.26.0 / mshfix 1.14.0）+ 新增 backend/mdbms 共享材料库（平台 mdbms/ 区，非 5 EXE 清单内）；gmsh 4.11.1 含 gmsh-4.11.dll 在平台 tools/ 区不变）**。

## 第 5 轮（2026-11-19 平台反馈 → 2026-11-19 已收口）

状态：**已收口** —— 1.4.0 已接收并集成（平台 `feature/thermo-electro-coupled-pipeline-20261117` 分支，gds2geo/ 原地换版，未合 main）。

**问题清单（平台 2026-11-19 反馈，下一阶段热电/电热/电热耦合流水线前置）**：
- 材料按目录三元组（GEO+mapping+materials.json）管理，EM 与热侧各一份、ID 漂移风险 → 需**平台级共享材料库**（mdbms）+ `--materials-library`，EM/热共享同库同 ID；
- geo2msh 目录入口（`--input-dir`）需三元组 bundle、材料信息隐式耦合目录 → 需**显式文件接口**（`--geo`/`--mapping`/`--output-dir`）+ `--mesh-size` 覆盖（自动网格尺寸：wC/2→max、min=max/10）；
- geoedit 输入/输出三件（geo/json/matdb）→ 需**两件**（geo+mapping）；
- mshcheck/mshfix 能力更新（0.23.0→0.26.0 / 1.5.0 代→1.14.0）+ **4.1 混合网格 + Tet4** 支持 + exit 0-8；
- mdbms 材料 CRUD 工具（常数/多项式/指数模型、XYZ 各向异性热导、温度拟合）。

**交付要求（2026-11-19）**：
1. `--materials-library` 共享材料库接口（EM/热共享同库同 ID，仅发布 GEO+mapping）；
2. geo2msh 改文件接口 + `--mesh-size` 覆盖；
3. geoedit 输入/输出两件 + 批量编辑；
4. mshcheck/mshfix 升级 + 4.1 混合 + Tet4 + exit 0-8；
5. mdbms 后端工具（材料 CRUD / fit）+ 种子材料库；
6. manifest apiVersion 5→6 + 5 EXE SHA256 识别。

**回执（2026-11-19，已收口）**：
- **1.4.0 交付接收（GDS2GEO-1.4.0-20261119，内层根）**：manifest version=1.4.0 / apiVersion=5→**6**；SHA256SUMS 86/86 通过；5 EXE + manifest 全对包内 verifiedBinarySha256 一致；`backend/mdbms`（mdbms.exe + 种子材料库 6 件 + archive.json）随附，**不在 5 EXE 清单内**（平台级共享资产）。
- **7 类验收全绿（平台独立复跑）**：C1 材料接口与共享库（EM/热共享同库同 ID，常数/多项式/指数 + XYZ 各向异性热导 + mdbms fit r²=0.99999；query 跳过 archivedIds）/ C2 GEO 单位格式（dim 变量、精确十进制坐标、边全 Curve(n)={a,b}、无 Physical 声明）/ C3 薄金属与过孔（HEATER 0.1µm 压缩为 2D 面、mapping 保留原始厚度）/ C4 自动网格尺寸（wC/2→max、--mesh-size 覆盖 source=CLI）/ C5 文件接口（单 EM / 单热 / --target both，新旧网格 SHA-256 字节一致）/ C6 geoedit 批量编辑（四切批处理、materialId 继承、网格计数与供应商逐项一致）/ C7 MSH 检测与修复（mshcheck 0.26.0 --check all、mshfix 1.14.0 11 验证门 + 4.1 混合 + Tet4）。
- **平台集成（`feature/thermo-electro-coupled-pipeline-20261117`，原地换版，未合 main）**：gds2geo/ 原地换 8 件（5 EXE + manifest + README + ERROR_CODES，SHA256 对账全过）；新建 **mdbms/** 平台共享材料库（mdbms.exe + materials.json 种子 6 件（Copper 常数/多项式/指数 + HEATER + SiO2 + ZirconiumNitride，id 1-6；id 3 Copper 指数已归档）+ archive.json）；modules.json 路由表**零改动**（gmsh env + pathPrepend 已在 1.3.0_fix hotfix 就位）；**task_layer 源码零改动**（override token / params 注入 / pathPrepend / env 均为既有机制，纯配置改动）；pipelines.json 阶段库契约适配 1.4.0（geo 阶段库 params 注入 --materials-library / mesh requires 加 mapping / geoedit 两件 / em_msh 不再产 matdb.model / mshfix 4.1 混合 + Tet4 约束解除 + exit 0-8）；p2 13 机制断言 PASS + 3 预期物化等价 FAIL（v1 内联基线早于历次契约变更）。
- **既有流水线已知影响**：`Model/matdb.json`（旧 em_msh matdb.model → schemaVersion 3）**不再产出** —— 旧 thermal 1.0.9 EXE 硬消费该件，thermal_basic 链将断输入；待新求解器 EXE（热电/电热/电热耦合，消费共享库 + mapping）重建热链（用户确认：新 EXE 后出，alps 复用）。
- **集成前置条件（vendor 声明，平台记录）**：① 宿主每次计算快照所用库（SHA-256）并无损传递 uint64 材号；② mshfix/geoedit 子进程 PATH 前置 tools/gmsh（DLL 加载器要求）+ GDS2GEO_GMSH_* 环境变量；③ 库预检：缺失/不存在/只读 → 宿主拒绝（sharedMaterialHostPreflight）。
- **供应商侧已知项（非阻塞）**：初始 ctest 13 失败（NTFS 链接/共享/进程锁）原生重跑修复 12 项；geoedit_cli 遗留（历史注释夹具，与本验收无关）；包根嵌套一层（交付目录内还有同名目录，集成安装指向内层根）。
- **本轮收口**。

## 第 4 轮（2026-11-16 平台反馈 → 2026-11-16 已收口）

状态：**已收口** —— 1.3.0_fix 已接收并集成（平台 `hotfix/gds2geo-geoedit-20261116` 分支，v2.5.1_hotfix 开发验证包已切，待 UI 侧验证后合入 main）。

**问题清单（平台 2026-11-16 反馈）**：
- 1.3.0 的 `cli.executables` 已列 geoedit / mshcheck / mshfix（三辅助 EXE），但 manifest 仅声明 4 个主阶段（em_geo / thermal_geo / em_msh / thermal_msh）→ **任务层无法识别三个辅助能力，前端无从经流水线/stage 驱动**（平台交付说明 v2.5.0_rc §十.7 当时记为「不接入平台流水线、UI 后续再增」= 本轮回补缺口）。

**交付要求（2026-11-16）**：
1. 三辅助 EXE 能力在 manifest 声明为标准 `stages[]`（geoedit / mshcheck / mshfix plan / mshfix heal / mshfix verify 五阶段），每阶段带完整 argsTemplate / allowedArgs / exitCodes / errorContract 与内部工件依赖；
2. 补逐阶段输入清单、触发边界与验收策略（宿主预检 / 输出父目录预建 / detector 绑定 / 验收门）；
3. EXE 字节可保持不变，以批次 + manifest + SHA（SHA256SUMS）识别本修订。

**回执（2026-11-16，已收口）**：
- **1.3.0_fix 交付接收（GDS2GEO-1.3.0_fix-20261116_完整交付）**：manifest version=1.3.0_fix / manifestVersion=1 / apiVersion=5（不变）；`stages[]` 4 → **9**（新增 geoedit / mshcheck / mshfix_plan / mshfix_heal / mshfix_verify，各含完整 argsTemplate / allowedArgs / exitCodes / errorContract(none) / consumesInternal / producesInternal + `optional:true`）；`capabilities.stageInvocation`（selection / inputPolicy / requiredInputs / repairSequence / hostPreparation / acceptance / compatibility）；5 EXE + gmsh-4.11.dll **原字节保持**（平台 SHA256 对账：5 EXE + manifest + DLL 全与 SHA256SUMS 一致，manifest = validation/module.manifest.json `915779c4…d14`）；两份原案例 ZIP + third-party ZIP 原字节随附；validation/ 20 项运行时验证全绿（summary.json / stage-contract-regression.json / original-missing-stages-regression.json / mutation-check.json / 20 条 runtime 日志 + repair-example 四件回执）。
- **平台集成（`hotfix/gds2geo-geoedit-20261116`，基线 main @ 023888e，未合 main）**：modules.json +5 路由（各带 `GDS2GEO_GMSH_EXECUTABLE` env + 新增声明式 `pathPrepend {MODULE_ROOT}/tools/gmsh`——mshfix.exe 直接 PE 依赖 gmsh-4.11.dll，env 只选 exe、不能解决 DLL 加载）；pipelines.json 阶段库 +5（全 `optional` + `requires`，与 manifest requiredInputs 逐件一致）+ 按需流水线 **gds_geoedit**（1 阶段）/ **gds_repair**（四阶段严格串行）；task_layer.exe 重建（pathPrepend PATH 前置 + stage 输出父目录宿主预建，1,120,622 → 1,124,143 B）；p2 复测 13 PASS + 3 个已记录预期 FAIL（A/B v2.5.1 基线同 FAIL → 内置流水线物化不变）；v2.5.1_hotfix 包（49 条目，39 件与 v2.5.1 逐字节一致、10 件变化）交付 UI 验证。
- **能力边界（vendor 声明，平台记录）**：mshfix 仍拒绝含 `$GDS2GEOUnits`/Tet4 的源 MSH（勿将普通带 dim 的 GEO2MSH 产出直接串入修复、勿剥离单位/体单元绕过校验）；mshcheck 仅检查 Tri3 表面（检测成功 ≠ 体网格/求解器验收）；原 4 主阶段 CLI / 产物路径 / 6 executionProfiles / 2 nativeBothCalls 不变；`requiredInputs` 为宿主预检参考（非新 task_layer schema）——平台按选中分支实施预检，未将辅助文件变为原六 profiles 统一前提。
- **本轮收口**。

## 第 3 轮（2026-11-09 请求 → 2026-11-12 已收口）

状态：**已收口** —— 1.3.0 已交付并集成（平台 6 腿复测全绿 + r2 全维网格全流 E2E 通过）。V1.2 r2（GDS2GEO-V1.2-20261107-r2）2026-11-09 集成，1.3.0（GDS2GEO-1.3.0-20261112，apiVersion 5）2026-11-12 落位（分支 `feature/vendor-r3-20261112`，未合 main）。

**问题清单（平台 2026-11-09 API-4 探针发现）**：
- r2 em MSH（Delivery API 4）保留全部原生 CAD 实体（dimensions 0–3，含 Line2），而 compact_em v1.3 的标准 MATDB/source 输入契约**拒绝激励线元素**（QS-FMT-MSH-INVALID "Standard MATDB/source_em.json input must not contain excitation line elements"）；网格文件本身解析正常（608 点 / 1277 元素 / 2 材料 + vacuum id 4 全部解析成功，端口 triangleIds 有效）。平台 r2 manifest 的 executionProfiles **无线元素排除选项**，vendor 程序无相应开关 ⇒ **GDS→PEEC 生成网格全流目前阻塞**（预烘焙网格算例不受影响，红线算例字节一致 PASS）。
- r2 MSH 为 vendor 多行记录方言（manifest 自述 "Gmsh 4.1 ASCII"），两求解器（compact_em v1.3 / thermal 1.0.7）均可正常解析，非格式不兼容；thermal 解析 r2 热网格正常（mesh loaded: 8095 nodes），失败源于旧算例 boundary_thermal.json 的 surface_ids 绑定旧网格编号（算例制备绑定问题，非求解器缺陷）。

**交付要求**：
1. （阻塞项）二选一：a) r2 MSH 提供**无线元素导出选项**（如 `--no-1d` / profile 开关）；b) r2 README/manifest 明确消费端适配方法（如何区分 CAD Line2 与激励线、以何实体为端口定义）。r2 manifest capabilities.mesh 已声明 "do not treat CAD Line2 as ports"，消费端适配口径需 vendor 确认。
2. 案例包 `gds2geo_cases_20261107.zip`（r2 manifest externalCasePackage 声明）随下一轮交付；`validation/` 目录交付（r2 与 V1.2 1106 轮均缺）。

**回执（2026-11-12，已收口）**：
- 平台侧执行阻塞已排除（2026-11-12）：此前 vendor 主 EXE 无法创建 `.locks`（拒绝访问，工作区内/外均现）。根因 = 原交付映像的文件对象安全描述符物化了 DSH 工作区写入 ACE（`S-1-4-805033334-89673629`，继承自工作区根 standing grant），且该 SD 内核级不可就地修改；2026-11-12 以同字节新文件对象原位替换 6 个带标记 vendor 映像（SHA256 逐一对齐、git 零 diff，vendor 包字节未动），全部恢复写入（`.locks` 创建成功）。1.3.0 新映像不携带该 SD，问题不再适用。
- v1.3 时代复测（2026-11-12 上午，1.3.0 落位前）：compact_em 标准输入 × r2 生成网格，输入四件与 11-09 探针 SHA256 逐字节一致；EXE 正常启动、`.locks` 创建成功、网格解析正常（608 点 / 1277 元素 / 2 材料 / vacuum id 4），复现 11-09 同一结论 `QS-FMT-MSH-INVALID`（exit 1）⇒ 当时交付要求 1（阻塞项）仍待 vendor 二选一交付；红线回归（pswitch / baseline / p1 21/21 / p3 / gate）全 GREEN，p2 维持 2 个已知预期 FAIL。
- **1.3.0 交付接收（2026-11-12 落位：GDS2GEO-1.3.0-20261112.zip + GDS2GEO-1.3.0-third-party.zip（tools/gmsh，含 gmsh-4.11.dll 85,817,348 B）+ gds2geo_cases_20261107.zip / gds2geo_cases_20261112.zip + SHA256SUMS.txt + validation/ 目录 + 给UI负责人的交付说明.md）**：manifest version 1.3.0 / **apiVersion 4→5**，`platformIntegrationTested:false`；**交付要求 2 满足**（案例包交付、externalCasePackage 更新为 gds2geo_cases_20261112.zip；validation/ 含 summary.json / package-verification.json / case-zip-verification.json 等回执）；**交付要求 1（阻塞项）按选项 b（消费端适配）vendor 声明侧收口**：manifest capabilities.mesh consumerRequirement 明示 “CAD Line2 is geometry, not an excitation/port definition”，与 compact_em v1.4 README “Point1/Line2 仅作几何元数据” 联动，口径由 compact_em vendor 单方确认，无双 vendor 互等（联动 REPACK/compact_em.md 第 2 轮收口说明）。
- **1.3.0 平台集成复测（2026-11-12，6 腿全绿；分支 `feature/vendor-r3-20261112`，基线 ae88dc0，未合 main）**：baseline ✓（gds_full r2 四阶段严格串行 em_geo→thermal_geo→em_msh→thermal_msh 全 exit 0，publisher 落位 Model/model_em.msh 66,834 B + matdb.json 878 B；thermal 基线 344.1037 K）、gate 22/22、p1 21/21、p3 ✓、pswitch ✓、p2 ✓1（恰为 3 个已记录预期物化 FAIL：gds_full / thermal_basic / peec_basic —— v1.4/1.3.0 二进制与契约变化导致与 cc24e18 基线字节差异，属预期）。
- 契约变化：**errorContract=none**（失败不输出结构化 stderr JSON，平台固定 `QS-TL-MOD-EXEC` + 退出码 0/2/5/6；task_layer/ERROR_CODES.md §3.2 已同步）；锁机制改为 **Windows 命名互斥量（不产生锁文件）** —— `.locks` SD 标记问题不再适用；gmsh 4.11.1 需精确匹配，`GDS2GEO_GMSH_EXECUTABLE` 仅选 exe（平台经 modules.json env 注入），**宿主启动前须将 `tools/gmsh/` 绝对目录前置到子进程 PATH**（gmsh-4.11.dll 加载）；新增辅助工具 geoedit / mshcheck（0.23.0）/ mshfix（1.5.0）仅以辅助命令暴露、不接入平台流水线（mshfix exit 3 = $GDS2GEOUnits / Tet4 不支持，与网格契约一致）。
- 树内适配：modules.json gds2geo 4 阶段 env 指向 tools/gmsh/gmsh.exe 并配置 PATH 前置；案例包 gds2geo_cases_20261112.zip 已接收，平台侧归档 dev/cases/gds2geo/ 待办（仅影响 dev_case 回归自测，不阻塞主包）。
- **收口说明**：交付要求 1/2 均满足（1 = vendor 声明 + 平台 r2 全维网格全流 E2E 通过 —— 红线 standard 算例即 r2 全维网格算例，详见 compact_em.md 第 2 轮收口说明；2 = 案例包 + validation/ 交付）；平台 6 腿复测全绿，本复测证据即 `platformIntegrationTested` 收口证据（1.3.0 manifest 自报 false，平台侧不改动 vendor 文件）。**本轮收口**。
---

## 第 2 轮（2026-11-06 gmsh 共享化 → 已收口）

状态：**已收口** —— gmsh 4.11.1（86 MB）由 gds2geo 包内移出至平台共享工具区
`{MODULE_ROOT}/tools/gmsh/gmsh.exe`（git mv，单一事实源），后续模块（emopt 等）经同一 tools/ 区
取用各自声明的 gmsh 工件（emopt 计划为 `gmsh-4.8.dll` + `EMOPT_GMSH_LIBRARY`，见
`docs/plans/EMOPT_INTEGRATION_20261104.md`）。gds2geo 主程序**零代码变更**：manifest 既有解析链
（同目录遗留兜底 → `GDS2GEO_GMSH_EXECUTABLE` → `PATH`）+ modules.json 路由表 4 阶段 env 注入值
改为 `{MODULE_ROOT}/tools/gmsh/gmsh.exe`（纯配置，task_layer 无需重编译）。

### 问题清单（2026-11-06）

- gmsh.exe 所有权属 gds2geo 模块包，但后续多个模块（emopt 等）都要调用 gmsh；
  工具二进制应平台所有（D7 单一所有者），不寄生在任一 vendor 包内。

### 交付要求（2026-11-06）

- gmsh.exe 移至部署根 `tools/gmsh/`（平台所有，与模块包平级）；
- gds2geo manifest 值级变更 **V1.2**：`externalDependencies.gmsh.bundled: false`、
  `deliveryFiles` 8 → 7（去 `gmsh.exe`）、`configuration` 注明平台注入为默认路径
  （解析链顺序与代码行为不变：同目录遗留优先 → env → PATH）；
- modules.json 路由表 gds2geo 4 阶段（source/prepared/em/thermal）`GDS2GEO_GMSH_EXECUTABLE`
  指向 tools/ 区；包 README 同步（七文件布局 + tools/ 说明 + PowerShell 参考改 tools/ 路径）。

### 回执（2026-11-06）

- 基线验证：`baseline_e2e`（gds_full 四阶段 + thermal）按变更重跑，14 工件 vs final3 零差异、
  thermal 数值不变（同一 gmsh 二进制经 env 解析，行为等价）；
- 无偏差：manifest 契约 schema 未动（仅本包值级变更）；四主 EXE 未动；
  回退兼容——旧部署包内仍有 gmsh.exe 时同目录优先规则照旧生效。

状态：**已收口** —— V1.1 已集成：四个主 EXE + gmsh 与 1102 版逐字节一致（本版为文档/打包修正：manifest version=V1.1、gmsh bundled=true、退出码契约 0/2/5/6）；gds_full 四阶段必需 / 仅 CSV / 命名互斥量（无锁文件）已验证；E2E gds_full 约 1.9s done（heater_strip 模型）。

### 请求正文（2026-11-02）

- 模块包重打包为四件套齐备（8 文件：4 EXE + gmsh + manifest + README + ERROR_CODES）；
- README 引用的案例包 gds2geo_cases_20261102.zip 需随交付（当时未交付）。

## 未决项（非重打包）

- **案例包 gds2geo_cases_20261102.zip（V1.2 1102 轮 README 引用）**：由 1.3.0 交付的 gds2geo_cases_20261107.zip / gds2geo_cases_20261112.zip 取代（2026-11-12 交付树内）；平台侧归档 dev/cases/gds2geo/ 待办，不阻塞 UI 发布。
- **r2 案例包 gds2geo_cases_20261107.zip 已交付**（随 1.3.0，2026-11-12；1.3.0 manifest externalCasePackage 已更新为 gds2geo_cases_20261112.zip）；**validation/ 目录已交付**（summary.json / package-verification.json / case-zip-verification.json 等，1.3.0 交付树内）—— 第 3 轮交付要求 2 收口。
