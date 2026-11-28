# 表-engine.Accessory

管背饰挂件：哪张卡片对应哪个模型、挂在哪个位置。

## 基本信息

| 项目 | 内容 |
|---|---|
| Excel 文件 | `tables/Data/#engine.Accessory.xlsx`（表名 `TbAccessory`，当前 2 行数据） |
| 读取它的插件 | RaftEngine |
| 配置开关 | [配置-RaftEngine](配置-RaftEngine) |

## 怎么让改动生效

1. 改 Excel 并保存。
2. 导表：`scripts\export_tables.ps1 -DataOnly`（只改了数据）；加了新列或新表不加 `-DataOnly`，导出后还要关服、`scripts\build_plugins.ps1`、再开服。
3. 游戏里管理员输入 `/raft reload`，不用重启；读失败会保留旧表。
4. 涉及图片、模型、声音文件时，还要执行 `/raftengine pack build`，玩家下次进服收到新资源包。

> 模型文件放进 `RaftEngine/assets/model/` 后，再 `/raftengine model import`。

## 字段

| 字段名 | 大白话意思 | 填什么 | 例子 | 改了会怎样 |
|---|---|---|---|---|
| `item` | 挂件卡片的物品表ID(9900-9999号段),右键解锁 | 整数，必须是 [表-core.Item](表-core.Item) 里已有的编号 | `9901` | 这一列是这行的编号/名字，别的表或代码用它找这一行；改了，引用旧值的地方会找不到（导表报错或功能失效）。 |
| `model` | 引用engine.Model的id(用途accessory) | 文字 | `placeholder_back` | 背饰用的模型，指向 [表-engine.Model](表-engine.Model) 的 ID（用途要是 accessory）；换了就换了外形。 |
| `slot` | 槽位: back背 / head头顶 / waist腰,同槽位只能挂一件 | 文字 | `back` | 挂在哪个位置：back 背 / head 头顶 / waist 腰；同一位置只能挂一件。 |
| `scale` | 在模型默认缩放上再乘 | 小数，0.5–2 | `1` | 超出允许范围，导表会失败。 |
| `anim` | 挂上后循环播放的动画,空=模型的idle | 文字 | （现有数据里留空） | 挂上后循环播放的动画名；空 = 用模型的 idle。 |
| `permission` | 需要的权限,空=不需要 | 文字 | （现有数据里留空） | 需要的权限节点；空 = 所有人都能用。填了的话，没有这个权限的玩家用不了。 |
| `desc` | 备注 | 文字 | `占位背饰` | 只影响显示文字或备注，不影响玩法。 |

## 相关

- 表头三行的含义：第 1 行字段名、第 2 行类型、第 3 行中文注释，见 [[改表指南]]。
- 看不懂的词见 [[术语表]]。
- 全部表见 [[Home]]。
