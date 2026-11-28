# 配置-RaftMarket

玩家市场的上架数量、时限、抽成、最高价、禁售物品。

| 项目 | 内容 |
|---|---|
| 配置文件 | 服务器上的 `plugins/RaftMarket/config.yml`（出厂版本在代码仓库 `plugins-src/raft-market/src/main/resources/config.yml`） |
| 生效方式 | 改完要**重启服务器**（配置文件不走 `/raft reload`；只有 Excel 表走 `/raft reload`） |
| 相关的表 | 无 |

## 选项

| 选项 | 大白话意思 | 默认值 | 可以填什么 | 改了会怎样 |
|---|---|---|---|---|
| `max-listings-per-player` | 每人同时最多上架几件 | `10` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |
| `listing-hours` | 多少小时没卖出，就邮寄退回给卖家 | `48` | 正整数（小时） | 按「大白话意思」改；改完重启服务器生效 |
| `tax-percent` | 每笔成交留下的比例（%） | `5` | 0–100 | 越大，卖家实际到手越少 |
| `max-price` | 允许的最高价 | `100000000` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |
| `banned-item-keys` | 不能上架的物品（物品表的 `key`） | `["menu_item"]` | 物品 key 列表 | 默认只有 `menu_item` |

## 相关

- 看不懂的词见 [[术语表]]。
- 全部页面见 [[Home]]。
