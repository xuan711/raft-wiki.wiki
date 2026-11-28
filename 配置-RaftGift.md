# 配置-RaftGift

兑换码起止日期用的时区。

| 项目 | 内容 |
|---|---|
| 配置文件 | 服务器上的 `plugins/RaftGift/config.yml`（出厂版本在代码仓库 `plugins-src/raft-gift/src/main/resources/config.yml`） |
| 生效方式 | 改完要**重启服务器**（配置文件不走 `/raft reload`；只有 Excel 表走 `/raft reload`） |
| 相关的表 | [表-gift.GiftCode](表-gift.GiftCode)、[表-gift.Starter](表-gift.Starter) |

## 选项

| 选项 | 大白话意思 | 默认值 | 可以填什么 | 改了会怎样 |
|---|---|---|---|---|
| `timezone` | 兑换码的开始/结束日期按这个时区算 | `Asia/Shanghai` | 时区名 | 改了，码几点生效/过期就跟着变 |

## 相关

- 看不懂的词见 [[术语表]]。
- 全部页面见 [[Home]]。
