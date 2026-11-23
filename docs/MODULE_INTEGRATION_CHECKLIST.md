# 模块 / 流水线集成检测清单（AI 逐项核验）

> **用途**：vendor 交付新模块（或既有模块升版）/ 新流水线落地时，AI 集成侧必须**逐项**核验本清单——每项都有「检测点 + 通过标准」，全过才算集成收口。本清单以 dc_resistance 2.0.1 首集成（2026-11-23）为范例，任何新模块/pipeline 集成照此走。
> **何时用**：收到 vendor 交付包（模块件 + 算例包）→ 开始集成前；集成完成 → 重打包前；两节点都要过一遍。
> **检测原则**：每个检测点要么「实测通过」（跑命令/读文件核数值），要么「显式标未决」——不得跳过、不得凭印象勾。未决项记入对应 REPACK 日志「未决项」段。

## A. 交付件核对（收到 vendor 包时）

| # | 检测点 | 通过标准 |
|---|---|---|
| A1 | delivery-acceptance.json 逐件 SHA256 对账 | 全部 MATCH（逐件算 sha256 比对，0 错） |
| A2 | 文件清单齐全 | EXE + module.manifest.json + README.md + ERROR_CODES.md + delivery-acceptance.json 全在 |
| A3 | manifest 版本字段 | apiVersion / version / minApiVersion 与发版说明一致；apiVersion 是整数 |
| A4 | 错误码契约 | ERROR_CODES.md 用 qs-json-stderr（stderr 单行 JSON，9 字段）+ 有 QS 码列；manifest 的 errorContract.type 为 qs-json-stderr（非 none）；**若 none → 开 REPACK 轮**（见 ERROR_CODE_SPEC） |
| A5 | 算例包齐全 | Model/ + Setting/ + mdbms/ + Result/<module>/{extract,solve}/（已跑输出件）全在 |

## B. 模块件入库

| # | 检测点 | 通过标准 |
|---|---|---|
| B1 | 模块件入 <module>/ | EXE + manifest + README + ERROR_CODES 入包根 <module>/（5 件，delivery-acceptance.json 不入包） |
| B2 | 入库后 SHA 复核 | 入包件 sha256 与交付件一致（防传输损坏） |
| B3 | providerId = 目录名 | manifest 的 id = 模块包目录名（如 dc_resistance）= 路由 provider |

## C. manifest 核对（schema + 内容）

| # | 检测点 | 通过标准 |
|---|---|---|
| C1 | JSON Schema 校验 | 用 docs/module.manifest.schema.json 跑 ajv/jsonlint，0 错 |
| C2 | stages 声明完整 | 每 stage 有 id / executable / argsTemplate / exitCodes / errorContract / producesInternal |
| C3 | consumed 对外 ref 有唯一生产者 | 每条 consumed ref 的 owner 是已注册模块或 user |
| C4 | produced path 在本模块 Result/<id>/ 内 | 无他模块目录字面量；publishTo 仅 Model//Setting/ |
| C5 | dependsOn.artifacts 覆盖 consumed | 依赖集合覆盖全部 consumed 对外 ref |
| C6 | capabilities.dataLayout 声明 | 遵循 DATA_LAYOUT 当前版本（新增模块不升版本） |
| C7 | 共享库消费 | 若消费材料库，consumed 直指 mdbms/materials.json（schemaVersion 2），非 Model/matdb.json |

## D. 流水线 / 路由（pipelines.json + modules.json）

| # | 检测点 | 通过标准 |
|---|---|---|
| D1 | 流水线入 pipelines.json | 含 displayName / description / maxParallel / stages（id、ref、dependsOn）；ref 格式 短前缀.stage |
| D2 | 路由入 modules.json | 含 displayName / kind(external 或 dll) / provider / stage / searchDirs；external 模块无 workerHost |
| D3 | ref 与路由 key 匹配 | 流水线 stages 的 ref 与 modules.json 路由 key 逐字一致 |
| D4 | provider = manifest id | 路由 provider = manifest 的 id = 模块目录名 |
| D5 | stage = manifest stages 的 id | 路由 stage = manifest stages 的 id（如 dc.extract / dc.solve） |
| D6 | 路由数对账 | modules.json 路由总数 = 旧数 + 新增数（如 19 到 21） |
| D7 | dependsOn 链正确 | 流水线 stage 依赖上游 stage（extract 到 solve）；optional 阶段缺输入 跳过不阻断 |

## E. templates（模板件）

| # | 检测点 | 通过标准 |
|---|---|---|
| E1 | 模板入 templates/ | Model/source_<module>.json + Setting/set_<module>.json（或按需件）入 templates/ 对应子目录 |
| E2 | 模板 schemaVersion | 与 manifest consumed 声明的 schemaVersion 区间相交非空 |
| E3 | UI 保留字段标注 | EXE 不读的字段（如 meshLengthScaleToM）在模板/文档标注「UI 保留、EXE 不读」 |

## F. 算例（dev/cases/<module>/）

| # | 检测点 | 通过标准 |
|---|---|---|
| F1 | 算例入库 | dev/cases/<module>/ 含 Model/ + Setting/ + mdbms/ + 已跑输出件 |
| F2 | 算例本地跑通 | extract + solve（全链）exit 0；无残留锁文件 |
| F3 | 参考值核对 | case README 列出的关键输出参考值与实跑一致（如 dc 的 sourceCurrentA） |
| F4 | 重跑口径验证 | 只改电源/容差 只重跑 solve（extract 缓存复用）；改材料/厚度/网格 重跑 extract+solve |

## G. UI_API.md

| # | 检测点 | 通过标准 |
|---|---|---|
| G1 | 流水线表加行 | 表内新增模块行（版本 + 阶段 + 说明） |
| G2 | 算例布局节 | docs_1.9 布局树（Model/Setting/mdbms/Result）+ 重跑口径 |
| G3 | 无过时引用 | 旧版路径/废弃件引用清零（grep 旧版特征串 = 0） |

## H. 规范白名单（DELIVERY_PACKAGE_SPEC.md）

| # | 检测点 | 通过标准 |
|---|---|---|
| H1 | 白名单更新 | 加模块件 + 模板件；逐区计数（如 53 到 60） |
| H2 | 总数对账 | 白名单总数 = 包内文件总数（Python zipfile 核） |
| H3 | 修订条目 | 规范头部加修订行（日期 + 变更 + 版本定性） |

## I. REPACK 日志（REPACK/<module>.md）

| # | 检测点 | 通过标准 |
|---|---|---|
| I1 | 日志建/更新 | 新模块建 REPACK/<module>.md；既有模块加第 N 轮小节（最新在最上） |
| I2 | 三段齐全 | 问题清单 交付要求 回执（E2E 结果 / 偏差 / 收口状态） |
| I3 | 回执写实 | SHA 匹配结果 + 算例已跑 + 收口日期；收口后该轮关闭 |

## J. DATA_LAYOUT.md

| # | 检测点 | 通过标准 |
|---|---|---|
| J1 | 数据布局条目 | 第十节 补模块数据布局条目（输入件 / consumed 共享库 / 产物区 / 日志 / 重跑口径） |
| J2 | 版本规则 | 新增模块不升版本（第十节 规则）；头部版本号与第十节 一致 |
| J3 | 目录树 | 第二节 目录树补模块产物区 + 日志行（如适用） |

## K. ERROR_CODE_SPEC.md

| # | 检测点 | 通过标准 |
|---|---|---|
| K1 | 码段登记 | 第三节 码段表有模块 QS 段（如 QS-DC-*）；与模块 ERROR_CODES.md 实际用段一致 |
| K2 | 域枚举 | 第二节 域枚举含模块段（如 DC）；无错配（如旧登记 QS-TE-* vs 实际 QS-DC-*） |

## L. 重打包（staging 到 主包 到 wrapper）

| # | 检测点 | 通过标准 |
|---|---|---|
| L1 | staging 更新 | 模块件 + 模板 + config（pipelines/modules）+ UI_API 全部从 repo 复制到 staging |
| L2 | 主包重切 | Python zipfile（文件条目，**无目录条目**）；条目数 = 白名单总数 |
| L3 | SHA manifest | 逐行 sha256 + posix 路径；**逐行对账 ZIP 内文件 0 错** |
| L4 | wrapper 重切 | 5 条目（主包 + 主包 manifest + handoff + docs 包 + docs manifest） |
| L5 | handoff + 交付说明 | 更新版本定性（rc/定版）+ 主包指纹 + 模块变更 + 验证点 |

## M. 最终核验（全链 gate）

| # | 检测点 | 通过标准 |
|---|---|---|
| M1 | in-zip gate | 主包条目数 = 白名单；SHA manifest 逐行对账 0 错 |
| M2 | staging gate | 负面清单 0 命中（delivery-acceptance.json / *.log / _e2e_* / __pycache__ / *.pyc） |
| M3 | repo 干净 | git status 无未跟踪无关件（无关件清掉） |
| M4 | 全链 E2E | 新模块算例 extract 到 solve 全链 exit 0 + 既有链路无回归 |

## 收口口径

全链过（A 到 M 各检测点实测通过或显式标未决） 该模块/pipeline 集成**收口**。收口后：
1. REPACK 日志写回执、关轮次；
2. 重打包（L 段）+ 最终核验（M 段）；
3. 版本定性：UI 测试前 = **rc 候选版**（同版重切、待测），UI 测试过 = **定版**（升 v2.6.0、CHANGELOG 登记）。
**不得在 UI 测试通过前宣告定版** rc 候选与定版是两回事（DELIVERY_PACKAGE_SPEC 第六节）。
