# 配置-RaftGear

装备属性重算的节奏和装备台点击间隔。装备数值在表里。

| 项目 | 内容 |
|---|---|
| 配置文件 | 服务器上的 `plugins/RaftGear/config.yml`（出厂版本在代码仓库 `plugins-src/raft-gear/src/main/resources/config.yml`） |
| 生效方式 | 改完要**重启服务器**（配置文件不走 `/raft reload`；只有 Excel 表走 `/raft reload`） |
| 相关的表 | [表-gear.Enhance](表-gear.Enhance)、[表-gear.Gear](表-gear.Gear)、[表-gear.Gem](表-gear.Gem)、[表-gear.Rule](表-gear.Rule)、[表-gear.Title](表-gear.Title) |

## 选项

| 选项 | 大白话意思 | 默认值 | 可以填什么 | 改了会怎样 |
|---|---|---|---|---|
| `max-recalc-per-tick` | 每 tick 最多重算多少个玩家的属性，其余下一 tick 再算 | `20` | 正整数 | 越大属性刷新越快，越吃服务器 |
| `click-cooldown-ms` | 装备台强化按钮的最小点击间隔 | `1000` | 整数（毫秒） | 越小越容易连点 |

## 相关

- 看不懂的词见 [[术语表]]。
- 全部页面见 [[Home]]。
