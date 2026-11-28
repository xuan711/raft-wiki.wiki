# 配置-RaftIsland

空岛世界名和农场生物上限。

| 项目 | 内容 |
|---|---|
| 配置文件 | 服务器上的 `plugins/RaftIsland/config.yml`（出厂版本在代码仓库 `plugins-src/raft-island/src/main/resources/config.yml`） |
| 生效方式 | 改完要**重启服务器**（配置文件不走 `/raft reload`；只有 Excel 表走 `/raft reload`） |
| 相关的表 | [表-island.CoreLevel](表-island.CoreLevel)、[表-island.Crop](表-island.Crop)、[表-island.OreGen](表-island.OreGen)、[表-island.Recipe](表-island.Recipe) |

## 选项

| 选项 | 大白话意思 | 默认值 | 可以填什么 | 改了会怎样 |
|---|---|---|---|---|
| `island-world` | 空岛游戏模式的主世界名 | `bskyblock_world` | 世界名（要和 BentoBox/BSkyBlock 里的 `world-name` 一致） | 写错，岛心、田、灶台等都不生效 |
| `farm-limit-per-chunk` | 同一个区块里同种生物最多多少只（繁殖、鸡蛋、刷怪蛋、刷怪笼会受限） | `24` | 整数；0 = 关闭限制 | 越小越防卡，但农场越小 |

## 相关

- 看不懂的词见 [[术语表]]。
- 全部页面见 [[Home]]。
