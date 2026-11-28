# 配置-RaftNpc

NPC 点击的合并间隔。NPC 动作在表里。

| 项目 | 内容 |
|---|---|
| 配置文件 | 服务器上的 `plugins/RaftNpc/config.yml`（出厂版本在代码仓库 `plugins-src/raft-npc/src/main/resources/config.yml`） |
| 生效方式 | 改完要**重启服务器**（配置文件不走 `/raft reload`；只有 Excel 表走 `/raft reload`） |
| 相关的表 | [表-npc.NpcAction](表-npc.NpcAction) |

## 选项

| 选项 | 大白话意思 | 默认值 | 可以填什么 | 改了会怎样 |
|---|---|---|---|---|
| `click-cooldown-ms` | 同一个玩家连点 NPC 的间隔小于这个值，只算一次 | `500` | 整数（毫秒） | Adyeshach 自己另有交互冷却 |

## 相关

- 看不懂的词见 [[术语表]]。
- 全部页面见 [[Home]]。
