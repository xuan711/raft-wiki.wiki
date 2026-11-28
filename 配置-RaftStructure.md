# 配置-RaftStructure

自定义结构生成的世界开关和速度。每个结构的细节写在同目录 `structures.yml`。

| 项目 | 内容 |
|---|---|
| 配置文件 | 服务器上的 `plugins/RaftStructure/config.yml`（出厂版本在代码仓库 `plugins-src/raft-structure/src/main/resources/config.yml`） |
| 生效方式 | 改完要**重启服务器**（配置文件不走 `/raft reload`；只有 Excel 表走 `/raft reload`） |
| 相关的表 | 无 |

## 选项

| 选项 | 大白话意思 | 默认值 | 可以填什么 | 改了会怎样 |
|---|---|---|---|---|
| `enabled-worlds` | 哪些世界生成结构；空 = 什么世界都不生成 | `[]` | 世界名列表 | 结构只在「这里列出」且「该结构自己的 worlds 也列出」的世界生成；资源世界接好后把名字加进来 |
| `never-prefixes` | 这些前缀开头的世界永远不生成（空岛世界还会经 BentoBox 再拒绝一次） | `["bskyblock_world", "raftdungeon_"]` | 世界名前缀列表 | 按「大白话意思」改；改完重启服务器生效 |
| `delay-seconds` | 区块创建后等几秒再粘贴结构（让区块加载完） | `1` | 整数（秒） | 按「大白话意思」改；改完重启服务器生效 |
| `max-pending` | 同时粘贴/排队的结构上限（安全保险） | `4` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |

## 同目录的 structures.yml（每个结构一段）

文件开头的注释说明：每个结构一段；建筑文件放在 `plugins/RaftStructure/schematics/`（`.schem`，Sponge 格式）。

| 字段 | 大白话意思 |
|---|---|
| `schematic` | 建筑文件名 |
| `worlds` | 这个结构允许生成的世界（还要同时在上面的 `enabled-worlds` 里） |
| `numerator` / `denominator` | 概率 = 分子 / 分母，每个**新创建的区块**抽一次 |
| `min-distance-same` / `min-distance-other` | 和同种、其他结构的最小间距（字段名来自文件，具体换算单位未在注释里写明） |
| `random-rotation` | 是否随机旋转 |
| `place-air` | 是否把建筑里的空气也粘贴上去（会清掉原有方块） |
| `y-offset` | 高度偏移 |
| `loot-group` | 箱子/木桶战利品来自 [表-loot.Loot](表-loot.Loot) 里 `target` 为 `mob:<掉落组>` 的行 |
| `mobs` | 结构放置时在里面刷的怪（[表-mob.Monster](表-mob.Monster) 的 ID 和数量）；建筑里第一行写 `[mob]`、第二行写怪 ID 的告示牌，会在那里刷这只怪（告示牌随后被移除） |

## 相关

- 看不懂的词见 [[术语表]]。
- 全部页面见 [[Home]]。
