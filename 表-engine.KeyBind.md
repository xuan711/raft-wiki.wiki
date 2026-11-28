# 表-engine.KeyBind

管 20 个「引擎按键」：键位名、按下/松开触发什么动作、没装模组的玩家怎么触发。

## 基本信息

| 项目 | 内容 |
|---|---|
| Excel 文件 | `tables/Data/#engine.KeyBind.xlsx`（表名 `TbKeyBind`，当前 3 行数据） |
| 读取它的插件 | RaftEngine |
| 配置开关 | [配置-RaftEngine](配置-RaftEngine) |

## 怎么让改动生效

1. 改 Excel 并保存。
2. 导表：`scripts\export_tables.ps1 -DataOnly`（只改了数据）；加了新列或新表不加 `-DataOnly`，导出后还要关服、`scripts\build_plugins.ps1`、再开服。
3. 游戏里管理员输入 `/raft reload`，不用重启；读失败会保留旧表。
5. G 键快捷动作的按钮数据只在服务器启动时读，改了按钮要重启服务器（见 [配置-RaftEngine](配置-RaftEngine) 的 `quick-actions-pack`）。

> 手持菜单物品或 `/keys drop on` 时，Q 键要在这里加一行「退路 = 丢弃键 Q」才有效。

## 字段

| 字段名 | 大白话意思 | 填什么 | 例子 | 改了会怎样 |
|---|---|---|---|---|
| `slot` | 键位槽号(引擎按键 N) | 整数，1–20 | `1` | 键位槽号 1–20，对应玩家在控制界面里看到的「引擎按键 N」。 |
| `label` | 键位名(<=24字,给玩家看) | 文字 | `主菜单` | 只影响显示文字或备注，不影响玩法。 |
| `action` | 按下时执行的动作(engine.Action) | 文字，必须是 [表-engine.Action](表-engine.Action) 里已有的编号 | `open_main` | 改成另一个值就是换成另一条记录；写了表里没有的值，导表会失败。 |
| `fallback` | 没装模组的玩家怎么触发(每种退路只能一行) | 只能填：无、换手键F、潜行连按、快捷动作G、丢弃键Q（见 [枚举表](表-__enums__)） | `换手键F` | 没装模组的玩家怎么触发：换手键 F / 潜行连按 / 快捷动作 G / 丢弃键 Q / 无；每种退路只能出现在一行里。 |
| `desc` | 备注 | 文字 | `打开主菜单` | 只影响显示文字或备注，不影响玩法。 |
| `mode` | 触发方式:按下(默认)/松开/按住。按住/松开的键不能配退路 | 文字 | `按下` | 按下（默认）/ 松开 / 按住。按住和松开的键不能配退路。 |
| `release_action` | 松开时的动作(engine.Action),只给按住用,空=无 | 文字 | （现有数据里留空） | 松开时执行的动作（[表-engine.Action](表-engine.Action)），只给「按住」用；空 = 无。 |
| `modifier` | 组合键的修饰键:无(默认)/Ctrl/Shift/Alt/Ctrl+Shift/Ctrl+Alt/Shift+Alt | 文字 | `无` | 组合键的修饰键：无 / Ctrl / Shift / Alt / Ctrl+Shift / Ctrl+Alt / Shift+Alt。 |
| `hold_max` | 按住的最长秒数,超过服务端自动结束 | 整数，1–120 | `30` | 「按住」最长多少秒，超过服务端自动结束。 |

## 相关

- 表头三行的含义：第 1 行字段名、第 2 行类型、第 3 行中文注释，见 [[改表指南]]。
- 看不懂的词见 [[术语表]]。
- 全部表见 [[Home]]。
