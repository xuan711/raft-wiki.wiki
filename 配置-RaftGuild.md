# 配置-RaftGuild

创建公会的费用。

| 项目 | 内容 |
|---|---|
| 配置文件 | 服务器上的 `plugins/RaftGuild/config.yml`（出厂版本在代码仓库 `plugins-src/raft-guild/src/main/resources/config.yml`） |
| 生效方式 | 改完要**重启服务器**（配置文件不走 `/raft reload`；只有 Excel 表走 `/raft reload`） |
| 相关的表 | [表-guild.GuildLevel](表-guild.GuildLevel) |

## 选项

| 选项 | 大白话意思 | 默认值 | 可以填什么 | 改了会怎样 |
|---|---|---|---|---|
| `create-cost-coins` | 创建一个公会要花多少金币 | `5000` | 整数（金币） | 越大创建越贵 |

## 相关

- 看不懂的词见 [[术语表]]。
- 全部页面见 [[Home]]。
