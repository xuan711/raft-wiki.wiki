# 配置-RaftBoss

Boss 血条范围、参与排名的最低伤害、无人 Boss 的清理时间。奖励数值在表里。

| 项目 | 内容 |
|---|---|
| 配置文件 | 服务器上的 `plugins/RaftBoss/config.yml`（出厂版本在代码仓库 `plugins-src/raft-boss/src/main/resources/config.yml`） |
| 生效方式 | 改完要**重启服务器**（配置文件不走 `/raft reload`；只有 Excel 表走 `/raft reload`） |
| 相关的表 | [表-boss.Hunt](表-boss.Hunt)、[表-boss.HuntMob](表-boss.HuntMob)、[表-boss.RankReward](表-boss.RankReward) |

## 选项

| 选项 | 大白话意思 | 默认值 | 可以填什么 | 改了会怎样 |
|---|---|---|---|---|
| `boss-bar-range` | 多少格内的玩家能看到 Boss 血条 | `50` | 正整数（格） | 越大，越远的玩家也看得到 |
| `min-damage-percent` | 玩家伤害至少占 Boss 最大血量的百分之几，才参与排名和领奖 | `1` | 数字（%） | 越大，路人越难上榜；越小，打一下也能拿奖 |
| `boss-idle-despawn-minutes` | Boss 周围一直没有玩家超过这么多分钟，就被清掉（不发奖） | `30` | 正整数（分钟） | 越小，没人的 Boss 消失得越快 |

## 相关

- 看不懂的词见 [[术语表]]。
- 全部页面见 [[Home]]。
