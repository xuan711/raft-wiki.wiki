# 表-engine.Cue

管「表现提示」：一个提示 ID = 声音 + 粒子 + 标题 + 提示条 + Toast，其他玩法按 ID 调用。

## 基本信息

| 项目 | 内容 |
|---|---|
| Excel 文件 | `tables/Data/#engine.Cue.xlsx`（表名 `TbCue`，当前 10 行数据） |
| 读取它的插件 | RaftEngine |
| 配置开关 | [配置-RaftEngine](配置-RaftEngine) |

## 怎么让改动生效

1. 改 Excel 并保存。
2. 导表：`scripts\export_tables.ps1 -DataOnly`（只改了数据）；加了新列或新表不加 `-DataOnly`，导出后还要关服、`scripts\build_plugins.ps1`、再开服。
3. 游戏里管理员输入 `/raft reload`，不用重启；读失败会保留旧表。

## 字段

| 字段名 | 大白话意思 | 填什么 | 例子 | 改了会怎样 |
|---|---|---|---|---|
| `id` | 提示 ID（其他玩法按它调用） | 文字 | `enhance_success` | 这一列是这行的编号/名字，别的表或代码用它找这一行；改了，引用旧值的地方会找不到（导表报错或功能失效）。 |
| `sound` | 声音：原版声音名或资源包里的声音名，空 = 无声音 | 文字 | `entity.player.levelup` | 声音：原版声音名或资源包里的声音 ID；空 = 无声音。 |
| `fallback_sound` | 没装资源包的玩家听到的声音，空 = 同上一列 | 文字 | `entity.player.levelup` | 没装资源包的玩家听到的声音；空 = 同上一列。 |
| `volume` | 音量 | 小数，0–4 | `1` | 音量，0–4。 |
| `pitch` | 音调 | 小数，0.5–2 | `1.2` | 音调，0.5–2。 |
| `particle` | 原版粒子名，空 = 无 | 文字 | `happy_villager` | 原版粒子名；空 = 无。 |
| `count` | 粒子数量（超过 `max-particles-per-cue` 会被截断） | 整数，0–100 | `20` | 粒子数量，超过 `max-particles-per-cue` 会被截断。 |
| `title` | 屏幕标题，支持 `&` 颜色和 `{icon:id}`，空 = 无 | 文字 | `&6强化成功` | 屏幕标题文字，支持 `&` 颜色和 `{icon:id}`；空 = 无。 |
| `subtitle` | 副标题 | 文字 | `&a任务完成` | 副标题。 |
| `actionbar` | 物品栏上方的提示条文字 | 文字 | `&a任务完成` | 物品栏上方的提示条文字。 |
| `toast_item` | Toast 图标：物品表 ID 或原版物品名，空 = 不弹 Toast | 文字 | `NETHER_STAR` | Toast（右上角成就样式的提示）用的图标：物品表 ID 或原版名；空 = 不弹 Toast。 |
| `toast_text` | Toast 文字 | 文字 | `&e强化成功` | Toast 的文字。 |
| `totem` | 图腾动画用的物品（表头注释：暂时没用） | 文字 | （现有数据里留空） | 图腾动画用的物品。表头注释写明「暂时没用」，改了不会有效果。 |

## 相关

- 表头三行的含义：第 1 行字段名、第 2 行类型、第 3 行中文注释，见 [[改表指南]]。
- 看不懂的词见 [[术语表]]。
- 全部表见 [[Home]]。
