# 配置-RaftSkill

技能的时区、不生效世界、经验写入和提示节奏。技能数值在表里。

| 项目 | 内容 |
|---|---|
| 配置文件 | 服务器上的 `plugins/RaftSkill/config.yml`（出厂版本在代码仓库 `plugins-src/raft-skill/src/main/resources/config.yml`） |
| 生效方式 | 改完要**重启服务器**（配置文件不走 `/raft reload`；只有 Excel 表走 `/raft reload`） |
| 相关的表 | [表-skill.LevelReward](表-skill.LevelReward)、[表-skill.Skill](表-skill.Skill)、[表-skill.SkillRule](表-skill.SkillRule)、[表-skill.Talent](表-skill.Talent)、[表-skill.XpSource](表-skill.XpSource) |

## 选项

| 选项 | 大白话意思 | 默认值 | 可以填什么 | 改了会怎样 |
|---|---|---|---|---|
| `timezone` | 每日经验上限按这个时区的 0 点重置 | `Asia/Shanghai` | 时区名 | 按「大白话意思」改；改完重启服务器生效 |
| `disabled-worlds` | 这些世界里不给技能经验，也不触发技能效果（额外掉落、不耗耐久） | `[]` | 世界名列表 | 空 = 所有世界都生效 |
| `flush-seconds` | 经验最多隔多久写进玩家数据一次（升级和天赋变动会立刻写） | `5` | 整数（秒） | 越大越省性能，但崩服可能丢最近的经验 |
| `click-cooldown-ms` | 技能窗口两次点击的最小间隔 | `1000` | 整数（毫秒） | 按「大白话意思」改；改完重启服务器生效 |
| `actionbar-interval-ms` | 经验提示（物品栏上方）每个玩家最多多久显示一次，期间的获得量会累加 | `1000` | 整数（毫秒） | 按「大白话意思」改；改完重启服务器生效 |

## 相关

- 看不懂的词见 [[术语表]]。
- 全部页面见 [[Home]]。
