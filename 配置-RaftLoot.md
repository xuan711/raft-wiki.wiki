# 配置-RaftLoot

哪些世界不按掉落表掉落。

| 项目 | 内容 |
|---|---|
| 配置文件 | 服务器上的 `plugins/RaftLoot/config.yml`（出厂版本在代码仓库 `plugins-src/raft-loot/src/main/resources/config.yml`） |
| 生效方式 | 改完要**重启服务器**（配置文件不走 `/raft reload`；只有 Excel 表走 `/raft reload`） |
| 相关的表 | [表-loot.Loot](表-loot.Loot) |

## 选项

| 选项 | 大白话意思 | 默认值 | 可以填什么 | 改了会怎样 |
|---|---|---|---|---|
| `skip-world-prefixes` | 这些前缀开头的世界不按 `#loot.Loot` 掉落（副本奖励走副本奖励表） | `["raftdungeon_"]` | 世界名前缀列表 | 去掉 `raftdungeon_` 后副本里的怪也会按掉落表掉落 |

## 相关

- 看不懂的词见 [[术语表]]。
- 全部页面见 [[Home]]。
