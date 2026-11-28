# 配置-HuskSync

HuskSync 用 MySQL 和 Redis 同步玩家的背包、末影箱、经验、血量、饥饿、地图等。版本是自己从源码编译的 4.2.0 开发版。

| 项目 | 内容 |
|---|---|
| 配置文件 | 岛服 `plugins/HuskSync/config.yml`（含数据库口令，**该文件不在代码仓库里**） |
| 生效方式 | 一般要重启对应服务器（岛服或代理）才读新值 |

## 选项

| 选项 | 大白话意思 | 当前值 | 为什么这样设 / 改了会怎样 |
|---|---|---|---|
| `check_for_updates` | 启动时是否联网检查更新 | `false` | 由 `scripts/sync_configs.py` 写入 |
| `enable_plan_hook` | 是否接入 Plan 统计插件 | `false` | 没装 Plan，关掉；由脚本写入 |
| `database.type` | 用什么数据库 | `MYSQL` | 本机 MySQL，端口 33306，库名 `husksync`；账号口令不记录 |
| `redis.credentials` 的端口 | Redis 的端口 | `36379` | 用于多服之间通知同步；口令不记录 |
| `synchronization.mode` | 同步方式 | `LOCKSTEP` | 玩家换服时一方锁住另一方，保证不丢不乱 |
| `synchronization.persist_locked_maps` | 是否保存被锁定的地图 | `true` | 用于同步地图（替代旧服 MapSync） |
| `synchronization.features.location` | 是否同步位置 | `false` | 当前值；位置不同步 |
| `synchronization.features.persistent_data` | 是否同步玩家的持久数据（PDC） | `true` | 所以「只属于本服」的标记（如副本的 `dungeon_away`）不能存 PDC，要存数据库，见 [[术语表]] 的 PDC |

## 说明

- 这一页只写**这个项目实际设置过或用到**的选项；没列出的选项保持插件默认，这里不解释。
- 「当前值」来自服务器上的配置文件；它是不是和插件出厂默认不同，只有 `metrics`、`update-check` 这类由项目加固脚本改的才能确定，页内已标明。
- 密码、密钥、连接口令一律不写在这里（密钥，不在仓库里）。
- 看不懂的词见 [[术语表]]；全部页面见 [[Home]]。
