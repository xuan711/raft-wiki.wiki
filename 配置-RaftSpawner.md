# 配置-RaftSpawner

刷怪装置的数量上限和定时器节奏。装置本身在表里。

| 项目 | 内容 |
|---|---|
| 配置文件 | 服务器上的 `plugins/RaftSpawner/config.yml`（出厂版本在代码仓库 `plugins-src/raft-spawner/src/main/resources/config.yml`） |
| 生效方式 | 改完要**重启服务器**（配置文件不走 `/raft reload`；只有 Excel 表走 `/raft reload`） |
| 相关的表 | [表-spawner.Spawner](表-spawner.Spawner) |

## 选项

| 选项 | 大白话意思 | 默认值 | 可以填什么 | 改了会怎样 |
|---|---|---|---|---|
| `max-per-island` | 每个岛最多放几台装置（所有种类合计） | `5` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |
| `tick-interval` | 刷怪定时器每隔多少 tick 跑一次 | `20` | 整数（tick），不低于 10 | 按「大白话意思」改；改完重启服务器生效 |
| `max-per-run` | 每轮最多检查几台装置，其余下一轮 | `50` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |

## 相关

- 看不懂的词见 [[术语表]]。
- 全部页面见 [[Home]]。
