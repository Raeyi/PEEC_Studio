# 错误码与异常处理规范（ERROR_CODE_SPEC）

版本：v1.0（2026-11-19）｜维护方：平台集成侧｜适用：所有接入 PEEC 平台的模块（compact_em / gds2geo / thermal / alpsrunner / dc_resistance 等）

## 一、设计原则

错误码服务于「快速归因 + 可 grep + 不撞段号」三目标：
- **自解释**：码本身能读出「哪个域、哪类问题、什么错误」，无需查表也能初步定位；
- **可 grep**：单行 JSON、固定字段顺序，日志可正则/JSON 解析直接提取；
- **不撞段号**：域与码段在 §三 统一登记，模块不得私自发明新码段；新增码段须先在 §三 登记。

## 二、格式

错误码为三段式 `QS-<域>-<类别>-<错误名>`：
- `QS`：固定前缀（PEEC 平台错误码命名空间）；
- `<域>`：错误域（§三 域枚举）；
- `<类别>`：错误类别（如 IO / FMT / VAL / MESH / MAT / BC / SRC / SOLV / POST / THERM / COMM / NUM / EXEC / CFG 等）；
- `<错误名>`：具体错误名（大写下划线，自解释）。

示例：`QS-PEEC-IO-FILE_NOT_FOUND`、`QS-DC-NUM-SOLVE`、`QS-COMM-MODULE-BUSY`。

**域枚举**（§三 登记）：UI / IO / FMT / VAL / MESH / MAT / BC / SRC / SOLV / POST / THERM / COMM / INTERNAL / **TL**（task_layer 平台段）/ **DC**（dc_resistance 模块段）。

## 三、码段登记（模块不得私自发明新码段）

| 模块 | 允许码段 | 说明 |
|---|---|---|
| compact_em | `QS-COMM-*`、`QS-PEEC-*` | 通信/通用段 + PEEC 求解段 |
| gds2geo | `QS-GDS-*` | 几何/网格段 |
| thermal | `QS-TH-*` | 热学段 |
| alpsrunner | `QS-ALPS-*` | ALPS 远端段 |
| dc_resistance | `QS-DC-*` | 直流电阻段（extract/solve；apiVersion 13） |
| task_layer（平台） | `QS-TL-*` | 平台调度/落位/归一段（如 `QS-TL-MOD-EXEC`） |

模块只能在自己登记的码段内新增错误名；跨段或新域须先在本文档 §三 登记（平台侧改本文档 + 重切共享包）。

## 四、结构化错误对象（全字段）

模块失败时在 stderr 输出一行 UTF-8 JSON，含以下字段：

```json
{
  "code": "QS-PEEC-IO-FILE_NOT_FOUND",
  "severity": "error",
  "message_dev": "Missing required input: Result/gds2geo/em_msh/model_em.msh",
  "message_user_zh": "缺少网格文件，请确认上游 gds2geo 已完成。",
  "user_action": "rerun_upstream",
  "module": "compact_em",
  "trace_id": "qs-20261119-0931-demo",
  "file_refs": ["Result/gds2geo/em_msh/model_em.msh"],
  "recoverable": true
}
```

- `code`：错误码（§二 格式）；
- `severity`：`info` / `warning` / `error` / `fatal`；
- `message_dev`：开发排查信息（英文，含路径/参数）；
- `message_user_zh`：中文用户提示；
- `user_action`：界面动作键（rerun_upstream / check_input_files / edit_materials 等）；
- `module`：产生该错误的模块 ID（归因用）；
- `trace_id`：会话追踪号（平台注入，模块原样回填）；
- `file_refs`：相关文件路径列表；
- `recoverable`：修正输入/环境后是否可重试。

## 五、errorContract 强制 qs-json-stderr

- `errorContract.type = qs-json-stderr`：**强制**。模块失败时必须输出 §四 结构化 JSON；平台透传其 QS 码归因。
- `errorContract.type = none`：**废弃**（仅存量过渡）。none 模块的错误被平台归一为 `QS-TL-MOD-EXEC` + exitCode + 原始 stderr，失去模块级归因。新模块/新发版不得用 none。

## 六、前后端职责边界

- **模块**：产生结构化错误对象（含 module + trace_id），写 stderr；不写 `Result/tasks/`，不替换为平台错误码；
- **平台（task_layer）**：注入 `QS_TRACE_ID` 环境变量；透传 qs-json-stderr 模块的 QS 码；none 模块归一为 `QS-TL-MOD-EXEC`；
- **UI**：按 `user_action` 触发界面动作，按 `message_user_zh` 显示中文提示，按 `file_refs` 定位文件。

## 七、分级 UI 呈现

- `info`：不弹窗，日志可见；
- `warning`：日志 + 非阻断提示；
- `error`：阻断当前阶段，弹窗 + user_action；
- `fatal`：阻断整条流水线，弹窗 + user_action + 建议重跑上游。

## 八、trace_id

- 平台为同一次运行生成 `QS_TRACE_ID`，推荐格式 `qs-<yyyymmdd>-<hhmm>-<rand>`；
- 模块在 stderr JSON 的 `trace_id` 字段原样回填该值；独立调用缺少有效注入时用本地追踪号；
- trace_id 贯穿所有模块日志，用于跨模块归因与日志串联。

## 九、落地要求

1. 模块交付件必带 `ERROR_CODES.md`（平台「错误码登记」体：退出码×条件×处理×QS 码×用户动作×可恢复）；
2. manifest 每个 stage 声明 `errorContract: { type: "qs-json-stderr" }`（可加 `traceLog` 落日志路径）；
3. 错误码只在自己登记的码段内（§三），不得私自发明新域/新段；
4. 失败时 stderr 必须输出 §四 结构化 JSON（单行）；
5. 平台按指纹对账判新旧（§五 errorContract 变化触发共享包重切）。
