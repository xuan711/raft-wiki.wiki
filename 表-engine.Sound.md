# 表-engine.Sound

管声音包：声音 ID 对应哪些 ogg 文件、分类、音量、传多远。

## 基本信息

| 项目 | 内容 |
|---|---|
| Excel 文件 | `tables/Data/#engine.Sound.xlsx`（表名 `TbSound`，当前 1 行数据） |
| 读取它的插件 | RaftEngine |
| 配置开关 | [配置-RaftEngine](配置-RaftEngine) |

## 怎么让改动生效

1. 改 Excel 并保存。
2. 导表：`scripts\export_tables.ps1 -DataOnly`（只改了数据）；加了新列或新表不加 `-DataOnly`，导出后还要关服、`scripts\build_plugins.ps1`、再开服。
3. 游戏里管理员输入 `/raft reload`，不用重启；读失败会保留旧表。
4. 涉及图片、模型、声音文件时，还要执行 `/raftengine pack build`，玩家下次进服收到新资源包。

> ogg 放进 `assets/sound/`。

## 字段

| 字段名 | 大白话意思 | 填什么 | 例子 | 改了会怎样 |
|---|---|---|---|---|
| `id` | 声音ID(小写字母数字下划线2-40位,不带点);Cue表sound列可直接写它 | 文字 | `placeholder_beep` | 这一列是这行的编号/名字，别的表或代码用它找这一行；改了，引用旧值的地方会找不到（导表报错或功能失效）。 |
| `files` | assets/sound/下的ogg文件名(不含.ogg),多个用;分隔=随机变体 | 文字 | `placeholder_beep` | ogg 文件名（不含 .ogg），多个用 `;` 分隔 = 随机变体。 |
| `category` | 分类: sfx / ui / voice / ambient / music | 文字 | `ui` | sfx / ui / voice / ambient / music。 |
| `stream` | 是否流式(音乐和长环境音必须是) | 是 / 否（True / False） | `False` | 音乐和长环境音必须填「是」。 |
| `volume` | 基础音量 | 小数，0.1–1 | `0.8` | 超出允许范围，导表会失败。 |
| `range` | 能传多远(格),0=原版默认16 | 整数，0–64 | `0` | 超出允许范围，导表会失败。 |
| `desc` | 备注 | 文字 | `占位:1秒哔声(没有ffmpeg时这个文件不存在,check会提示)` | 只影响显示文字或备注，不影响玩法。 |

## 相关

- 表头三行的含义：第 1 行字段名、第 2 行类型、第 3 行中文注释，见 [[改表指南]]。
- 看不懂的词见 [[术语表]]。
- 全部表见 [[Home]]。
