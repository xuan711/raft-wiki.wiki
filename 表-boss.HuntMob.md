# 表-boss.HuntMob

管狩猎区里「杀哪种怪、每只算几点」。

## 基本信息

| 项目 | 内容 |
|---|---|
| Excel 文件 | `tables/Data/#boss.HuntMob.xlsx`（表名 `TbHuntMob`，当前 2 行数据） |
| 读取它的插件 | RaftBoss |
| 配置开关 | [配置-RaftBoss](配置-RaftBoss) |

## 怎么让改动生效

1. 改 Excel 并保存。
2. 导表：`scripts\export_tables.ps1 -DataOnly`（只改了数据）；加了新列或新表不加 `-DataOnly`，导出后还要关服、`scripts\build_plugins.ps1`、再开服。
3. 游戏里管理员输入 `/raft reload`，不用重启；读失败会保留旧表。

## 字段

| 字段名 | 大白话意思 | 填什么 | 例子 | 改了会怎样 |
|---|---|---|---|---|
| `id` | 行ID | 整数 | `1` | 这一列是这行的编号/名字，别的表或代码用它找这一行；改了，引用旧值的地方会找不到（导表报错或功能失效）。 |
| `hunt` | 狩猎ID | 文字，必须是 [表-boss.Hunt](表-boss.Hunt) 里已有的编号 | `cream_hunt` | 这一行属于哪个狩猎区。 |
| `mob` | 怪ID | 文字，必须是 [表-mob.Monster](表-mob.Monster) 里已有的编号 | `cream_zombie` | 杀哪种怪才计点。 |
| `points` | 击杀一只加几点 | 整数，1–100 | `1` | 杀一只加几点；数字越大凑够越快。 |

## 相关

- 表头三行的含义：第 1 行字段名、第 2 行类型、第 3 行中文注释，见 [[改表指南]]。
- 看不懂的词见 [[术语表]]。
- 全部表见 [[Home]]。
