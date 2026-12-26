# BenchScanHK 0.9.46（空洞骑士）— 版本号升级：安装说明新增临时长椅卡死/坏档紧急补救办法

## 本次更新

- **版本号升级到 0.9.46**：本次只更新版本号与安装说明，插件玩法 / 修复逻辑沿用 0.9.45，功能没有变化。DLL 文件版本 `0.9.46.0`，插件日志版本 `0.9.46`。
- **安装说明新增「五、临时长椅卡死/坏档紧急补救办法」**：`安装说明.txt` 中新增完整补救流程——
  - 先确认症状：此前在 BenchScan 的临时长椅处存档 / 退出，重进后角色卡住、ESC 暂停 / 背包打不开、地图停在临时椅子处。
  - 任何操作前先备份：强制退出游戏并暂停 Steam 云同步，备份 `AppData\LocalLow\Team Cherry\Hollow Knight\` 整个目录、`BepInEx\config\BenchScan\` 和 `BepInEx\LogOutput.log`。
  - 方法 1（首选）：升级 0.9.46 自动修复，读卡死存档等 3~10 秒，插件自动把复活点修回当前场景真实长椅并补存（日志 `Saved recovered orphaned placed-bench respawn.`）。
  - 方法 2：回滚到出问题前的 `userN.dat` 存档备份。
  - 方法 3：用存档编辑器把 `respawnScene`、`respawnMarkerName`、`respawnType` 改回原版固定长椅（附德特茅斯、温泉、石之圣所、布蕾塔示例）。
  - 方法 4：旧版 0.9.44 临时偏方（把 `placed_bench.json` 改名 `.bak` 后启动等 3~10 秒，成功立刻升级 0.9.46）。
  - 不要做的事，以及到 B 站「浮生半日真君」反馈时需要准备的文件清单。
- **下载安装说明补充 9.13 条目**：`下载安装说明.md` / `下载安装说明.txt` 增加简版入口，并指向 `安装说明.txt` 第五节。
- 已在用 0.9.45 且没有遇到坏档的玩家无需强制更新；需要留存或分享坏档修复步骤时下载 0.9.46 即可。
- 0.9.45 的核心修复全部保留：临时长椅记录按存档槽保存（`BepInEx\config\BenchScan\saves\placed-bench-<槽位>.json`）；旧的全局 `placed_bench.json` 只收编与当前存档匹配的记录并归档；`PlacedBenchRespawnGuard` 在 `HeroController.Respawn()` / `GameManager.SaveGame()` 前规范不可用的临时复活点；`PlacedBenchRespawnRecovery` 只处理当前存档匹配的坏档并补存；扫描器忽略临时长椅 clone；切换存档同步槽位记录。

## 下载文件

| 文件 | 说明 | 字节数 | SHA-256 |
| --- | --- | ---: | --- |
| `BenchScanHK-0.9.46-HK.zip` | 完整包：BepInEx + 插件 + 预览图 + 一键安装/卸载脚本 | 67,941,946 | `0D9FA086D71277422EFDD894395475AF1301FE8F88923E99EB0D00154E62BB94` |
| `BenchScanHK-0.9.46-plugin-only.zip` | 仅插件包：已有 BepInEx 5.4.x 时使用 | 459,562 | `67A549B326A28358D35E942C6F7165540D22F4CE3294A4F249E498C8647AD9EE` |
| `SHA256SUMS-0.9.46.txt` | 两个 ZIP 与包内 DLL 的 SHA256 校验值 | 303 | `BB11CE7F07FA28015CE19A22434972511F12B1A65CCBBC357B518B0A8C4B0AA2` |

两个压缩包内均附带升级后的 `安装说明.txt`，包含「五、临时长椅卡死/坏档紧急补救办法」。

## 验证

- Release 构建（`dotnet build -c Release --no-restore`）0 警告 0 错误。
- `BenchScanHK.dll` 409,088 字节，SHA-256 `8D623A61273733358CA5A15516A95CB8F212D0B3A1E40474D86C3027FB2B8151`，文件版本 `0.9.46.0`。
- 两个 ZIP `testzip()` 通过；完整包含 92 个条目、仅插件包含 3 个条目；两个包内 `安装说明.txt` 均含「五、临时长椅卡死/坏档紧急补救办法」和 `0.9.46`。
- 本次只改版本号常量和文档，未改玩法 / 修复逻辑；0.9.45 的真实游戏坏档恢复、旧记录迁移与坐临时长椅保存测试结果继续适用。

## 兼容性

- 测试环境：Hollow Knight 1.5.78.11833（便携版）与 1.5.12620
- 前置：BepInEx 5.4.x（已包含在完整包内）
- 旧版本 0.9.45 / 0.9.44 / 0.9.42 / 0.9.41 / 0.9.40 / 0.9.39 / 0.9.38 / 0.9.37 / 0.9.34 / 0.9.33 / 0.9.31 / 0.9.30 / 0.9.28 等继续保留

## 修复与反馈

如果坏档是按 `安装说明.txt` 第五节操作后仍未解决，请到 B 站搜索 / 私信「浮生半日真君」，带上：游戏版本、BenchScanHK 版本、BepInEx 版本、出问题前放置临时长椅的场景、`BepInEx\LogOutput.log`、`BepInEx\config\BenchScan\` 打包、坏档备份 `userN.dat`，以及已尝试的方法与截图。