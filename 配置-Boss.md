# 配置-Boss

Boss 血条、伤害排行发奖、区域狩猎。

## 表

### boss.Hunt（`#boss.Hunt.xlsx`）

管「区域狩猎」：玩家在某个区域里杀够指定怪的点数，就自动召唤一只 Boss 并全服公告。

| 字段 | 意思 | 填什么 |
|---|---|---|
| `id` | 狩猎ID | 文字 |
| `name` | 显示名 | 文字 |
| `world` | 世界名 | 文字 |
| `x1` | 区域角1 x | 整数 |
| `y1` | y | 整数 |
| `z1` | z | 整数 |
| `x2` | 区域角2 x | 整数 |
| `y2` | y | 整数 |
| `z2` | z | 整数 |
| `need` | 凑够所需击杀点数 | 整数，填 1 到 1000000 |
| `boss_mob` | 凑够后召唤的 Boss(怪ID,必须 boss=是) | 填 mob.Monster 表里的 ID |
| `boss_x` | 召唤 x | 小数 |
| `boss_y` | y | 小数 |
| `boss_z` | z | 小数 |
| `message` | 公告文字({name}=显示名) | 文字 |

### boss.HuntMob（`#boss.HuntMob.xlsx`）

管狩猎区里「杀哪种怪、每只算几点」。

| 字段 | 意思 | 填什么 |
|---|---|---|
| `id` | 行ID | 整数 |
| `hunt` | 狩猎ID | 填 boss.Hunt 表里的 ID |
| `mob` | 怪ID | 填 mob.Monster 表里的 ID |
| `points` | 击杀一只加几点 | 整数，填 1 到 100 |

### boss.RankReward（`#boss.RankReward.xlsx`）

管 Boss 伤害排名的奖励：第几名拿什么物品、金币、点券。

| 字段 | 意思 | 填什么 |
|---|---|---|
| `id` | 行ID | 整数 |
| `group` | 奖励组名(怪表 rank_reward 引用) | 文字 |
| `rank_min` | 名次起(含) | 整数，填 1 到 999 |
| `rank_max` | 名次止(含,999=到最后一名) | 整数，填 1 到 999 |
| `item` | 物品:表ID或原版名,空=不给物品 | 文字 |
| `count` | 数量(item为空写0) | 整数，填 0 到 640 |
| `chance` | 概率(%) | 整数，填 1 到 100 |
| `coins` | 金币 | 整数，填 0 到 100000000 |
| `points` | 点券 | 整数，填 0 到 100000 |

## 配置文件（config.yml）

服务器上的位置：`plugins/<插件名>/config.yml`；改完要重启服务器。

| 选项 | 意思 | 默认值 |
|---|---|---|
| `boss-bar-range` | 多少格内的玩家能看到 Boss 血条 | `50` |
| `min-damage-percent` | 玩家伤害至少占 Boss 最大血量的百分之几，才参与排名和领奖 | `1` |
| `boss-idle-despawn-minutes` | Boss 周围一直没有玩家超过这么多分钟，就被清掉（不发奖） | `30` |

---
回 [[Home]]。
