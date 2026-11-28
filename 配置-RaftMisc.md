# 配置-RaftMisc

电梯和自动拾取在哪些世界生效。电梯方块和公告在表里。

| 项目 | 内容 |
|---|---|
| 配置文件 | 服务器上的 `plugins/RaftMisc/config.yml`（出厂版本在代码仓库 `plugins-src/raft-misc/src/main/resources/config.yml`） |
| 生效方式 | 改完要**重启服务器**（配置文件不走 `/raft reload`；只有 Excel 表走 `/raft reload`） |
| 相关的表 | [表-misc.Announcement](表-misc.Announcement)、[表-misc.Elevator](表-misc.Elevator) |

## 选项

| 选项 | 大白话意思 | 默认值 | 可以填什么 | 改了会怎样 |
|---|---|---|---|---|
| `elevator-worlds` | 电梯生效的世界 | `["bskyblock_world", "resource_world"]` | 世界名列表 | 资源世界建好后保留 `resource_world` 即可 |
| `autopickup-enabled` | 挖方块的掉落是否直接进挖的人的背包 | `true` | true / false | false = 总开关关掉 |
| `autopickup-worlds` | 自动拾取生效的世界 | `["bskyblock_world"]` | 世界名列表 | 现在只有空岛世界；想让资源世界也生效要加上 |

## 相关

- 看不懂的词见 [[术语表]]。
- 全部页面见 [[Home]]。
