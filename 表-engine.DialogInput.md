# 表-engine.DialogInput

管对话框里的输入项：文本框、数字滑条、单选、勾选。

## 基本信息

| 项目 | 内容 |
|---|---|
| Excel 文件 | `tables/Data/#engine.DialogInput.xlsx`（表名 `TbDialogInput`，当前 4 行数据） |
| 读取它的插件 | RaftEngine |
| 配置开关 | [配置-RaftEngine](配置-RaftEngine) |

## 怎么让改动生效

1. 改 Excel 并保存。
2. 导表：`scripts\export_tables.ps1 -DataOnly`（只改了数据）；加了新列或新表不加 `-DataOnly`，导出后还要关服、`scripts\build_plugins.ps1`、再开服。
3. 游戏里管理员输入 `/raft reload`，不用重启；读失败会保留旧表。

## 字段

| 字段名 | 大白话意思 | 填什么 | 例子 | 改了会怎样 |
|---|---|---|---|---|
| `id` | <dialog>.<key> | 文字 | `gift_code.code` | 这一列是这行的编号/名字，别的表或代码用它找这一行；改了，引用旧值的地方会找不到（导表报错或功能失效）。 |
| `dialog` | 属于哪个Dialog | 文字，必须是 [表-engine.Dialog](表-engine.Dialog) 里已有的编号 | `gift_code` | 改成另一个值就是换成另一条记录；写了表里没有的值，导表会失败。 |
| `key` | 输入框名(小写字母数字下划线,<=16) | 文字 | `code` | 输入框的名字（小写字母数字下划线，≤16）；处理器按这个名字取值，改了处理器就取不到。 |
| `order` | 排序(每个Dialog最多6个输入) | 整数，1–6 | `1` | 超出允许范围，导表会失败。 |
| `kind` | text文本/number数字滑条/choice单选/bool勾选 | 文字 | `text` | 输入项种类：text 文本、number 数字滑条、choice 单选、bool 勾选。 |
| `label` | 标签文字 | 文字 | `兑换码` | 只影响显示文字或备注，不影响玩法。 |
| `initial` | 初始值(choice填选项id) | 文字 | `1` | 输入框的初始值；单选填选项 id。 |
| `min` | number最小值 | 小数 | `0` | 数字滑条的最小值。 |
| `max` | number最大值(运行时只能压低) | 小数 | `0` | 数字滑条的最大值（运行时只能被压低）。 |
| `step` | number步长,0=1 | 小数 | `0` | 数字滑条的步长；0 = 1。 |
| `max_length` | text最长字数(<=64) | 整数，1–64 | `32` | 超出允许范围，导表会失败。 |
| `pattern` | text整串必须匹配的正则,空=不限 | 文字 | `[A-Za-z0-9_-]{1,32}` | 文本必须匹配的正则；空 = 不限。 |
| `choices` | choice选项: id=显示文字;id=显示文字 | 文字 | `coins=金币;points=点券` | 单选的选项，写成 `id=显示文字;id=显示文字`。 |

## 相关

- 表头三行的含义：第 1 行字段名、第 2 行类型、第 3 行中文注释，见 [[改表指南]]。
- 看不懂的词见 [[术语表]]。
- 全部表见 [[Home]]。
