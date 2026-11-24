# GDS2GEO 1.4.1 平台接入

Windows x64，manifestVersion 1，apiVersion 6，数据根布局 `peec-data/v1`。供接收方原生 Qt 桌面应用或任务宿主通过进程调用。完整交付根的 `docs/CHANGELOG_1.4.1.md` 说明兼容性变化，`docs/物理模型解析_Board_Review.md` 包含六个工具的操作示例。

## 安装与工作目录

将本目录的六个 EXE（包括 qs-stage.exe）、README、ERROR_CODES 和 manifest 一起安装。共享的 Gmsh **4.11.1** 在部署根的 `tools/gmsh/`，MDBMS 在 `backend/mdbms/`。部署时保留已有共享库及归档。新安装用 `backend/mdbms/data/materials.json` 和同级 `archive.json` 初始化，运行账户需要该数据目录的写权限。模块和工具的程序目录可只读。

在下面的 PowerShell 示例中，从完整交付的根目录开始。显式将这些设置加入 Qt `QProcessEnvironment`，将参数作为 `QStringList` 传入，每项文件路径占一个参数。示例在临时目录复制一份材料库，方便重复验收。

```powershell
$install = (Resolve-Path .).Path
$provider = Join-Path $install 'gds2geo'
$gmshDir = Join-Path $install 'tools/gmsh'
$env:GDS2GEO_GMSH_EXECUTABLE = Join-Path $gmshDir 'gmsh.exe'
$env:GDS2GEO_GMSH_LIBRARY = Join-Path $gmshDir 'gmsh-4.11.dll'
$env:PATH = $gmshDir + [IO.Path]::PathSeparator + $env:PATH
$work = Join-Path ([IO.Path]::GetTempPath()) ('gds2geo-1.4-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $work | Out-Null
Copy-Item -LiteralPath (Join-Path $install 'backend/mdbms/data') -Destination $work -Recurse
$lib = Join-Path $work 'data/materials.json'
& "$provider/gds2geo.exe" --gds "$install/demo/demo10/model.gds" --tech "$install/demo/demo10/model_info.csv" --target em --output-dir "$work/em_geo" --mapping-name model_em_mapping.json --materials-library $lib
if ($LASTEXITCODE) { throw "gds2geo exit $LASTEXITCODE" }
& "$provider/geo2msh.exe" --target em --geo "$work/em_geo/model_em.geo" --mapping "$work/em_geo/model_em_mapping.json" --output-dir "$work/em_msh" --runtime-dir "$work/logs"
if ($LASTEXITCODE) { throw "geo2msh exit $LASTEXITCODE" }
& "$provider/qs-stage.exe" mshcheck --input "$work/em_msh/model_em.msh" --check all --compact --output "$work/check/detection.json"
if ($LASTEXITCODE) { throw "mshcheck exit $LASTEXITCODE" }
& "$install/backend/mdbms/mdbms.exe" query --materials-library $lib
```

## 九个注册阶段

四个几何和网格阶段在各自 EXE 内报告 QS 错误。其余五个阶段以 `qs-stage.exe` 启动，阶段 ID 放在原参数之前。Qt 应从当前 manifest 取得完整参数列表。直接运行 GEOEDIT、MSHCHECK、MSHFIX 这三个旧程序时沿用原生文本诊断。MDBMS 按独立模块调用。


| 阶段 | 输入 | 本阶段在 `Result/gds2geo/<阶段>/` 生成 |
| --- | --- | --- |
| `em_geo`、`thermal_geo` | `Model/model.gds`、`Model/model_info.csv`、共享材料库绝对路径 | 各自的 `model_em.geo` 或 `model_thermal.geo` 及同目标的 `model_*_mapping.json` |
| `em_msh`、`thermal_msh` | 前一阶段的 GEO 和 mapping | 各自的 `model_em.msh` 或 `model_thermal.msh` |
| `geoedit`（可选） | `Model/geoedit/model.geo`、`Model/geoedit/mapping.json`、`Model/geoedit_request.json` | `model.geo`、`mapping.json` |
| `mshcheck`（可选） | `Model/mshfix/input.msh` | `detection.json` |
| `mshfix_plan`（可选） | `Model/mshfix/input.geo`、同目录 `input.msh` 与检测报告 | `plan.json` |
| `mshfix_heal`（可选） | 同一源 GEO/MSH、检测报告、可执行计划 | `healed.msh`、`healing_report.json` |
| `mshfix_verify`（可选） | 原 MSH、修复 MSH、修复报告；本模板还传入原检测和计划 | `verification.json` |

Qt 宿主按所选目标和终点调度相应阶段。注册 1.4.1 时按本包 manifest 更新程序入口，API 窗口沿用 6。材料读取器需接受二维 V 类型。生成 EM/thermal 的两个阶段都需要覆盖值 `--materials-library`。先确认其路径是存在、可写、位于目标输出目录之外的 schema 2 材料库，再提交任务。在 `allowedArgs` 白名单中将此绝对路径绑定给 `{override:--materials-library}`。宿主按规范把相邻的选项和值展开为两个 argv 项。平台缺此绑定时先报告配置错误。六个运行组合为单 EM、单热、双目标，各自可到 GEO 或 MSH。两侧生成与读取必须绑定同一份全局材料库。

上述必填覆盖是宿主的接入约束。`capabilities.stageInvocation.requiredOverrides` 是扩展元数据，宿主需自行实现调用前拒绝缺失覆盖、文件不存在及库目录不可写，并确保库文件和归档锁可写。仅按通用 schema 注册而跳过该预检，会在省略参数时走本地材料三件套；这一输出拥有独立材料 ID。双目标优先用 manifest 的 `nativeBothCalls`，每条 `--target both` 一次发布两侧对应结果。如按两个单目标独立调用，先预检两侧，串行使用共享库，待两侧全部通过后成组接收。后侧失败时，前一进程已经发布的结果仍存在。网格尺寸可通过 `--mesh-size` 覆盖；`--settings FILE` 指定设置时按工作目录解析，未指定时查每目标 GEO 同目录 `geo2msh_settings.json`，缺省使用自动尺寸。

成功后将 MSH、目标 mapping 与对应材料库身份一并登记。用 MSH 元素块的 `(entityDim,entityTag)` 查 mapping 的 `(dimension,id)`，再按 `materialId` 查 materials 的 `id`。GEO 的 `dim` 与 MSH 的 `$GDS2GEOUnits` 给出米每坐标单位，mapping 的数值 thickness 乘 `dim` 得米。API 6 的 GEOEDIT 阶段预检输入 mapping 为 schema 2。兼容的独立调用也接受 schema 1，写出时保持输入版本。GEOEDIT 读写 GEO 与 mapping 两件，输出点/线/面变动后按新实体重建相关源或边界选择。新旧目录接口与独立本地三件套适用范围见完整交付的命令和材料说明。

检测退出 0 表示完成。MSHCHECK 检查二维 Tri3 及其共边连通网络。按报告内 `issues`、`issueCount`、连通状态和分量数判断质量。体—面共形由 GEO2MSH 的专项审计或独立的体面核对验证。涉及修复时，保持源路径及字节不变，先确认计划有受支持的操作，再执行并核验独立验证报告。无须修改时沿用原 MSH。交付版修复器支持已限定的 MSH 4.1 线性混合网格和四面体保全，支持范围由 `mshfix capabilities --json` 给出。重网格后重新核实材料绑定和原源/端口/边界选取。

## 命令行与依赖

几何生成和网格生成程序均为 1.4.1。GEOEDIT 使用 1.4.0 的已交付补丁，检测程序 0.26.0，修复程序 1.14.0。诊断与处理见同目录 `ERROR_CODES.md`。全部公开参数由打包程序从实际 EXE 的帮助生成并附在本文末尾。材料管理使用 `mdbms query/add/update/delete --materials-library FILE`，相对路径按进程工作目录解释。拟合为独立的 `mdbms fit --input FILE`。等效物性匹配采用便携库内未归档定义，保留跨项目 ID，库内既有归档 ID 继续占位。遇到并发锁冲突时待前一操作结束后重试。

例如，随附 demo3 的 ZrN 含四项常数物性。其两个目标和五面参考均应按各自 mapping 的材料 ID 查对应的登记后库。参考件使用 `demo/demo3/reference/data/materials.json`，其中该定义的热导率为 20 W/(m·K)、比热为 384 J/(kg·K)。根部的库和归档是登记前的运行种子。

主程序静态集成 MATDB core（项目 0.1.0）、CLI11（37bb6edc）、nlohmann/json（55f93686）、Clipper2（21ebba05）。完整交付附第三方许可证、Gmsh 鸣谢和 4.11.1 源码压缩包。

## 实际程序的 CLI 帮助

### gds2geo

```text
Generate geometry from GDS + CSV/XTF. Target material trios require Gmsh 4.11.1
for final CAD entity evaluation. Use --gds FILE --tech FILE --target em|thermal
--output-dir DIR [--geo-name NAME.geo]. DIR receives the target GEO, a material
mapping (default mapping.json) and materials.json; no model JSON is required.
With CSV input, --materials-library FILE registers the materials in an existing
portable library and publishes GEO and the mapping in each target directory. Use
--legacy-materials for the historical target GEO/JSON/matdb.json output without
CAD evaluation. With --target both, specify --em-output-dir A
--thermal-output-dir B to generate one source and publish a complete package in
each directory. Omit --target for the exact source package (model.geo,
model.json and matdb.json). Target GEO coordinates use the GDS user unit (dim in
the header is meters per GEO unit). The exact source model uses mm. CSV
Height/Thickness are mm; XTF uses Config.LengthUnit and GDS uses its own DBU.
With no arguments, read model.gds and exactly one of model_info.csv or
model_info.xtf in input_path and write under output_path/source. Set both paths
in gds2geo_setting.json beside this executable or in DATA/Setting/ (keep exactly
one); relative paths start at the executable directory. Without settings, use
input/ and output/. Explicit input paths bypass settings.


gds2geo [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
          --version           Display program version information and exit
          --runtime-dir TEXT  Source-only runtime directory relative to cwd for logs and work
                              staging
          --legacy-materials Excludes: --materials-library --mapping-name --em-mapping-name --thermal-mapping-name 
                              Compatibility target output: GEO + model JSON + matdb.json
                              instead of the material trio
          --gds TEXT REQUIRED Input GDSII Stream file
          --tech TEXT REQUIRED 
                              One .csv or .xtf technology file
          --output-dir TEXT Excludes: --em-output-dir --thermal-output-dir 
                              Source or single target: final package directory
          --target TEXT:{em,thermal,both} 
                              Select em, thermal or both
          --materials-library TEXT Needs: --target Excludes: --legacy-materials 
                              For CSV target generation: existing portable materials.json,
                              relative to cwd
          --geo-name TEXT Needs: --target 
                              Target GEO filename (default model_em.geo for em or
                              model_thermal.geo for thermal)
          --mapping-name TEXT Needs: --target Excludes: --legacy-materials 
                              CSV single-target mapping filename in --output-dir (default
                              mapping.json)
          --em-mapping-name TEXT Needs: --target Excludes: --legacy-materials 
                              CSV both: mapping filename in --em-output-dir (default
                              mapping.json)
          --thermal-mapping-name TEXT Needs: --target Excludes: --legacy-materials 
                              CSV both: mapping filename in --thermal-output-dir (default
                              mapping.json)
          --em-output-dir TEXT Needs: --thermal-output-dir Excludes: --output-dir 
                              Both: final EM package directory
          --thermal-output-dir TEXT Needs: --em-output-dir Excludes: --output-dir 
                              Both: final thermal package directory
          --em-geo-name TEXT  Both: EM filename (default model_em.geo)
          --thermal-geo-name TEXT 
                              Both: thermal filename (default model_thermal.geo)
          --top-cell TEXT     Source or thermal: GDS root cell (default: unique top cell)
          --matdb TEXT        Source or thermal: native MATDB seed with matching source Volume
                              IDs; preserves properties and Surface definitions
          --stack-mode TEXT:{strict-slots,embedded-top} 
                              Source or thermal: XTF placement strict-slots (default) or
                              embedded-top; CSV requires strict-slots
```

### geo2msh

```text
--target em|thermal with --geo and --output-dir meshes one target. Use --mapping
for an explicit JSON path or place mapping.json beside the GEO. File paths are
absolute or relative to the working directory. Only the MSH is published; use
--msh-name to override model_em.msh or model_thermal.msh. --target both uses
--em-geo and --thermal-geo with matching output directory, mapping and name
options. The directory-based prepared package entry points remain available.
Without --target, the following legacy dual-bundle behavior is retained.
Generate thermal prism and electromagnetic tetrahedral meshes (compatibility
entry) from a persistent GDS2GEO geometry bundle using Gmsh 4.11.1. Input files:
model.geo, matdb.json and model.mesh.json. No GDS, CSV or other target files are
read. Mesh optimization, smoothing and shape-quality thresholds are disabled by
the automatic preparation profile; structural validation remains enabled. With
no arguments, use gds2geo_setting.json beside this executable or in
DATA/Setting/ (keep exactly one; relative paths start at the executable
directory; without settings: output/): read and write output_path for the legacy
bundle. Outputs: model_thermal.msh, model_em.msh and model.msh.json. Each
independent result directory receives matdb.json.


geo2msh [OPTIONS] [SUBCOMMANDS]


OPTIONS:
  -h,     --help              Print this help message and exit
          --version           Display program version information and exit
          --runtime-dir TEXT  Runtime directory (relative to cwd); redirects logs and work
                              staging; process exclusion creates no lock files
          --input-dir TEXT:DIR Excludes: --em-input-dir --thermal-input-dir --em-output-dir --thermal-output-dir 
                              Prepared package directory for --target em or thermal; default
                              configured output_path in legacy mode
          --output-dir TEXT Excludes: --em-input-dir --thermal-input-dir --em-output-dir --thermal-output-dir 
                              Mesh destination required for --target em or thermal; default
                              input directory in legacy mode
          --mesh-size FLOAT:POSITIVE 
                              Maximum target size in GEO units; overrides settings max; default
                              half the smallest C main-width estimate or V transverse size (no
                              C/V: longest extent / 12)
          --settings TEXT     File inputs and material trio --target only: JSON path relative
                              to cwd; otherwise check geo2msh_settings.json beside each input
                              GEO. mesh_size.max is optional (default half the smallest C
                              main-width estimate or V transverse size; no C/V: longest extent
                              / 12), max_min_ratio defaults to 10; min=max/ratio. Lengths use
                              GEO units (meters=length*dim); ratio>=1 sets target bounds, not a
                              guaranteed element-size ratio. Explicit settings replace
                              automatic settings; both applies one explicit file to both
                              targets
          --target TEXT:{em,thermal,both} 
                              Prepared target request: em, thermal or both
          --em-input-dir TEXT Needs: --target Excludes: --input-dir --output-dir 
                              Both: prepared EM geometry package
          --thermal-input-dir TEXT Needs: --target Excludes: --input-dir --output-dir 
                              Both: prepared thermal geometry package
          --em-output-dir TEXT Needs: --target Excludes: --input-dir --output-dir 
                              Both: final EM mesh directory
          --thermal-output-dir TEXT Needs: --target Excludes: --input-dir --output-dir 
                              Both: final thermal mesh directory
          --geo TEXT          Input GEO file path
          --mapping TEXT      Mapping JSON path; defaults to mapping.json beside the GEO
          --msh-name TEXT     Output filename ending in .msh; defaults by target
          --em-geo TEXT       Input GEO file path
          --em-mapping TEXT   Mapping JSON path; defaults to mapping.json beside the GEO
          --em-msh-name TEXT  Output filename ending in .msh; defaults by target
          --thermal-geo TEXT  Input GEO file path
          --thermal-mapping TEXT 
                              Mapping JSON path; defaults to mapping.json beside the GEO
          --thermal-msh-name TEXT 
                              Output filename ending in .msh; defaults by target

SUBCOMMANDS:
  export-thermal-entities     Export top/bottom boundary selections and explicitly selected
                              material source entities
```

### geoedit

```text
Edit GEO points, straight lines or planar surfaces. Use --geo, --request,
--output-geo and --output-mapping for a batch edit without a material library.
Use the same paths to update in place. Coordinates use the input GEO's dim. The
compatibility mode uses --input-dir, --request and --output-dir.


geoedit [OPTIONS]


OPTIONS:
  -h,     --help              Print this help message and exit
          --version           Display program version information and exit
          --input-dir TEXT    Compatibility: input geometry package directory
          --output-dir TEXT   Compatibility: output geometry package directory
          --geo TEXT          Input GEO file path
          --mapping TEXT      Input mapping JSON path; defaults to mapping.json beside the GEO
          --output-geo TEXT   Full output GEO path, including filename
          --output-mapping TEXT 
                              Full output mapping JSON path, including filename
          --request TEXT REQUIRED 
                              Request JSON file path; version 1 with a points, lines or
                              surfaces array in file mode
```

### mshcheck

```text
Usage: mshcheck --input <input.msh> [options]
       mshcheck <input.msh> [options] (compatible positional input)

Options:
  --input <file>      Read one input MSH; do not combine with positional input
  --check <mode>      mesh, connectivity, or all (default); one input read
  -o, --output <file>  Write versioned JSON to a file (default: stdout)
  --annotated-msh <file>
                       Write a highlighted MSH copy and <file>.opt
                       mesh/all only; highlights mesh issues, not graph components
  --abs-tol <value>    Absolute geometric tolerance (default: 1e-12)
  --rel-tol <value>    Relative tolerance times model diagonal (default: 1e-9)
  --compact            Write compact JSON
  -h, --help           Show this help
  --version            Show program version

Windows portable mode (no arguments):
  Optional config:     DATA/Setting/detector.ini beside the EXE
  Default input:       DATA/Model/model.msh beside the EXE
  Outputs:             DATA/Result beside the EXE
  run.log is replaced when DATA/Result is writable and its path is safe.

Exit code 0 means detection completed, including when issues were found.
Inspect checks and connectivity.status; unavailable means no graph was produced.
Nonzero exit codes are reserved for argument, processing, or output errors.
Missing parent directories for file outputs are created automatically.
```

### mshfix

```text
mshfix 1.14.0

Usage:
  mshfix --geo FILE --source-msh FILE --output-dir DIR [--msh-name NAME.msh] [--detector EXE] [--keep-temp]
  mshfix plan --geo FILE --source-msh FILE --detection FILE --output FILE [--detector EXE]
  mshfix heal --geo FILE --source-msh FILE --detection FILE --plan FILE --output FILE --report FILE [options]
  mshfix verify --source-msh FILE --healed-msh FILE --healing-report FILE --report FILE [--detector EXE] [--detection FILE --plan FILE]
  mshfix capabilities --json
  mshfix --version

Automatic mode detects, plans, heals and independently verifies before publishing.
It uses sibling mshcheck.exe by default; paths are relative to the current directory.
Missing output directories are created. No arguments retain the DATA/INI portable mode.

Automatic output: --msh-name selects one ordinary filename (.msh, case-insensitive).
Default: <source stem>_fixed.msh in output-dir. no_changes returns the source mesh.

Automatic success keeps only the final MSH and mshfix_report.json by default.
--keep-temp retains this run's detection, plan, verification and log files.
Verify uses the embedded report context; optional detection/plan must match it.

Automatic mode prints a concise English summary; failures go once to stderr.
plan/heal/verify/capabilities and the no-argument portable mode retain JSON output.

Heal options:
  --detector EXE             mshcheck 0.26.0
  --set-number NAME=VALUE    Override a GEO DefineNumber/ONELAB parameter (repeatable)
  --mesh-size-factor VALUE   Positive Gmsh mesh size multiplier (default 1)
  --keep-temp                Retain unique transactional work directories
```

### mdbms

```text
Usage:
  mdbms query --materials-library <path> [--id <id> | --name <keyword>]
  mdbms add --materials-library <path> --input <path>
  mdbms update --materials-library <path> --id <id> --input <path>
  mdbms delete --materials-library <path> --id <id>
  mdbms fit --input <path>
```

### mshfix capabilities --json

```text
{"coordinateUnits":"dim-only output; dim-only and version=1 input; no assumed scale","crashRecovery":true,"decisionManifestSchemaVersion":"1.1","detector":{"acceptedChecks":["mesh","all"],"requiredCheck":"mesh","successSchemaVersion":"1.8","version":"0.26.0"},"dimensions":["surface","volume_boundary","tetrahedral_preservation"],"geometryKernels":["BuiltInLinear","OpenCASCADE","GEO"],"gmshVersion":"4.11.1","mixedVolumeCadRepair":"BuiltInLinear normalization or proved GEO surface remeshing","outputMesh":{"contiguousNumbering":true,"elementTypes":["point","line","triangle","tetrahedron"],"encoding":"ASCII","format":"2.2","formats":["2.2","4.1"],"linearOnly":true,"mixedFormat":"4.1"},"planSchemaVersion":"1.6","reportPublishedAsCommitMarker":true,"reportSchemaVersion":"1.6","schemaVersion":"1.6","sharedNodeTagVerification":true,"sourceMesh":{"elementTypes":["point","line","triangle","tetrahedron"],"encoding":"ASCII","formats":["2.2","4.1"],"linearOnly":true,"mixedRequiredFormat":"4.1","mixedRequiresCompleteEntitiesAndClassification":true},"strategies":["deduplicate_interface","fragment","merge","normalize_linear_topology","geo_remesh"],"tetrahedralOptimization":false,"tool":"mshfix","transactionalOutput":true,"validationGates":["input_hashes","detector_rerun","geo_baseline_semantics","cad_topology_repair","physical_groups","detector_postcheck","shared_nodetag_topology","no_unauthorized_component_merge","contiguous_msh22_numbering","output_parse","automatic_cad_normalization"],"verificationSchemaVersion":"1.6","version":"1.14.0"}
```
