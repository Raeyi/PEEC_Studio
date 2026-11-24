# dc_resistance 2.0.3 / API 14

基础直流表面 RWG/PEEC 电阻模块，两个 EXE。纯 DC 独立运行依次执行 extract、solve；只使用材料库标称电导率，不消费温度和传感器公式。

| 阶段 | 输入 | 输出 |
| --- | --- | --- |
| `DCGeometryExtract.exe` | `Result/gds2geo/em_msh/model_em.msh`、`mdbms/materials.json`、`Result/gds2geo/em_geo/model_em_mapping.json` | `Result/dc_resistance/DCGeometryExtract/DC_Base.sp`、`geometry.dcbin`、`RWGGeometryCoefficients.csv`、`RWGB2N.csv`、`geometry_report.json`、`stage_receipt.json` |
| `DCResistanceSolve.exe` | 几何缓存、`Model/source_dc.json`、`Setting/set_dc.json` | `Result/dc_resistance/DCResistanceSolve/RWGPortTriangles.csv`、`RWG_LocalResistance.csv`、`RWG_GlobalResistance.mtx`、`RWG_BranchCurrents.csv`、`RWG_TriangleVoltages.csv`、`RWG_TrianglePower.csv`、`solve_report.json`、`stage_receipt.json` |

`--materials` 可显式传入工程 `dataRoot` 外的共享库绝对路径；相对路径仍须位于当前工程内。DC 仅检查当前 EM 网格中导电面实际引用的材料 ID：这些材料须有单位 `S/m`、常数且为正的电导率。共享库中未引用的多项式材料、零电导率介质及其他材料不会使提取失败。

## UI 交互与文件归属

1. **准备与提取：** 正常 GDS 流程由 gds2geo 生成 `Result/gds2geo/em_msh/model_em.msh` 和 `Result/gds2geo/em_geo/model_em_mapping.json`，DC extract 从这两个路径直读；UI 也可在无 GDS 流程时导入符合相同契约的网格与映射。UI 提供共享材料库，按 manifest 的 extract 阶段参数运行 `DCGeometryExtract.exe`。此阶段不需要用户选电源。完成后核对 `stage_receipt.json`，通过 produced artifact `dc/base.netlist` 取得 `DC_Base.sp` 路径。
2. **查看基础电阻模型：** UI 可显示“查看基础电阻模型”按钮，将上述 `.sp` 文件交给厦大可视化软件打开。网表中的 `N1…Nn` 为电三角形中心节点，`R` 与 `H` 元件共同表示 RWG 电阻耦合；`.sp` 不含空间坐标。若可视化软件需要空间位置，UI 同时提供 `RWGGeometryCoefficients.csv` 或原电网格。对接前须确认该软件接受 `H` 受控源及其启动参数，不能把网表当成只有独立电阻的文件。
3. **选择 DC 激励：** UI 在网格视图中让用户分别选源面和回流面，输入各自电压；也可导入已有 `source_dc.json`。UI 写入 `Model/source_dc.json`，结构见下例。两个 `surfaceId` 必须是网格中不同的面 ID，且当前 EXE 要求源电压大于回流电压。案例的 2/4、1 V/0 V 不应作为其他工程的默认选择。
4. **求解设置：** UI 自动提供 `Setting/set_dc.json`，普通界面不必要求用户填写三个容差；若开放高级数值设置，可编辑 `solverRelativeTolerance`、`currentBalanceTolerance`、`powerBalanceTolerance`，均须为正数，案例默认均为 `1e-7`。这些阈值是本程序的残差、电流守恒和功率守恒自检，不是材料或电源参数。`meshLengthScaleToM` 仅作保留/显示，程序只使用 MSH 中的 `dim` 做尺寸换算。
5. **运行与显示：** UI 按 manifest 的 solve 阶段参数运行 `DCResistanceSolve.exe`。源面、电压或容差变化时只需重跑 solve；网格、材料或厚度变化时须先重跑 extract。成功后从 `solve_report.json` 读取 `sourceCurrentA`、`returnCurrentA`、`totalJoulePowerW`，从 `RWG_TrianglePower.csv` 读取逐三角形坐标及功率。

`source_dc.json` 示例：

```json
{
  "schemaVersion": 1,
  "source": {"surfaceId": 2, "voltageV": 1.0},
  "return": {"surfaceId": 4, "voltageV": 0.0}
}
```

`DC_Base.sp` 是标称材料下无激励、无分析命令的基础电阻网络。电三角形中心为节点，RWG 共享边为支路；零伏电流检测源、普通电阻和标准 SPICE H 受控源共同保留全局电阻矩阵的对角与非对角项。该网表是模型输出，内部求解不读网表。网表在实际电路求解器中的运行兼容性尚须由集成方验证。

材料库 conductivity 单位 S/m；长度比例只取网格的 `$GDS2GEOUnits dim`，坐标和 `mapping.json` 中的厚度均乘此值换算为米，基础方块电阻为 `1/(sigma*thickness)`。`set_dc.json` 中的 `meshLengthScaleToM` 仅为 UI 保留字段，EXE 不读取它，也不使用它覆盖 MSH 的 dim。三个求解容差 `solverRelativeTolerance`、`currentBalanceTolerance`、`powerBalanceTolerance` 均为正数，不含温度。源文件由 UI 写入 source/return 的 `surfaceId` 和 `voltageV`。提取不读电源；仅电源或容差变化只需重跑 solve。材料、厚度或网格变化须重跑 extract 和 solve。

网格解析接受 Gmsh 4.1 ASCII 的 Point1、Line2、Tri3、Tet4 元素记录，可跨行；只对 Tri3 生成 DC RWG 面模型。输入仍须带 `$GDS2GEOUnits dim`。当前离线案例使用原电学网格按正式路径摆放，验证文件契约与程序运行；它不证明某个具体 gds2geo EM 输出与 DC 导电面映射已经联调通过。

`solve_report.json` 暴露 `sourceCurrentA`、`returnCurrentA`、`totalJoulePowerW`；`RWG_TrianglePower.csv` 提供每个电中心坐标和功率。本模块不生成更新后的 .sp、总等效电阻或 .va。全部文件路径由 manifest 参数提供，用户案例与构建命令见独立 case/README.md。

热到电功能后续只需复用 extract 的基础缓存和 .sp 作为起点，再由独立模块更新材料。当前 solve 仅计算基础缓存下的纯 DC 结果；更新后模型接入同一求解能力的接口属于后续热到电集成，不在本包内。
