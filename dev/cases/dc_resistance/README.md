# dc_resistance 2.0.1 / API 13 案例

本案例展示标称材料下的基础 DC 电阻提取与内部求解。网格 `Model/model_dc.msh` 的 `dim=1e-6`；材料电导率 387000 S/m，厚度由 `Model/mapping.json` 给出。电源 `Model/source_dc.json`：surface ID 2 为 1 V，ID 4 为 0 V。以上是案例数值，程序不写死。

这是完整的纯 DC 独立案例，依次运行两个 EXE。后续热到电流程只复用第一步的基础模型，不把本案例第二步的标称电流当作温度更新结果。

```powershell
$caseRoot = (Resolve-Path .).Path
$moduleDir = '<dc_resistance 安装目录>'
& "$moduleDir/DCGeometryExtract.exe" `
  --data-root $caseRoot --runtime-dir "$caseRoot/Result/logs/dc_resistance/extract" `
  --output-dir "$caseRoot/Result/dc_resistance/DCGeometryExtract" `
  --mesh "$caseRoot/Model/model_dc.msh" `
  --materials "$caseRoot/mdbms/materials.json" --mapping "$caseRoot/Model/mapping.json"
& "$moduleDir/DCResistanceSolve.exe" `
  --data-root $caseRoot --runtime-dir "$caseRoot/Result/logs/dc_resistance/solve" `
  --output-dir "$caseRoot/Result/dc_resistance/DCResistanceSolve" `
  --extract-dir "$caseRoot/Result/dc_resistance/DCGeometryExtract" `
  --mesh "$caseRoot/Model/model_dc.msh" --source "$caseRoot/Model/source_dc.json" `
  --settings "$caseRoot/Setting/set_dc.json"
```

第一步输出 `DC_Base.sp` 和 `geometry.dcbin`；第二步直接读取缓存求解，不读取 .sp。案例得到 8666 个电三角形、12734 条支路，1 V 下源电流约 0.0276237708843 A、总焦耳功率约 0.0276237708843 W。UI 从 `Result/dc_resistance/DCResistanceSolve/solve_report.json` 读取 `sourceCurrentA`、`returnCurrentA`、`totalJoulePowerW`，逐三角形坐标与功率从 `RWG_TrianglePower.csv` 读取。

`Setting/set_dc.json` 中只有三个数值校验容差参与求解。温度输入及材料温变属于独立热到电功能模块，不在此案例或 EXE 中。

案例的 `set_dc.json` 还保留 `meshLengthScaleToM=1e-6` 供 UI 保存；EXE 不读取此字段。实际尺寸比例只读取 `model_dc.msh` 的 `$GDS2GEOUnits dim`。

执行 `py -3.12 ../source/verify_case.py` 可验证基础 .sp 与内部电阻矩阵一致、无源的第一步、标称 DC 结果以及只改电压时复用基础缓存。
