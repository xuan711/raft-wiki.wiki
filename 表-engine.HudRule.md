# 表-engine.HudRule

管金币/点券等 HUD 在哪些世界、什么权限下显示。

## 基本信息

| 项目 | 内容 |
|---|---|
| Excel 文件 | `tables/Data/#engine.HudRule.xlsx`（表名 `TbHudRule`，当前 3 行数据） |
| 读取它的插件 | RaftEngine |
| 配置开关 | [配置-RaftEngine](配置-RaftEngine) |

## 怎么让改动生效

1. 改 Excel 并保存。
2. 导表：`scripts\export_tables.ps1 -DataOnly`（只改了数据）；加了新列或新表不加 `-DataOnly`，导出后还要关服、`scripts\build_plugins.ps1`、再开服。
3. 游戏里管理员输入 `/raft reload`，不用重启；读失败会保留旧表。

## 字段

| 字段名 | 大白话意思 | 填什么 | 例子 | 改了会怎样 |
|---|---|---|---|---|
| `id` | 行ID | 整数 | `1` | 这一列是这行的编号/名字，别的表或代码用它找这一行；改了，引用旧值的地方会找不到（导表报错或功能失效）。 |
| `hud` | BetterHud 的 hud 名(raftengine_ 开头的文件里定义) | 文字 | `raftengine_wallet` | BetterHud 的 HUD 名（定义在 `raftengine_` 开头的文件里）；写错这行不生效。 |
| `worlds` | 生效的世界: *=全部; prefix:前缀=按世界名前缀; 多个用;分隔; 前面加!表示排除(例 *;!prefix:raftdungeon_) | 文字 | `*;!prefix:raftdungeon_` | 生效世界：`*` 全部；`prefix:前缀` 按世界名前缀；多个用 `;`；前面加 `!` 排除。 |
| `permission` | 需要的权限,空=所有人 | 文字 | （现有数据里留空） | 需要的权限节点；空 = 所有人都能用。填了的话，没有这个权限的玩家用不了。 |
| `default_on` | 玩家默认是否显示 | 是 / 否（True / False） | `True` | 切换这个开关；是/否对应的效果见「大白话意思」。 |

## 相关

- 表头三行的含义：第 1 行字段名、第 2 行类型、第 3 行中文注释，见 [[改表指南]]。
- 看不懂的词见 [[术语表]]。
- 全部表见 [[Home]]。
