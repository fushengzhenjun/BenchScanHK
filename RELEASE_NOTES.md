# BenchScanHK 0.9.45（空洞骑士）— 修复临时长椅下线后上线卡死/坏档

## 本次更新

- **修复在临时长椅处下线后上线卡死/坏档**：此前临时长椅记录写在全局文件 `BepInEx\config\BenchScan\placed_bench.json`，不区分存档槽；多存档或场景错位时旧记录会被错误套用到当前存档，而恢复逻辑见到 `HasPlaced=true` 就提前返回，其余修复又要求 `respawnScene == 当前场景`。存档复活点指向失效的 `BenchScan Placed Bench` / `BenchScan Placed Bench (Bench)`（`type=1`）时，`HeroController.Respawn()` 中断，角色停在 `(-20000, 20000)`、`disablePause=true`，暂停和菜单全部打不开（玩家反馈的“临时椅子处下线，再上线全卡住”）。
  - 临时长椅记录改为按存档槽保存为 `BepInEx\config\BenchScan\saves\placed-bench-<槽位>.json`；旧的全局 `placed_bench.json` 只收编与当前存档匹配的记录，迁移后改名为 `placed_bench.json.migrated-<时间>`，不匹配则忽略。
  - `PlacedBenchRespawnRecovery` 只处理当前存档确实匹配临时长椅记录的坏档，场景加载时恢复到当前场景真实重生点（优先 `RestBench` / `Start`）。
  - 新增 `PlacedBenchRespawnGuard`（Harmony）：在 `HeroController.Respawn()` 与 `GameManager.SaveGame()` 前把不可用的临时长椅复活点规范为有效复活点（canonical / type 0 或改到当前房间真实 RespawnMarker）。
- **修复恢复结果不落盘**：加载帧恢复完内存后不再因提前返回而跳过自动保存；进入 PLAYING 后会补存一次（日志 `Saved recovered orphaned placed-bench respawn.`），再次读档不会复发。
- **清理无效临时长椅索引行**：扫描器忽略名字为临时长椅占位标记的 clone（不再扫出 `New bench: BenchScan Placed Bench (Bench)` 垃圾行）；目标为临时长椅但当前存档槽没有记录时取消传送并移除对应失效索引行；切换存档后自动同步当前槽位的临时长椅记录。
- **兼容保留**：0.9.44 的英文旧条目过滤、区域代码中文映射与损坏固定表恢复，0.9.43 的到达窗口暂停/背包修复，0.9.42 的缺配置坏档修复，以及更早版本的克隆复活标记、原版重生路径、长椅抽屉、地图图钉、手柄与光标修复全部保留。

## 下载文件

| 文件 | 说明 |
| --- | --- |
| `BenchScanHK-0.9.45-HK.zip` | 完整包：BepInEx + 插件 + 预览图 + 一键安装/卸载脚本（67,939,547 字节） |
| `BenchScanHK-0.9.45-plugin-only.zip` | 仅插件包：已有 BepInEx 5.4.x 时使用（457,862 字节） |
| `SHA256SUMS-0.9.45.txt` | 两个 ZIP 与包内 DLL 的 SHA256 校验值 |

两个压缩包内均附带完整详细的 `安装说明.txt`（含前置、完整包一键/手动安装、仅插件包安装、验证、卸载与故障排查）。

## 验证

- Release 构建 0 警告 0 错误；`BenchScanHK.dll` 409,088 字节，SHA-256 `579D14C4058D6AB2A149454E4DA4ACF0B2F5D1C994F973B9D782E248B2E1CD7D`。
- 真实游戏 + 干净 BepInEx 环境实测（0.9.44 DLL 造坏档，0.9.45 DLL 读档）：
  - 复现：0.9.44 读取 clone 名 + `type=1` 坏档 FAIL（`disablePause=True hero=-20000,20000 marker=MISSING`，无法暂停）。
  - clone 名坏档：0.9.45 PASS，日志 `Orphaned placed-bench respawn recovered to Room_Tram/RestBench` + `Saved recovered orphaned placed-bench respawn.`，`user1.dat` 更新（`4BFA0725…` → `8B3B6EA5…`）；二次加载 PASS、无 `Orphaned` 行、存档不再变化。
  - `type=1` 坏档：0.9.45 PASS，同样恢复并落盘（`E5E233FC…` → `55A6B2CA…`）；二次加载 PASS、无复发。
  - 合法旧全局记录基线：PASS——收编为 `saves\placed-bench-slot-1.json`，旧文件归档为 `placed_bench.json.migrated-*`，索引 row 1 条，无 `New bench: BenchScan Placed Bench (Bench)` 垃圾行，暂停正常。
  - 坐临时长椅保存回归：PASS——日志 `Normalized placed-bench respawn before save: Fungus2_13/BenchScan Placed Bench type=0.`，`repair-check=True`。
- 测试环境已还原，正式存档 hash 保持 `9FC6B32E…` 不变。

## 兼容性

- 测试环境：Hollow Knight 1.5.78.11833（便携版）与 1.5.12620
- 前置：BepInEx 5.4.x（已包含在完整包内）
- 旧版本 0.9.44 / 0.9.42 / 0.9.41 / 0.9.40 / 0.9.39 / 0.9.38 / 0.9.37 / 0.9.34 / 0.9.33 / 0.9.31 / 0.9.30 / 0.9.28 等继续保留