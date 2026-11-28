# 配置-RaftMob

怪物系统的数量和节奏上限。怪物数值在表里。

| 项目 | 内容 |
|---|---|
| 配置文件 | 服务器上的 `plugins/RaftMob/config.yml`（出厂版本在代码仓库 `plugins-src/raft-mob/src/main/resources/config.yml`） |
| 生效方式 | 改完要**重启服务器**（配置文件不走 `/raft reload`；只有 Excel 表走 `/raft reload`） |
| 相关的表 | [表-mob.MobSkill](表-mob.MobSkill)、[表-mob.Monster](表-mob.Monster) |

> 注意：服务器上这两个插件的 `config.yml` 和出厂版本不完全一样（以前改过），新加的选项按默认值生效；想改就把对应行加进服务器上的文件。

## 选项

| 选项 | 大白话意思 | 默认值 | 可以填什么 | 改了会怎样 |
|---|---|---|---|---|
| `max-mobs` | 全服 raft-mob 怪的上限，超过时不再生成 | `300` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |
| `skill-pass-ticks` | 所有怪共用一个技能定时器的间隔 | `10` | 整数（tick），不低于 10 | 按「大白话意思」改；改完重启服务器生效 |
| `max-skills-per-pass` | 每轮最多开始施放多少个技能，其余下一轮再放 | `40` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |
| `max-pending-effects` | 前摇和延迟效果同时存在的上限，超出时技能被跳过 | `200` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |
| `active-range` | 玩家在多少格内，怪才放技能 | `48` | 数字（格） | 越大越远的怪也放技能，越吃服务器 |
| `max-summoned-per-mob` | 每只怪最多同时召唤多少只 | `10` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |
| `particle-ring` | RaftEngine 已经画了地面预警圈时，是否仍画红色粒子圈 | `false` | true / false | true = 两种都画 |

## 相关

- 看不懂的词见 [[术语表]]。
- 全部页面见 [[Home]]。
