# 配置-BentoBox

空岛框架 BentoBox 和空岛玩法 BSkyBlock 的设置。玩家建岛、岛屿保护范围都由它们管；岛心升级等自研玩法在 [[配置-RaftIsland]]。

| 项目 | 内容 |
|---|---|
| 配置文件 | 岛服 `plugins/BentoBox/config.yml`（框架）和 `plugins/BentoBox/addons/BSkyBlock/config.yml`（空岛玩法） |
| 生效方式 | 一般要重启对应服务器（岛服或代理）才读新值 |

## 选项

| 选项 | 大白话意思 | 当前值 | 为什么这样设 / 改了会怎样 |
|---|---|---|---|
| `general.metrics`（BentoBox） | 是否向 bStats 上报统计 | `false` | 项目规定正式服不对外连接，由加固脚本关掉 |
| `logs.github-download-data`（BentoBox） | 是否定期从 GitHub 拉取扩展目录 | `true` | 项目的加固脚本想关掉它，但脚本匹配的是旧键名 `download-data`，所以这一项目前仍是 `true`，会联网（见「待核实」） |
| `general.use-economy` | 是否使用经济插件收费 | `true` | 金币走 Vault/EssentialsX；关掉后建岛等不收钱 |
| `general.database.type` | BentoBox 的数据存哪里 | `JSON` | 岛屿数据存成文件；本服数据库连接不在这里配（密码不记录） |
| `world.world-name`（BSkyBlock） | 空岛主世界的名字 | `bskyblock_world` | 必须和 [[配置-RaftIsland]]、[[配置-RaftWorld]] 里的空岛世界名一致，否则岛心、田、资源世界回岛都找不到世界 |
| `world.distance-between-islands`（BSkyBlock） | 岛屿半径：两座岛中心相距半径的两倍（500 = 每座岛占 1000×1000） | `500` | **有玩家建岛后不能再改**，插件会拒绝启动；改了只能清空数据库和世界重来。上线前要定 |
| `world.protection-range`（BSkyBlock） | 新岛默认的保护半径 | `50` | 不能大于岛屿半径；之后由岛心升级（[[表-island.CoreLevel]] 的 `range`）逐步扩大 |
| `bskyblock.command.island`（BSkyBlock） | 玩家用的岛屿指令名和别名 | `island is skyblock sb` | 改了，玩家输入 `/island` 之类的称呼就变；菜单表里「回到我的岛」用的就是 `island`（见 [[表-menu.Button]]） |

## 待核实

- `logs.github-download-data` 目前是 `true`，和「正式服不对外连接」的规定不符，需要主会话确认是否在加固脚本里补上这个键名。

## 说明

- 这一页只写**这个项目实际设置过或用到**的选项；没列出的选项保持插件默认，这里不解释。
- 「当前值」来自服务器上的配置文件；它是不是和插件出厂默认不同，只有 `metrics`、`update-check` 这类由项目加固脚本改的才能确定，页内已标明。
- 密码、密钥、连接口令一律不写在这里（密钥，不在仓库里）。
- 看不懂的词见 [[术语表]]；全部页面见 [[Home]]。
