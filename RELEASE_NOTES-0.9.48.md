# BenchScanHK 0.9.48（空洞骑士）— 修复悬空临时长椅导致的反复死档

## 本次更新

- **版本号升级到 0.9.48**：针对 0.9.47 仍反复出现的“在临时长椅处下线后重进卡死/持续下坠/重启仍复发”做了真正的代码修复。DLL 文件版本 `0.9.48.0`，插件日志版本 `0.9.48`。
- **根因**：0.9.47 放置临时长椅时未校验角色脚下是否有 Terrain 地面，找不到地面会回退到主角高度，把悬空临时椅写进 `placed-bench-slot-N.json`；读档时原版 `HeroController.Respawn()` 向下 10 格找不到地面落到 x≈0 空点，坠进虚空后又把该无地面点写成 `hazardRespawnLocation`，于是每次读档都在同一位置循环下坠。
- **放置阶段硬校验**：要求角色 `onGround` 且脚下 1.35~4 格/向下 10 格真实命中 Terrain 地面；半空、跳跃/下落/冲刺、移动平台或可消失平台等无地面位置会被拒绝并提示「当前位置下方没有可站立的地面，无法放置临时长椅。请站到实地上再试。」，不生成 clone、不写 Current / `placed-bench-slot-N.json` / 索引行。
- **读档 / 保存前校验**：`SanitizeRespawnBeforeHeroRespawn` 与 `SanitizeRespawnBeforeSave` 会检查临时长椅 marker 下方 10 格是否有 Terrain；悬空旧记录自动归档为 `placed-bench-slot-N.json.invalid-yyyyMMdd-HHmmss-fff`，销毁悬空占位/临时椅、清索引行，并恢复到当前房间真实长椅（如 `Room_Tram/RestBench`）或安全椅 `Fungus1_37/RestBench`，进入游戏后自动补存。
- **运行中坠落 / hazard 循环兜底**：新增 `MonitorUnsafeFallLoop`，检测持续下坠、hazard 锚点下方无 Terrain、短时间反复回到不安全 hazard 点；触发 `Fall-loop recovery triggered ...` 后立即重定向安全重生点、清 hazard / `disablePause` / `atBench`、恢复 gravity/input 并保存。
- **切槽与 New Game**：切存档槽时旧持久 marker 立即改名 `BenchScan Placed Bench (stale)` 失活并去重，保证同一时刻只有 1 个 canonical marker；同槽新建游戏时旧 placed-bench 记录归档为 `.newgame-<时间>` 并清空 Current / 占位 / 索引行。
- **文档**：`坏档与Bug说明.txt` 新增 0.9.48 死档根因、自动修复、日志关键词、情况 J/K 与「方法 1B：手动移走悬空临时长椅记录」；`安装说明.txt`、`下载安装说明`、`README.md`、`CHANGELOG.txt` 同步更新。
- **实测**：真实游戏 + 干净 BepInEx 测试环境 R1~R8 全部 PASS（悬空放置拒绝；0.9.47 悬空旧档冷启动恢复 + 二次冷启动稳定；正常临时椅坐下保存冷启动；临时椅死亡重生；运行中坠落循环恢复；双槽来回切换；同槽 New Game 清理；0.9.45 旧 type1 坏档回归）。Release 构建 0 警告 0 错误。

## 下载文件

| 文件 | 说明 | 字节数 | SHA-256 |
| --- | --- | ---: | --- |
| `BenchScanHK-0.9.48-HK.zip` | 完整包：BepInEx + 插件 + 预览图 + 一键安装/卸载脚本 + 坏档与Bug说明 | 67,963,239 | `95777ADB9C4F8F36B5DC88F18FC87C2E20964EC33ADF2BB27E391B31509A54DC` |
| `BenchScanHK-0.9.48-plugin-only.zip` | 仅插件包：已有 BepInEx 5.4.x 时使用，附安装说明与坏档与Bug说明 | 476,215 | `157F8914BE4689435612A2779E13437E2A0B66240DAA1B8B9873DDC0DA4F1C0F` |
| `SHA256SUMS-0.9.48.txt` | 两个 ZIP 与包内 DLL 的 SHA256 校验值 | 303 | `7F0819831960E284D570D715DCDAF339BE5D3524B5C41E4D4240B0AAC9DF1775` |

## 验证

- Release 构建（`dotnet build -c Release`）0 警告 0 错误。
- `BenchScanHK.dll` 417,280 字节，SHA-256 `C9932662FB8CF72B3E13E901C42849B7EAE227AD89F52EBB82FF9B911602CBAF`，文件版本 `0.9.48.0`，产品版本 `0.9.48`。
- 两个 ZIP `testzip()` 通过；完整包 93 个条目、仅插件包 4 个条目；包内 DLL、安装说明、坏档与Bug说明校验通过。
- 测试环境已还原为基线插件（BenchScanHK.dll SHA-256 `045FE92DD094DA05CD5216B2CAB35A1E238F10611485962846876AE59EB235F0`）、基线 config 与 save；探针源码已从 `.bak` 还原并重建。

## 兼容性

- 测试环境：Hollow Knight 1.5.78.11833（便携版）与 1.5.12620
- 前置：BepInEx 5.4.x（已包含在完整包内）
- 旧版本 0.9.47 / 0.9.46 / 0.9.45 / 0.9.44 / 0.9.42 / 0.9.41 / 0.9.40 / 0.9.39 / 0.9.38 / 0.9.37 / 0.9.34 / 0.9.33 / 0.9.31 / 0.9.30 / 0.9.28 等继续保留

## 修复与反馈

遇到临时长椅卡死/坏档（尤其是读档后从半空下坠、反复闪回、重启复发），先看随包 `坏档与Bug说明.txt` 第五节方法 1：备份存档与配置后升级 0.9.48 读取等待 3~10 秒；若仍异常，用方法 1B 把 `saves\placed-bench-slot-N.json` 改名 `.bak` 后再读。仍无法解决请到 B 站搜索 / 私信「浮生半日真君」，带上游戏版本、BenchScanHK 版本、BepInEx 版本、出问题前临时长椅场景、`BepInEx\LogOutput.log`、`BepInEx\config\BenchScan\` 打包、坏档备份 `userN.dat`（私信，不要公开发原档）、已尝试方法与截图。
