# 配置-RaftBattle

战斗状态：打怪或被怪打后算「战斗中」多久，以及战斗中能不能用指令。

| 项目 | 内容 |
|---|---|
| 配置文件 | 服务器上的 `plugins/RaftBattle/config.yml`（出厂版本在代码仓库 `plugins-src/raft-battle/src/main/resources/config.yml`） |
| 生效方式 | 改完要**重启服务器**（配置文件不走 `/raft reload`；只有 Excel 表走 `/raft reload`） |
| 相关的表 | 无 |

## 选项

| 选项 | 大白话意思 | 默认值 | 可以填什么 | 改了会怎样 |
|---|---|---|---|---|
| `battle-seconds` | 打怪或被怪打之后，算「战斗中」的秒数，每次命中刷新 | `10` | 正整数（秒） | 越大，战斗状态持续越久；占位符 `%raftbattle_in%` 在这段时间显示「是」 |
| `text-yes` | 占位符 `%raftbattle_in%` 在战斗中显示的文字 | `是` | 任意文字 | 只改显示 |
| `text-no` | 占位符不在战斗中显示的文字 | `否` | 任意文字 | 只改显示 |
| `block-commands` | 战斗中禁止使用的指令列表 | `[]` | 指令名列表，不带 `/`、不带命名空间，如 `[home, spawn, back]`；空 = 一条都不拦 | 填了的指令，战斗中用不了；空列表 = 不拦（待服主确认第 8 条） |
| `dungeon-world-prefix` | 这个前缀开头的世界（副本）永远不拦指令 | `raftdungeon_` | 世界名前缀 | 改了，别的前缀的世界才会免拦 |
| `battle-log-quit` | 战斗中下线时是否写一行日志 | `true` | true / false | true 会在日志里留下战斗中退出的记录 |

## 相关

- 看不懂的词见 [[术语表]]。
- 全部页面见 [[Home]]。
