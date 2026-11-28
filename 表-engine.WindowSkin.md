# 表-engine.WindowSkin

管箱子窗口的背景图：哪个窗口、几行、用哪张图。

## 基本信息

| 项目 | 内容 |
|---|---|
| Excel 文件 | `tables/Data/#engine.WindowSkin.xlsx`（表名 `TbWindowSkin`，当前 5 行数据） |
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
| `id` | 皮肤ID | 文字 | `main_menu` | 这一列是这行的编号/名字，别的表或代码用它找这一行；改了，引用旧值的地方会找不到（导表报错或功能失效）。 |
| `window` | 窗口ID(menu:<菜单ID>、gear:table、gear:acc、storage) | 文字 | `menu:main` | 窗口 ID：`menu:<菜单ID>`、`gear:table`、`gear:acc`、`storage`。 |
| `rows` | 这张图对应几行的窗口(同窗口可按行数配多条) | 整数，1–6 | `3` | 超出允许范围，导表会失败。 |
| `image` | assets/window/下的背景图(不含.png,小写字母数字下划线) | 文字 | `menu_main` | `assets/window/` 下的背景图（不含 .png，小写字母数字下划线）。 |
| `shift` | 图片相对标题起点的水平偏移(像素),-8=贴齐窗口左边 | 整数，-512–512 | `-8` | 图片相对标题起点的水平偏移（像素），-8 = 贴齐窗口左边。 |
| `desc` | 备注 | 文字 | `主菜单：占位背景` | 只影响显示文字或备注，不影响玩法。 |

## 相关

- 表头三行的含义：第 1 行字段名、第 2 行类型、第 3 行中文注释，见 [[改表指南]]。
- 看不懂的词见 [[术语表]]。
- 全部表见 [[Home]]。
