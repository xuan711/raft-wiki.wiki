# 配置-RaftShop

每日限购重置用的时区。

| 项目 | 内容 |
|---|---|
| 配置文件 | 服务器上的 `plugins/RaftShop/config.yml`（出厂版本在代码仓库 `plugins-src/raft-shop/src/main/resources/config.yml`） |
| 生效方式 | 改完要**重启服务器**（配置文件不走 `/raft reload`；只有 Excel 表走 `/raft reload`） |
| 相关的表 | [表-shop.Goods](表-shop.Goods)、[表-shop.Shop](表-shop.Shop) |

## 选项

| 选项 | 大白话意思 | 默认值 | 可以填什么 | 改了会怎样 |
|---|---|---|---|---|
| `timezone` | 每日限购按这个时区的 0 点重置 | `Asia/Shanghai` | 时区名 | 按「大白话意思」改；改完重启服务器生效 |

## 相关

- 看不懂的词见 [[术语表]]。
- 全部页面见 [[Home]]。
