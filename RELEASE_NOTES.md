# BenchScanHK 0.9.41（空洞骑士）— 修复临时长椅死亡后重生异常

## 本次更新

- **修复临时长椅死亡后无法正常重生**：原版 `Bench Control` 在临时长椅休息时会把克隆体标记 `BenchScan Placed Bench (Bench)`（`respawnType=1`）写入存档复活点，导致死亡后角色重生异常、角色不可见或 ESC 暂停失效。现在 `PlacedBenchManager.RepairCloneRespawnMarker()` 会在每帧维护阶段检测该异常复活点，并自动修正为常驻标记 `BenchScan Placed Bench`（`respawnType=0`），随后节流保存。
- **兼容保留**：0.9.40 的临时长椅原版重生路径、角色站立点、离屏兜底修复，以及更早版本的长椅抽屉、地图图钉、手柄支持与光标修复全部保留。

## 下载文件

| 文件 | 说明 |
| --- | --- |
| `BenchScanHK-0.9.41-HK.zip` | 完整包：BepInEx + 插件 + 预览图 + 一键安装/卸载脚本 |
| `BenchScanHK-0.9.41-plugin-only.zip` | 仅插件包：已有 BepInEx 5.4.x 时使用 |
| `SHA256SUMS-0.9.41.txt` | 三个文件的 SHA256 校验值 |

两个压缩包内均附带完整详细的 `安装说明.txt`（含手柄操作验证与故障排查、通用前置、完整包一键/手动安装、仅插件包安装、卸载与选包说明）。

## 验证

- Release 构建 0 警告 0 错误；`BenchScanHK.dll` 388,608 字节，SHA-256 `83711816F98444B2DD010AF8CB1A81B6CDBE1E82433B7E3A56C532AD78CD37C3`。
- 49 个固定长椅全量传送：49/49 PASS，0 FAIL。
- 临时长椅放置与传送：PASS，落地后 `ui=PLAYING`、`gs=PLAYING`、`heroActive=True`、`respawn=Room_Tram/BenchScan Placed Bench type=0`。
- 灵魂沼地临时长椅死亡重生回归：`death-final PASS`；日志确认 `Repaired placed-bench clone respawn marker ... (type 0)`，无 Error / MISSING / -20000。
- 玩家安装流程模拟复测：完整包 `一键安装.bat` 装到纯净游戏目录后，后台传送测试 49/49 PASS，临时长椅 PASS。

## 兼容性

- 测试环境：Hollow Knight 1.5.78.11833（便携版）与 1.5.12620
- 前置：BepInEx 5.4.x（已包含在完整包内）
- 旧版本 0.9.40 / 0.9.39 / 0.9.38 / 0.9.37 / 0.9.34 / 0.9.33 / 0.9.31 / 0.9.30 / 0.9.28 等继续保留