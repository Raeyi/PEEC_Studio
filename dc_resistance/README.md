# dc_resistance 2.0.1 / API 13

基础直流表面 RWG/PEEC 电阻模块，两个 EXE。纯 DC 独立运行依次执行 extract、solve；只使用材料库标称电导率，不消费温度和传感器公式。

| 阶段 | 输入 | 输出 |
| --- | --- | --- |
| `DCGeometryExtract.exe` | `Model/model_dc.msh`、`mdbms/materials.json`、`Model/mapping.json` | `Result/dc_resistance/DCGeometryExtract/DC_Base.sp`、`geometry.dcbin`、`RWGGeometryCoefficients.csv`、`RWGB2N.csv`、`geometry_report.json`、`stage_receipt.json` |
| `DCResistanceSolve.exe` | 几何缓存、`Model/source_dc.json`、`Setting/set_dc.json` | `Result/dc_resistance/DCResistanceSolve/RWGPortTriangles.csv`、`RWG_LocalResistance.csv`、`RWG_GlobalResistance.mtx`、`RWG_BranchCurrents.csv`、`RWG_TriangleVoltages.csv`、`RWG_TrianglePower.csv`、`solve_report.json`、`stage_receipt.json` |

`DC_Base.sp` 是标称材料下无激励、无分析命令的基础电阻网络。电三角形中心为节点，RWG 共享边为支路；零伏电流检测源、普通电阻和标准 SPICE H 受控源共同保留全局电阻矩阵的对角与非对角项。该网表是模型输出，内部求解不读网表。网表在实际电路求解器中的运行兼容性尚须由集成方验证。

材料库 conductivity 单位 S/m；长度比例只取网格的 `$GDS2GEOUnits dim`，坐标和 `mapping.json` 中的厚度均乘此值换算为米，基础方块电阻为 `1/(sigma*thickness)`。`set_dc.json` 中的 `meshLengthScaleToM` 仅为 UI 保留字段，EXE 不读取它，也不使用它覆盖 MSH 的 dim。三个求解容差 `solverRelativeTolerance`、`currentBalanceTolerance`、`powerBalanceTolerance` 均为正数，不含温度。源文件由 UI 写入 source/return 的 `surfaceId` 和 `voltageV`。提取不读电源；仅电源或容差变化只需重跑 solve。材料、厚度或网格变化须重跑 extract 和 solve。

`solve_report.json` 暴露 `sourceCurrentA`、`returnCurrentA`、`totalJoulePowerW`；`RWG_TrianglePower.csv` 提供每个电中心坐标和功率。本模块不生成更新后的 .sp、总等效电阻或 .va。全部文件路径由 manifest 参数提供，用户案例与构建命令见独立 case/README.md。

热到电功能后续只需复用 extract 的基础缓存和 .sp 作为起点，再由独立模块更新材料。当前 solve 仅计算基础缓存下的纯 DC 结果；更新后模型接入同一求解能力的接口属于后续热到电集成，不在本包内。
