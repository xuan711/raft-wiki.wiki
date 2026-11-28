# 配置-EssentialsX

EssentialsX 管金币经济和基础指令；所有传送类指令都关掉了，交给 HuskHomes。

| 项目 | 内容 |
|---|---|
| 配置文件 | 岛服 `plugins/Essentials/config.yml` |
| 生效方式 | 一般要重启对应服务器（岛服或代理）才读新值 |

## 选项

| 选项 | 大白话意思 | 当前值 | 为什么这样设 / 改了会怎样 |
|---|---|---|---|
| `disabled-commands` | 被关掉的指令列表 | home、sethome、delhome、homes、warp、setwarp、delwarp、warps、warpinfo、spawn、setspawn、back、tp、tphere、tpall、tpo、tpohere、tppos、tpoffline、tpa、tpahere、tpaall、tpaccept、tpdeny、tpacancel、tpauto、tptoggle、tpr、top、jump（共 30 个） | 这些指令由 HuskHomes 负责（以后多个子服之间也能传送）；把某个从列表里删掉，玩家就会同时有两套传送 |
| `update-check` | 是否联网检查更新 | `false` | 加固脚本关掉 |
| `starting-balance` | 新玩家的初始金币 | `0` | 当前值；是否由项目改过未确认 |
| `currency-symbol` | 金币符号 | `$` | 当前值；是否由项目改过未确认 |
| `max-money` / `min-money` | 余额的上限和下限 | `10000000000000` / `-10000` | 当前值；是否由项目改过未确认 |

## 说明

- 这一页只写**这个项目实际设置过或用到**的选项；没列出的选项保持插件默认，这里不解释。
- 「当前值」来自服务器上的配置文件；它是不是和插件出厂默认不同，只有 `metrics`、`update-check` 这类由项目加固脚本改的才能确定，页内已标明。
- 密码、密钥、连接口令一律不写在这里（密钥，不在仓库里）。
- 看不懂的词见 [[术语表]]；全部页面见 [[Home]]。
