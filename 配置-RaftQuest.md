# 配置-RaftQuest

每日任务个数、通行证赛季和高级价格。任务和奖励在表里。

| 项目 | 内容 |
|---|---|
| 配置文件 | 服务器上的 `plugins/RaftQuest/config.yml`（出厂版本在代码仓库 `plugins-src/raft-quest/src/main/resources/config.yml`） |
| 生效方式 | 改完要**重启服务器**（配置文件不走 `/raft reload`；只有 Excel 表走 `/raft reload`） |
| 相关的表 | [表-quest.DailyQuest](表-quest.DailyQuest)、[表-quest.PassLevel](表-quest.PassLevel) |

## 选项

| 选项 | 大白话意思 | 默认值 | 可以填什么 | 改了会怎样 |
|---|---|---|---|---|
| `timezone` | 用哪个时区决定一天（和每日任务）何时更换 | `Asia/Shanghai` | 时区名 | 按「大白话意思」改；改完重启服务器生效 |
| `daily-count` | 每个玩家每天几个任务 | `3` | 1–7 | 改了，下一次抽任务才按新的数量 |
| `season` | 赛季编号 | `1` | 整数 | 换一个新编号，所有人的通行证经验、高级状态、领取记录从零开始，旧数据留在数据库里 |
| `premium-price` | 高级通行证的点券价格 | `500` | 整数（点券） | 按「大白话意思」改；改完重启服务器生效 |

## 相关

- 看不懂的词见 [[术语表]]。
- 全部页面见 [[Home]]。
