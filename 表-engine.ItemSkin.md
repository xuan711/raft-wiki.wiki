# 表-engine.ItemSkin

管物品的外观：手持图标/3D 模型、提示框样式、盔甲贴图。

## 基本信息

| 项目 | 内容 |
|---|---|
| Excel 文件 | `tables/Data/#engine.ItemSkin.xlsx`（表名 `TbItemSkin`，当前 7 行数据） |
| 读取它的插件 | RaftEngine |
| 配置开关 | [配置-RaftEngine](配置-RaftEngine) |

## 怎么让改动生效

1. 改 Excel 并保存。
2. 导表：`scripts\export_tables.ps1 -DataOnly`（只改了数据）；加了新列或新表不加 `-DataOnly`，导出后还要关服、`scripts\build_plugins.ps1`、再开服。
3. 游戏里管理员输入 `/raft reload`，不用重启；读失败会保留旧表。
4. 涉及图片、模型、声音文件时，还要执行 `/raftengine pack build`，玩家下次进服收到新资源包。

> 图片放进 `RaftEngine/assets/` 对应文件夹，再 `/raftengine pack build`。

## 字段

| 字段名 | 大白话意思 | 填什么 | 例子 | 改了会怎样 |
|---|---|---|---|---|
| `item` | 物品表ID | 整数，必须是 [表-core.Item](表-core.Item) 里已有的编号 | `8001` | 这一列是这行的编号/名字，别的表或代码用它找这一行；改了，引用旧值的地方会找不到（导表报错或功能失效）。 |
| `model` | 外观:assets/item/下的PNG或JSON文件名(不含后缀),空=不换外观 | 文字 | `placeholder_sword` | 外观图/模型文件名（`assets/item/` 下，不含后缀）；空 = 不换外观。 |
| `tooltip` | 提示框样式ID(engine.Tooltip),空=按稀有度取默认 | 文字 | （现有数据里留空） | 提示框样式 ID（[表-engine.Tooltip](表-engine.Tooltip)）；空 = 按稀有度取默认。 |
| `armor` | 盔甲套装名(assets/armor/<名>_layer_1.png 和 _layer_2.png),空=不换盔甲贴图 | 文字 | `cream` | 盔甲套装名，对应 `assets/armor/<名>_layer_1.png` 和 `_layer_2.png`。 |
| `desc` | 备注 | 文字 | `糖霜长剑：占位图标` | 只影响显示文字或备注，不影响玩法。 |

## 相关

- 表头三行的含义：第 1 行字段名、第 2 行类型、第 3 行中文注释，见 [[改表指南]]。
- 看不懂的词见 [[术语表]]。
- 全部表见 [[Home]]。
