# 配置-RaftStack

同种怪和掉落物的堆叠规则（照旧服 RoseStacker 的做法）。没有表。

| 项目 | 内容 |
|---|---|
| 配置文件 | 服务器上的 `plugins/RaftStack/config.yml`（出厂版本在代码仓库 `plugins-src/raft-stack/src/main/resources/config.yml`） |
| 生效方式 | 改完要**重启服务器**（配置文件不走 `/raft reload`；只有 Excel 表走 `/raft reload`） |
| 相关的表 | 无 |

## 选项

| 选项 | 大白话意思 | 默认值 | 可以填什么 | 改了会怎样 |
|---|---|---|---|---|
| `mobs.enabled` | 是否开启怪物堆叠 | `true` | true / false | 按「大白话意思」改；改完重启服务器生效 |
| `mobs.types` | 哪些生物能堆叠（旧服的 39 种） | （39 项，见文件） | 原版实体名列表 | 加/减种类就改能堆叠的范围 |
| `mobs.max-stack-size` | 一堆最多多少只 | `128` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |
| `mobs.merge-radius` | 多少格内的同种怪合并 | `5` | 数字（格） | 按「大白话意思」改；改完重启服务器生效 |
| `mobs.instant-stack` | 新刷出的怪是否立刻合并 | `true` | true / false | 按「大白话意思」改；改完重启服务器生效 |
| `mobs.scan-interval` | 多久重新扫描一次玩家周围的怪来合并 | `100` | 整数（tick） | 按「大白话意思」改；改完重启服务器生效 |
| `mobs.max-per-scan` | 每次扫描最多看多少只怪 | `300` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |
| `mobs.kill-whole-stack-causes` | 这些死因会整堆一起死（否则虚空会无限重生） | `["VOID", "WORLD_BORDER"]` | 死因名列表 | 按「大白话意思」改；改完重启服务器生效 |
| `mobs.display-tags` | 名字后面是否带 ×N | `true` | true / false | 按「大白话意思」改；改完重启服务器生效 |
| `mobs.skip-equipped` | 穿或拿了东西的怪是否不堆叠 | `true` | true / false | 按「大白话意思」改；改完重启服务器生效 |
| `items.enabled` | 是否开启掉落物合并 | `true` | true / false | 按「大白话意思」改；改完重启服务器生效 |
| `items.merge-radius` | 多少格内的掉落物合并 | `2.5` | 数字（格） | 按「大白话意思」改；改完重启服务器生效 |
| `items.scan-interval` | 掉落物扫描间隔 | `20` | 整数（tick） | 按「大白话意思」改；改完重启服务器生效 |
| `items.max-per-scan` | 每次最多看多少个掉落物 | `400` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |
| `items.display-tags` | 掉落物是否显示堆叠数 | `true` | true / false | 按「大白话意思」改；改完重启服务器生效 |
| `disabled-worlds` | 这些世界里什么都不堆叠 | `[]` | 世界名列表 | 按「大白话意思」改；改完重启服务器生效 |
| `disabled-world-prefixes` | 这些前缀开头的世界什么都不堆叠 | `["raftdungeon_"]` | 世界名前缀列表 | 副本 `raftdungeon_` 永远在里面 |

## 相关

- 看不懂的词见 [[术语表]]。
- 全部页面见 [[Home]]。
