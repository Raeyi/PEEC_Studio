# dc_resistance 模块重打包请求日志（REPACK/dc_resistance）

> 本文件为长期滚动日志：每次重打包请求一轮，最新一轮在最上面。每轮固定三段：**问题清单 → 交付要求 → 回执**（E2E 结果 / 偏差 / 收口状态），回执写回即该轮关闭。
> 关联活契约：`DATA_LAYOUT.md`（v1.8）/ `MODULE_MANIFEST_SPEC.md`（v1.4）；包内模块当前版本：**2.0.1（2026.11.20，apiVersion 13，docs_1.9 契约）**。dc_resistance 为直流电阻独立模块（标称材料下的基础电阻提取与内部求解），与 EM/热链路无运行时耦合（热到电为后续独立集成）。

## 第 2 轮（2026-11-24，dc_resistance 2.0.2 / apiVersion 14 重发，设计 B：dc 直读 gds2geo EM 链产物 + 平台侧覆写 manifest）

状态：**平台侧覆写已就位（2026-11-24）** —— 2.0.2（apiVersion 14，revisionId docs1.9-dc-gds-em-mesh-20261123）已收到并替换入 repo。vendor 改了 --mapping ref（user/dc.mapping → gds2geo/mapping.em），但 --mesh（extract+solve）和 --materials（extract）三处 ref 漏改（仍指 user/dc.mesh / user/dc.materials）。平台侧直接在 repo 的 dc_resistance/module.manifest.json 覆写这三处 ref（user/dc.mesh → gds2geo/mesh.em、user/dc.materials → mdbms/materials.json），delivery-acceptance.json 的 manifest SHA 同步更新（110e2852… → 34e01041…，7768 → 7789 B），并加 platformOverride 标注。**vendor 下一版重发时改回原版 manifest，平台撤覆写。**

### 问题清单（vendor 2.0.2 漏改三处 ref）

1. extract --mesh：{artifact:user/dc.mesh} → 应改 {artifact:gds2geo/mesh.em}（吃 gds2geo EM 网格，算例包已放 Result/gds2geo/em_msh/model_em.msh）。
2. extract --materials：{artifact:user/dc.materials} → 应改共享库 mdbms/materials.json（sv2，EM/热/dc 同库同 ID）。
3. solve --mesh：{artifact:user/dc.mesh} → 应改 {artifact:gds2geo/mesh.em}。
4. --mapping 已改对：{artifact:user/dc.mapping} → {artifact:gds2geo/mapping.em}（不用动）。
5. --source / --settings 不用改：{artifact:dc/source.def}（dc 自有件）+ {artifact:user/dc.settings}（用户求解设置，该是 user 件）。

### 交付要求（vendor 下一版）

1. manifest 的三处 ref 改齐（extract --mesh + --materials，solve --mesh）。
2. artifacts.consumed 段 + dependsOn.artifacts 段同步改（user/dc.mesh → gds2geo/mesh.em、user/dc.materials → mdbms/materials.json）。
3. EXE 零改动（DCGeometryExtract.exe / DCResistanceSolve.exe 的 --mesh / --mapping / --materials 参数行为不变）。
4. delivery-acceptance.json 的 manifest SHA 同步更新。

### 回执（平台侧覆写）

- ref 覆写：repo 的 dc_resistance/module.manifest.json 已改三处 ref（user/dc.mesh → gds2geo/mesh.em ×3、user/dc.materials → mdbms/materials.json ×2），JSON 有效。
- SHA 同步：delivery-acceptance.json 的 manifest SHA 110e2852… → 34e01041…（7768 → 7789 B），加 platformOverride 标注。
- DATA_LAYOUT.md 同步：Model/ 删 model_dc.msh + mapping.json，source_dc.json 注明 dc 2.0.2 起直读 gds2geo EM 链产物；§十 补 v1.8 修订 2 条目。
- 偏差：manifest 的三处 ref 是平台侧覆写（vendor 原版仍指 user 件），vendor 下一版改齐后撤覆写。
- 收口状态：平台侧覆写已就位（2026-11-24），dc 2.0.2 可用；vendor 下一版重发时改回原版 manifest，平台撤覆写、用 vendor 原版。

## 第 1 轮（2026-11-23，dc_resistance 2.0.1 首集成 → 已集成收口，重切 v2.6.0_rc 候选待测）

状态：**已收口（2026-11-23 平台侧集成）** —— 2.0.1（apiVersion 13，docs_1.9）已收到并集成。本轮是 dc_resistance 首集成：2 EXE（DCGeometryExtract / DCResistanceSolve）两段 extract→solve，直读 `Model/model_dc.msh` + 共享库 `mdbms/materials.json`（sv2）+ `Model/mapping.json`（sv2），产 `Result/dc_resistance/{DCGeometryExtract,DCResistanceSolve}/`，无 publisher 落位 `Model/`。delivery-acceptance.json SHA256 逐件 **5/5 MATCH**（DCGeometryExtract.exe / DCResistanceSolve.exe / module.manifest.json / README.md / ERROR_CODES.md）。vendor 算例已跑（8666 电三角形 / 12734 支路，1 V 下源电流 ≈0.0276237708843 A、总焦耳功率同值）。

### 问题清单（首集成，平台侧定义）

1. **首集成入库**：模块 5 件入 `dc_resistance/`（2 EXE + manifest + README + ERROR_CODES），模块清单加 `dc_resistance` 路由（provider=dc_resistance，stage=extract/solve，searchDirs={MODULE_ROOT}/dc_resistance）。
2. **docs_1.9 直读契约**：extract 直读 `Model/model_dc.msh` + 共享库 `mdbms/materials.json`（sv2，与 EM/热同库同 ID）+ `Model/mapping.json`（sv2，几何→材料/厚度映射）；solve 读 extract 几何缓存 + `Model/source_dc.json` + `Setting/set_dc.json`。两段产出落 `Result/dc_resistance/{DCGeometryExtract,DCResistanceSolve}/`，**无 publisher 落位 `Model/`**。
3. **DC_Base.sp 归属**：`DC_Base.sp` 是**模型输出**（标称电导率下的基础电阻网表），**内部求解不读**它——只作起点/集成方参考；网表与真实电路求解器的兼容性由集成方验证。
4. **meshLengthScaleToM 口径**：`Setting/set_dc.json.meshLengthScaleToM` 为 **UI 保留字段，EXE 不读**（长度比例只取 MSH 的 `$GDS2GEOUnits dim`）；UI 写此字段仅作文档/后续用途。
5. **重跑口径**：改 `source_dc.json`（电源）或 `set_dc.json`（容差）→ 只重跑 solve；改材料（materials.json 属性/ID）、厚度（mapping.json）或网格（model_dc.msh）→ 重跑 extract+solve。判断依据同共享材料库口径：materialId 是否变化。

### 交付要求（平台侧）

1. 模块 5 件入 `dc_resistance/`（SHA 须匹配 delivery-acceptance.json）。
2. `dc_basic` 流水线（extract→solve）入 pipelines.json；`dc.extract`/`dc.solve` 路由入 modules.json。
3. 模板 `templates/Model/source_dc.json`（surfaceId+voltageV）+ `Setting/set_dc.json`（3 容差 + meshLengthScaleToM UI 保留）。
4. 算例 `dev/cases/dc_resistance/`（vendor 算例，含已跑输出件）。
5. UI_API.md 加 dc_basic 流水线行 + 算例布局节；DELIVERY_PACKAGE_SPEC.md 白名单 +7 件（5 模块 + 2 模板），53→60 条目，定版 v2.6.0。

### 回执（E2E / 偏差 / 收口）

- **SHA 逐件 5/5 MATCH**：DCGeometryExtract.exe 440832 B / DCResistanceSolve.exe 74702336 B / module.manifest.json 7310 B / README.md 2500 B / ERROR_CODES.md 561 B，SHA256 全匹配 delivery-acceptance.json。
- **docs_1.9 对齐**：manifest apiVersion 13、revisionId `docs1.9-dc-base-netlist-20261123`、releaseBatch 2026-11-23；直读直出，无 publisher 落位 `Model/`。
- **算例已跑**：vendor 算例 `dev/cases/dc_resistance/` 含 extract + solve 全链输出件（DC_Base.sp / geometry.dcbin / 几何系数 + solve_report.json / 支路电流 / 节点电压 / 三角形功率 / 全局电阻），8666 电三角形 / 12734 支路。
- **偏差**：无。
- **收口状态**：已收口（2026-11-23）。模块件入库、流水线、路由、模板、算例、UI_API.md、规范白名单（60 条目）全部就位；**重切 v2.6.0_rc 候选版（同版 zip 同名覆盖，白名单 53→60），待 UI 测试通过后方定版 v2.6.0**。
