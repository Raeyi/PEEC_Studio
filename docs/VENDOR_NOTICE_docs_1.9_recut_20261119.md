## docs_1.9.zip 同版重切通知（2026-11-19）

docs_1.9.zip 已重切（**同名覆盖，8→10 条目**），新增 **VENDOR_DELIVERY_SPEC.md（模块交付包规范）**，其余 9 件不变。新包指纹：

ZIP_SHA256 0e8996f5bc563afbc4cd258fb38695e1778b7c62c38be1efa7e01eb753f9a471

**新规范三件事，下次发版必须带：**
1. **delivery-acceptance.json**——SHA256 验收清单，覆盖模块安装目录全部文件（EXE/DLL/manifest/README/ERROR_CODES），平台逐件复核，任一不符不收；
2. **算例**——一套端到端可跑通的 consumed 输入 + 关键输出参考值（E2E 回归 + 红线数值一致性用），交付前必须本地跑通（退出码 0 + 参考值达标）；
3. **版本号 semver**——基于自己前一版递增（1.4.3 → 1.5.0/2.0.0，不许 1.4.3 → 3.0.0 跳大版本）；apiVersion 与 version 两条独立编号线，各自基于前版递增。

compact_em 3.0.0 本轮验收挂起（缺 1、2，且版本跳版）——补件重包后平台才收口 REPACK 第 4 轮。
