# 模块交付包规范（VENDOR_DELIVERY_SPEC）

版本：v1.0（2026-11-19）｜维护方：平台集成侧｜适用：各模块 vendor 向平台交付的模块包（compact_em / gds2geo / thermal / alpsrunner / dc_resistance 等）

## 一、目的与范围

规范 vendor 交付给平台的模块交付包「带什么 / 怎么命名 / 怎么验收 / 版本怎么升」，防止三类已实际发生的问题（2026-11-19 compact_em 3.0.0 交付件）：
- **缺验收清单**：无 SHA256 清单，平台只能记尺寸，无法验整性；
- **缺案例**：无 E2E 回归算例，红线数值一致性无法验；
- **版本乱跳**：上一版 1.4.3，本版 3.0.0，未基于前一版递增，版本线无法追溯。

**核心原则——强制项制：交付包必须含 §二 全部条目；缺任何一件 = 不收（REPACK 记偏差、请求补件）。**

## 二、必带交付文件（白名单）

| 文件 | 必带 | 说明 |
|---|---|---|
| module.manifest.json | 必 | 符合 module.manifest.schema.json + MODULE_MANIFEST_SPEC.md（含 errorContract 声明） |
| README.md | 必 | 模块用途、CLI 参数、输入输出、单位、数值方法、构建与自测 |
| ERROR_CODES.md | 必 | 平台「错误码登记」体（退出码×条件×处理×QS 码×用户动作×可恢复），见 ERROR_CODE_SPEC.md |
| *.exe（manifest cli.executables 声明的全部） | 必 | 与 manifest 声明一一对应，不得缺 |
| *.dll（运行依赖，如有） | 必 | 如 libiomp5md.dll，与 EXE 同目录 |
| delivery-acceptance.json | 必 | SHA256 验收清单（§三） |
| 算例目录 case/（或独立算例包） | 必 | E2E 回归算例（§四） |
| C++ 源码 | 不放入 | 单独交付，不进模块安装目录 |

包根命名：`<模块ID>_Delivery_YYYYMMDD_<version>_api<n>[候选标识].zip`（或同名目录）。解开后是**一个以模块 ID 命名的目录**，内含且仅含 §二 条目（算例在包根下 case/ 子目录或独立包）。

## 三、SHA256 验收清单（delivery-acceptance.json）

位置：包根（与 module.manifest.json 同级）。格式：

```json
{
  "schemaVersion": 1,
  "moduleId": "compact_em",
  "version": "3.0.0",
  "apiVersion": 8,
  "revisionId": "docs1.9-contract-20261119",
  "releaseBatch": "2026-11-19",
  "files": [
    { "path": "PEEC_Model_Extractor.exe", "sha256": "<64 位小写十六进制>", "bytes": 9765888 },
    { "path": "PEEC_Solver.exe", "sha256": "<...>", "bytes": 16995328 },
    { "path": "module.manifest.json", "sha256": "<...>", "bytes": 11864 }
  ]
}
```

规则：
- files[] 覆盖**全部**模块安装目录文件（EXE + DLL + manifest + README + ERROR_CODES）；算例文件不入清单（算例另目录/另包）；
- sha256 = 文件字节的 SHA-256，64 位小写十六进制；bytes = 字节数；
- 平台按清单逐件复核——**任一件不符 = 不收**（REPACK 记偏差）。

## 四、算例要求

- 位置：包根下 case/ 子目录，或独立算例包 `case_<模块ID>_YYYYMMDD.zip`；
- 内容：一套可端到端跑通的本模块全部 consumed 输入（用户输入 Model/Setting + 上游 Result/ 产物 + 共享库注入）；
- 必带**参考值**：case README 列出关键输出的参考值（如 compact_em 的 S/Y/Z 参数首行、dc_resistance 的 equivalentResistanceOhm、gds2geo 的网格 SHA）——平台红线数值回归用；
- vendor 交付前必须本地跑通该算例（退出码 0 + 参考值达标），case README 记录自测日期与参考值。

## 五、版本号规则

version = vendor 自身软件版本，三段 **X.Y.Z**，**基于自己前一版递增**。按改动大小升对应位：

- **很大改动 → 升 X**（Y、Z 归零）：不兼容契约变更 / 大架构变化 / EXE 行为不向后兼容（通常伴随 apiVersion +1）。例：1.4.3 → **2.0.0**。
- **中改动 → 升 Y**（Z 归零）：新功能 / 契约扩展 / 新增参数或产物（向后兼容）。例：1.4.3 → **1.5.0**。
- **小改动 → 升 Z**：bug fix / hotfix / 文档修正（行为不变）。例：1.4.3 → **1.4.4**。

**禁止随意跳位**：不得升 X 却只做了 Y 级改动，也不得从 1.4.3 直接跳 3.0.0（3.0.0 意味着中间跳过 2.0.0 大版本且无对应交付，版本线无法追溯）。本次 compact_em 3.0.0 是「契约修正 + EXE 行为变化」= 很大改动，按 1.4.3 基线应为 **2.0.0**，不是 3.0.0。

- apiVersion 与 version 是**两条独立编号线**：apiVersion = 平台契约版本（DATA_LAYOUT 不兼容变更时 +1）；version = vendor 软件版本。互不绑定，但各自必须基于自己前一版递增。
- revisionId：标识本次修订的字符串，建议格式 `<契约基线>-<日期>`（如 docs1.9-contract-20261119），manifest capabilities 与 delivery-acceptance.json 同记。

## 六、平台验收流程（vendor 侧可对照自查）

1. vendor 交付包（目录或 zip）；
2. 平台核 delivery-acceptance.json：逐件 SHA256 复核 EXE/DLL/manifest/README/ERROR_CODES；
3. manifest 核验：schema + apiVersion + errorContract + consumed/produced 路径（与上游模块 produced 对账）；
4. 算例 E2E：跑通全链，退出码 0 + 关键输出对照参考值；
5. 红线数值一致性：与上一版基线字节比对（同输入同输出）——版本升级但物理行为不变必须字节一致；
6. 全绿 → 集成（换入模块目录 + 配置对齐 + REPACK 记录）；任一红 → REPACK 记偏差 + 请求补件重包。

反例（2026-11-19，compact_em 3.0.0）：无 delivery-acceptance.json、无算例、版本 1.4.3→3.0.0 跳版——平台仅能换入模块 + 配置对齐，E2E 与 SHA256 验收挂起，REPACK 轮次不收口。
