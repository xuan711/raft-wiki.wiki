# 配置-RaftDungeon

副本的场次上限、卡顿控制、组队和重连参数。副本规则和数值在表里。

| 项目 | 内容 |
|---|---|
| 配置文件 | 服务器上的 `plugins/RaftDungeon/config.yml`（出厂版本在代码仓库 `plugins-src/raft-dungeon/src/main/resources/config.yml`） |
| 生效方式 | 改完要**重启服务器**（配置文件不走 `/raft reload`；只有 Excel 表走 `/raft reload`） |
| 相关的表 | [表-dungeon.Dungeon](表-dungeon.Dungeon)、[表-dungeon.Reward](表-dungeon.Reward)、[表-dungeon.Wave](表-dungeon.Wave) |

## 选项

| 选项 | 大白话意思 | 默认值 | 可以填什么 | 改了会怎样 |
|---|---|---|---|---|
| `timezone` | 每日次数按这个时区的 0 点重置 | `Asia/Shanghai` | 时区名 | 改了，次数几点重置就跟着变 |
| `max-instances` | 最多同时进行的场次（世界名 `raftdungeon_1..N`） | `4` | 正整数 | 越大同时能开的副本越多，也越吃服务器 |
| `load-interval-ticks` | 两次加载世界之间至少隔多少 tick | `20` | 正整数（tick） | 越大越不卡，但开副本越慢 |
| `max-arena-chunks` | 一个场次最多保持加载多少区块（出生点和刷怪点周围） | `49` | 正整数 | 越大越吃服务器 |
| `max-alive-mobs` | 一个场次里同时活着的怪最多多少只 | `30` | 正整数 | 越大场面越热闹，也越卡 |
| `spawn-per-pass` | 每个场次每轮（每 10 tick）最多刷几只怪 | `8` | 正整数 | 越大刷怪越快 |
| `party-max-size` | 队伍人数上限 | `4` | 正整数 | 改了，队伍最多多少人 |
| `invite-seconds` | 组队邀请有效的秒数 | `60` | 正整数（秒） | 超时邀请失效 |
| `reconnect-seconds` | 掉线后保留位置的秒数 | `120` | 正整数（秒） | 越大，掉线后越晚被踢出这场 |
| `end-seconds` | 通关后多少秒送回 | `10` | 正整数（秒） | 越大，通关后停留越久 |
| `difficulty` | 场次世界的难度 | `normal` | peaceful / easy / normal / hard | 影响怪的伤害 |
| `view-distance` | 场次世界的视距 | `4` | 正整数（区块） | 越小越不卡 |
| `allow-pvp` | 场次世界里能否玩家互打 | `false` | true / false | false = 不能互打 |

## 相关

- 看不懂的词见 [[术语表]]。
- 全部页面见 [[Home]]。
