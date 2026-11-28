# 表-misc.Elevator

管电梯：哪种方块当电梯、上下两台最多隔几格。

## 基本信息

| 项目 | 内容 |
|---|---|
| Excel 文件 | `tables/Data/#misc.Elevator.xlsx`（表名 `TbElevator`，当前 1 行数据） |
| 读取它的插件 | RaftMisc |
| 配置开关 | [配置-RaftMisc](配置-RaftMisc) |

## 怎么让改动生效

1. 改 Excel 并保存。
2. 导表：`scripts\export_tables.ps1 -DataOnly`（只改了数据）；加了新列或新表不加 `-DataOnly`，导出后还要关服、`scripts\build_plugins.ps1`、再开服。
3. 游戏里管理员输入 `/raft reload`，不用重启；读失败会保留旧表。

## 字段

| 字段名 | 大白话意思 | 填什么 | 例子 | 改了会怎样 |
|---|---|---|---|---|
| `block` | 当电梯用的方块(原版 Material 名) | 文字 | `DAYLIGHT_DETECTOR` | 当电梯用的方块（原版名）。 |
| `max_gap` | 上下两个电梯之间最多隔几格 | 整数，1–64 | `20` | 上下两台电梯之间最多隔几格。 |

## 相关

- 表头三行的含义：第 1 行字段名、第 2 行类型、第 3 行中文注释，见 [[改表指南]]。
- 看不懂的词见 [[术语表]]。
- 全部表见 [[Home]]。
