# 塔科夫（三角洲版）显示物品价值和撤离总价值

SPT 5.0.0 客户端 mod：鼠标悬停看物品跳蚤价格、物品格子按每格价值分六档染色、右上角实时显示携带/撤离总价值。

在 [QuickSell 4.3.0 的 SPT 5.0 移植版](https://github.com/Crystalpiny/QuickSell-SPT-5.0BE)（原作 [TadMaj / Tarkov-QuickSell](https://github.com/TadMaj/Tarkov-QuickSell)）源码基础上重编译修改，适配当前客户端 `1.3.5.1.48982`。

> 测试环境：SPT 5.0.0 · EFT 1.3.5.1.48982 · BepInEx 6 IL2CPP

## 功能

- **悬停价格**：鼠标悬停在物品上约 0.2 秒后，工具提示会显示 `Flea market: ₽ …`。
- **格子按价值分级**：物品格子的背景和提示里的价格数字会一起染色。
- **六档颜色**：按 `物品总价 ÷ 占用格数` 计算；整把枪的配件和插槽内组件计入实例总价，弹药也按价格而不是穿深。
- **右上角总价值**：战局中显示「携带总价值 ₽ …」，离开战局后保留 25 秒并显示为「撤离总价值 ₽ …」。
- 只显示跳蚤价格，不显示商人价；QuickSell 原来的快速出售菜单和快捷键已关闭，只保留价值显示功能。

## 颜色门槛

| 每格价 | 颜色 | Hex |
|---:|---|---|
| 低于 5,000 | 灰 | `#9D9D9D` |
| 5,000 – 20,000 | 绿 | `#1EFF00` |
| 20,000 – 50,000 | 蓝 | `#0070DD` |
| 50,000 – 100,000 | 紫 | `#A335EE` |
| 100,000 – 250,000 | 金 | `#FFD700` |
| 250,000 及以上 | 红 | `#FF3333` |

格子背景使用约 0.42 的透明度，鼠标悬停时略微提亮。  
颜色门槛和配色在 `BepInEx/plugins/QuickSell/config.json` 的 `PriceTierThresholds` 和 `TierColors` 里改，改完重启游戏。

## 价格来源（重要）

QuickSell 服务端 `/quicksell/getFleaPrices` 返回的是 **当前 SPT 跳蚤 AI 挂单的单件价平均值**；有挂单时用挂单平均，没有挂单时退回 SPT 的基准价。测试时服务端日志：

```
5125 items from 55224 live offers (3719 live averages, 0 weapon bases, 1406 fallbacks)
```

SPT 离线端没有真实的 24 小时成交历史，所以这**不是严格的时间窗平均**，而是当前挂单均价（QuickSell 原本就把它叫 average flea price）。

## 安装

下载 Release 里的 `tarkov-delta-item-value-v4.3.0.zip`（或仓库根目录的压缩包），解压到包含 `EscapeFromTarkov.exe` 的 `Client.1.3.5.1.48982` 目录：

```
BepInEx/plugins/QuickSell/QuickSell.dll
BepInEx/plugins/QuickSell/config.json
BepInEx/config/com.blackhawk.quicksell.cfg
SPT_Runtime/user/mods/QuickSell/BlackHawk.QuickSell.Server.dll
```

客户端与服务端两半要一起安装。原版 QuickSell 的 README 和 LICENSE 也随压缩包附带。

## 相对 QuickSell 的修改

- 用客户端 48982 的 BepInEx / interop 重新编译客户端与服务端（上游写的是 47965），当前编译 0 错误。
- 修复 IL2CPP 下 `JToken.ToObject<T>()` 读取颜色配置时抛 `MethodInfoStoreGeneric` 异常；`PriceTierThresholds` / `TierColors` 改用手工读 JSON 数组。
- 阈值改为 0.5 / 2 / 5 / 10 / 25 万，颜色改为 灰 / 绿 / 蓝 / 紫 / 金 / 红。
- 新增 `TotalValueHud`：右上角显示装备、背包、胸挂、口袋、安全箱等全部随身物品的 QuickSell 聚合价；离开战局后显示「撤离总价值」25 秒。
- 新增 `BackgroundTierPatch`：用 `Resources.FindObjectsOfTypeAll<ItemView>()` 找到物品格，调用原版 `UpdateColor()` 后给 `ColorPanel.color` 上色，每 1.5 秒刷新；不依赖会被内联的 `ItemView.UpdateColor` Harmony 补丁。
- 关闭 QuickSell 的出售菜单、出售快捷键和商人价显示，避免误触或抢走 M 键。
- 服务端 DLL 未改，仍为 QuickSell 4.3.0；价格接口已验证能返回价格表。

## 验证情况

- 服务端：QuickSell 4.3.0 加载成功，`/quicksell/getFleaPrices` 返回 5125 项。
- 客户端：QuickSell 加载、5125 个价格缓存成功、HUD 注册成功；日志确认
  `color config loaded; thresholds=5000,20000,50000,100000,250000`，没有 QuickSell 相关错误；客户端正常加载到主菜单。
- **未做进战局的人工截图验证**。HUD、格子底色和悬停价格都已在主菜单加载成功；如果进去后颜色太亮/太暗或 HUD 位置挡住界面，可以改 `config.json` 或开 Issue。

## 卸载

删除以下三项即可恢复：

- `BepInEx/plugins/QuickSell/`
- `BepInEx/config/com.blackhawk.quicksell.cfg`
- `SPT_Runtime/user/mods/QuickSell/`

## 致谢与许可

- [Crystalpiny / QuickSell-SPT-5.0BE](https://github.com/Crystalpiny/QuickSell-SPT-5.0BE) — SPT 5.0 移植（MIT）
- [TadMaj / Tarkov-QuickSell](https://github.com/TadMaj/Tarkov-QuickSell) — 原作 QuickSell（MIT）
- 物品格子背景上色的做法参考了 [wangbofan / SPT-ItemInfo-TierColors](https://github.com/wangbofan/SPT-ItemInfo-TierColors)（MIT）里对 `ItemView.ColorPanel.color` 的设置。
- 许可全文见仓库 `LICENSE`；本仓库为修改版，与原作者及 Battlestate Games / SPT 官方无关。
