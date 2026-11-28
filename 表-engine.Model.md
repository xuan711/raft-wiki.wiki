# 表-engine.Model

管 3D 模型登记：模型 ID、文件、用途（宠物/NPC/怪/背饰/摆件）、缩放。

## 基本信息

| 项目 | 内容 |
|---|---|
| Excel 文件 | `tables/Data/#engine.Model.xlsx`（表名 `TbModel`，当前 4 行数据） |
| 读取它的插件 | RaftEngine |
| 配置开关 | [配置-RaftEngine](配置-RaftEngine) |

## 怎么让改动生效

1. 改 Excel 并保存。
2. 导表：`scripts\export_tables.ps1 -DataOnly`（只改了数据）；加了新列或新表不加 `-DataOnly`，导出后还要关服、`scripts\build_plugins.ps1`、再开服。
3. 游戏里管理员输入 `/raft reload`，不用重启；读失败会保留旧表。
4. 涉及图片、模型、声音文件时，还要执行 `/raftengine pack build`，玩家下次进服收到新资源包。

> `.bbmodel` 放进 `assets/model/`，改完 `/raftengine model import`。

## 字段

| 字段名 | 大白话意思 | 填什么 | 例子 | 改了会怎样 |
|---|---|---|---|---|
| `id` | 模型ID(小写字母数字下划线,就是BetterModel里的模型名) | 文字 | `placeholder_pet` | 这一列是这行的编号/名字，别的表或代码用它找这一行；改了，引用旧值的地方会找不到（导表报错或功能失效）。 |
| `file` | assets/model/下的.bbmodel文件名;空=别人手放在BetterModel里的模型,引擎不复制只检查 | 文字 | `placeholder_pet.bbmodel` | `assets/model/` 下的 `.bbmodel` 文件名；空 = 模型是别人手动放进 BetterModel 的，引擎只检查不复制。 |
| `use` | 用途: pet / npc / mob / accessory / prop | 文字 | `pet` | 用途：pet 宠物 / npc / mob / accessory 背饰 / prop 摆件。 |
| `scale` | 默认缩放,1=原尺寸 | 小数，0.1–8 | `1` | 超出允许范围，导表会失败。 |
| `idle` | 待机动画名,空=模型里叫idle的那个 | 文字 | `idle` | 待机动画名；空 = 模型里叫 idle 的那个。 |
| `desc` | 备注 | 文字 | `占位宠物:彩色方块` | 只影响显示文字或备注，不影响玩法。 |

## 相关

- 表头三行的含义：第 1 行字段名、第 2 行类型、第 3 行中文注释，见 [[改表指南]]。
- 看不懂的词见 [[术语表]]。
- 全部表见 [[Home]]。
