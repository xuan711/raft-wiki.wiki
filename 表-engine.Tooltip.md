# 表-engine.Tooltip

管物品提示框样式：每个稀有度用什么底图和边框。

## 基本信息

| 项目 | 内容 |
|---|---|
| Excel 文件 | `tables/Data/#engine.Tooltip.xlsx`（表名 `TbTooltip`，当前 5 行数据） |
| 读取它的插件 | RaftEngine |
| 配置开关 | [配置-RaftEngine](配置-RaftEngine) |

## 怎么让改动生效

1. 改 Excel 并保存。
2. 导表：`scripts\export_tables.ps1 -DataOnly`（只改了数据）；加了新列或新表不加 `-DataOnly`，导出后还要关服、`scripts\build_plugins.ps1`、再开服。
3. 游戏里管理员输入 `/raft reload`，不用重启；读失败会保留旧表。
4. 涉及图片、模型、声音文件时，还要执行 `/raftengine pack build`，玩家下次进服收到新资源包。

## 字段

| 字段名 | 大白话意思 | 填什么 | 例子 | 改了会怎样 |
|---|---|---|---|---|
| `id` | 样式ID(小写字母数字下划线) | 文字 | `common` | 这一列是这行的编号/名字，别的表或代码用它找这一行；改了，引用旧值的地方会找不到（导表报错或功能失效）。 |
| `rarity` | 作为哪一档稀有度的默认样式(1-5),0=只供手动指定 | 整数，0–5 | `1` | 作为哪一档稀有度的默认样式；0 = 只供手动指定。 |
| `background` | assets/tooltip/下的底图(不含.png,9宫格) | 文字 | `common_bg` | `assets/tooltip/` 下的底图（9 宫格，不含 .png）。 |
| `frame` | assets/tooltip/下的边框图(不含.png) | 文字 | `common_frame` | `assets/tooltip/` 下的边框图（不含 .png）。 |

## 相关

- 表头三行的含义：第 1 行字段名、第 2 行类型、第 3 行中文注释，见 [[改表指南]]。
- 看不懂的词见 [[术语表]]。
- 全部表见 [[Home]]。
