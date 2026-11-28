# 表-engine.DamageText

管伤害飘字：打怪、打 Boss、受伤、回血、暴击各自的颜色、大小、飘多高。

## 基本信息

| 项目 | 内容 |
|---|---|
| Excel 文件 | `tables/Data/#engine.DamageText.xlsx`（表名 `TbDamageText`，当前 5 行数据） |
| 读取它的插件 | RaftEngine |
| 配置开关 | [配置-RaftEngine](配置-RaftEngine) |

## 怎么让改动生效

1. 改 Excel 并保存。
2. 导表：`scripts\export_tables.ps1 -DataOnly`（只改了数据）；加了新列或新表不加 `-DataOnly`，导出后还要关服、`scripts\build_plugins.ps1`、再开服。
3. 游戏里管理员输入 `/raft reload`，不用重启；读失败会保留旧表。

> 要保持 CraftEngine 自带的 `damage-indicator` 关闭，否则会出现两套飘字。

## 字段

| 字段名 | 大白话意思 | 填什么 | 例子 | 改了会怎样 |
|---|---|---|---|---|
| `kind` | 种类: hit(打普通怪) / hit_boss(打Boss) / hurt(玩家受到怪的伤害) / heal(玩家回血) / crit(暴击,等raft-gear给信息) | 文字 | `hit` | 飘字种类：hit 打普通怪、hit_boss 打 Boss、hurt 玩家受伤、heal 回血、crit 暴击。 |
| `enabled` | 开关 | 是 / 否（True / False） | `True` | 切换这个开关；是/否对应的效果见「大白话意思」。 |
| `who` | actor(只给造成者/受伤者本人看) / near(附近16格内的人) | 文字 | `actor` | actor = 只有打的人/受伤的人自己看到；near = 附近 16 格内的人都能看到。 |
| `color` | 颜色#RRGGBB | 文字 | `#FFFFFF` | 数字颜色，`#RRGGBB`。 |
| `scale` | 大小 | 小数，0.3–4 | `1` | 超出允许范围，导表会失败。 |
| `rise` | 往上飘多少格 | 小数，0–3 | `0.6` | 超出允许范围，导表会失败。 |
| `life` | 持续tick | 整数，10–60 | `20` | 超出允许范围，导表会失败。 |
| `prefix` | 数字前缀 | 文字 | `+` | 只影响显示文字或备注，不影响玩法。 |
| `min_damage` | 低于这个数不显示 | 小数，0–1000 | `0.1` | 伤害低于这个数不显示飘字。 |
| `desc` | 备注 | 文字 | `打普通怪` | 只影响显示文字或备注，不影响玩法。 |

## 相关

- 表头三行的含义：第 1 行字段名、第 2 行类型、第 3 行中文注释，见 [[改表指南]]。
- 看不懂的词见 [[术语表]]。
- 全部表见 [[Home]]。
