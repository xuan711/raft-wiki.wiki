# 表-engine.Decal

管地面贴图：技能预警圈、传送阵等贴在地上的图或字。

## 基本信息

| 项目 | 内容 |
|---|---|
| Excel 文件 | `tables/Data/#engine.Decal.xlsx`（表名 `TbDecal`，当前 3 行数据） |
| 读取它的插件 | RaftEngine |
| 配置开关 | [配置-RaftEngine](配置-RaftEngine) |

## 怎么让改动生效

1. 改 Excel 并保存。
2. 导表：`scripts\export_tables.ps1 -DataOnly`（只改了数据）；加了新列或新表不加 `-DataOnly`，导出后还要关服、`scripts\build_plugins.ps1`、再开服。
3. 游戏里管理员输入 `/raft reload`，不用重启；读失败会保留旧表。
4. 涉及图片、模型、声音文件时，还要执行 `/raftengine pack build`，玩家下次进服收到新资源包。

## 字段

| 字段名 | 大白话意思 | 填什么 | 例子 | 改了会怎样 |
|---|---|---|---|---|
| `id` | 贴图ID | 文字 | `warn_circle` | 这一列是这行的编号/名字，别的表或代码用它找这一行；改了，引用旧值的地方会找不到（导表报错或功能失效）。 |
| `kind` | image(资源包PNG) / text(文字符号,不依赖美术) | 文字 | `image` | image = 用资源包 PNG；text = 用文字符号（不依赖美术）。 |
| `image` | image: assets/decal/下的PNG文件名(不含后缀,正方形,透明底) | 文字 | `warn_circle` | kind 为 image 时用：`assets/decal/` 下的 PNG 文件名（不含后缀）；文件不存在时检查会提示。 |
| `text` | text: 要显示的符号,支持&颜色 | 文字 | `&c◯` | 只影响显示文字或备注，不影响玩法。 |
| `radius` | 默认半径(格) | 小数，0.5–32 | `4` | 超出允许范围，导表会失败。 |
| `duration` | 默认持续tick,0=一直在直到被删除 | 整数，0–6000 | `60` | 持续多少 tick；0 = 一直在，直到被删除。 |
| `anim` | none(不动) / grow(从中心扩大到满,时间=持续时间) | 文字 | `grow` | none = 不动；grow = 从中心扩大到满，用时 = 持续时间。 |
| `color` | text类型用:颜色#RRGGBB(文字没写颜色时用),空=白 | 文字 | `#FF3030` | kind 为 text 时用：文字没写颜色时的颜色 `#RRGGBB`；空 = 白。 |
| `opacity` | text类型用:不透明度 | 整数，0–255 | `255` | 超出允许范围，导表会失败。 |
| `bright` | 是否全亮 | 是 / 否（True / False） | `True` | 切换这个开关；是/否对应的效果见「大白话意思」。 |
| `fallback_particle` | 没装资源包的玩家看到的粒子(原版名),空=看不到 | 文字 | `dust` | 没装资源包的玩家看到的粒子；空 = 看不到。 |
| `fallback_color` | 上面粒子是dust时的颜色#RRGGBB | 文字 | `#FF3030` | 上面的粒子是 dust 时的颜色 `#RRGGBB`。 |
| `cue` | 出现时放的Cue,空=无 | 文字 | `decal_warn` | 贴图出现时放的表现提示（[表-engine.Cue](表-engine.Cue)）；空 = 不放。 |
| `permission` | 谁能看到,空=所有人 | 文字 | （现有数据里留空） | 谁能看到这张贴图；空 = 所有人。 |
| `desc` | 备注 | 文字 | `技能预警圈(红)` | 只影响显示文字或备注，不影响玩法。 |

## 相关

- 表头三行的含义：第 1 行字段名、第 2 行类型、第 3 行中文注释，见 [[改表指南]]。
- 看不懂的词见 [[术语表]]。
- 全部表见 [[Home]]。
