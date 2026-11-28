# 配置-RaftDaily

签到和在线奖励的时区、防挂机时间。奖励内容在表里。

| 项目 | 内容 |
|---|---|
| 配置文件 | 服务器上的 `plugins/RaftDaily/config.yml`（出厂版本在代码仓库 `plugins-src/raft-daily/src/main/resources/config.yml`） |
| 生效方式 | 改完要**重启服务器**（配置文件不走 `/raft reload`；只有 Excel 表走 `/raft reload`） |
| 相关的表 | [表-daily.OnlineReward](表-daily.OnlineReward)、[表-daily.SignIn](表-daily.SignIn) |

> 注意：服务器上这两个插件的 `config.yml` 和出厂版本不完全一样（以前改过），新加的选项按默认值生效；想改就把对应行加进服务器上的文件。

## 选项

| 选项 | 大白话意思 | 默认值 | 可以填什么 | 改了会怎样 |
|---|---|---|---|---|
| `timezone` | 用哪个时区算「新的一天」 | `Asia/Shanghai` | 时区名，如 `Asia/Shanghai` | 改了，每天几点换天就跟着变；0 点前后的玩家次数、奖励会被重新归类 |
| `afk-minutes` | 连续多少分钟没有动作（移动/转视角、聊天、交互、攻击、放挖方块），就不再累计在线时间 | `5` | 整数（分钟）；0 = 不检测 | 越小，挂机越快被判定不在线；0 = 挂机也算在线 |

## 相关

- 看不懂的词见 [[术语表]]。
- 全部页面见 [[Home]]。
