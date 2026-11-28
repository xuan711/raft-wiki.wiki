# 配置-BetterHud

BetterHud 负责 HUD（屏幕上的金币、点券等）。它的资源包会自动并进 CraftEngine 的资源包。HUD 的显示规则在 [[表-engine.HudRule]]。

| 项目 | 内容 |
|---|---|
| 配置文件 | 岛服 `plugins/BetterHud/config.yml` |
| 生效方式 | 一般要重启对应服务器（岛服或代理）才读新值 |

## 选项

| 选项 | 大白话意思 | 当前值 | 为什么这样设 / 改了会怎样 |
|---|---|---|---|
| `metrics` | 是否上报统计 | `false` | 加固脚本关掉 |
| `version-check` | 启动时是否联网检查版本 | `false` | 加固脚本关掉 |
| `enable-self-host` | BetterHud 自己是否托管资源包 | `false` | 资源包统一由 CraftEngine 托管 |
| `merge-with-external-resources` | 是否把自己的资源并进外部（CraftEngine）的包 | `true` | 项目的资源包流水线依赖这一点 |

## 说明

- 这一页只写**这个项目实际设置过或用到**的选项；没列出的选项保持插件默认，这里不解释。
- 「当前值」来自服务器上的配置文件；它是不是和插件出厂默认不同，只有 `metrics`、`update-check` 这类由项目加固脚本改的才能确定，页内已标明。
- 密码、密钥、连接口令一律不写在这里（密钥，不在仓库里）。
- 看不懂的词见 [[术语表]]；全部页面见 [[Home]]。
