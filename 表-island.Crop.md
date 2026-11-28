# 表-island.Crop

管作物离线补长和补种：每阶段几秒、最多补几小时、补种用哪种种子。

## 基本信息

| 项目 | 内容 |
|---|---|
| Excel 文件 | `tables/Data/#island.Crop.xlsx`（表名 `TbCrop`，当前 8 行数据） |
| 读取它的插件 | RaftIsland |
| 配置开关 | [配置-RaftIsland](配置-RaftIsland) |

## 怎么让改动生效

1. 改 Excel 并保存。
2. 导表：`scripts\export_tables.ps1 -DataOnly`（只改了数据）；加了新列或新表不加 `-DataOnly`，导出后还要关服、`scripts\build_plugins.ps1`、再开服。
3. 游戏里管理员输入 `/raft reload`，不用重启；读失败会保留旧表。

## 字段

| 字段名 | 大白话意思 | 填什么 | 例子 | 改了会怎样 |
|---|---|---|---|---|
| `material` | 作物方块(原版 Material 名) | 文字 | `WHEAT` | 作物方块的原版名（如 WHEAT、CARROTS）。 |
| `name` | 中文名 | 文字 | `小麦` | 只影响显示文字或备注，不影响玩法。 |
| `stage_seconds` | 离线时每长一阶段要几秒 | 整数，1–86400 | `60` | 离线时每长一阶段要几秒；越小补得越快。 |
| `max_hours` | 离线最多补几小时(0=不补) | 整数，0–168 | `12` | 离线最多补几小时，0 = 不补。 |
| `needs_farmland` | 下面必须是耕地 | 是 / 否（True / False） | `True` | 是 = 下面不是耕地就不补。 |
| `replant_item` | 收割补种用的种子: 物品表ID或原版名, 空=不补种 | 文字 | `WHEAT_SEEDS` | 收割后自动补种扣的种子；空 = 不补种。 |

## 相关

- 表头三行的含义：第 1 行字段名、第 2 行类型、第 3 行中文注释，见 [[改表指南]]。
- 看不懂的词见 [[术语表]]。
- 全部表见 [[Home]]。
