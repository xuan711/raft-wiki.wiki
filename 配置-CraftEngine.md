# 配置-CraftEngine

CraftEngine 负责自定义物品/方块、生成资源包并在本机托管、把资源包发给玩家。引擎里的「资源包流水线」（[[配置-RaftEngine]]）会调用它。

| 项目 | 内容 |
|---|---|
| 配置文件 | 岛服 `plugins/CraftEngine/config.yml` |
| 生效方式 | 一般要重启对应服务器（岛服或代理）才读新值 |

## 选项

| 选项 | 大白话意思 | 当前值 | 为什么这样设 / 改了会怎样 |
|---|---|---|---|
| `metrics` | 是否上报统计 | `false` | 加固脚本关掉 |
| `update-checker` | 是否联网检查更新 | `false` | 加固脚本关掉 |
| `resource-pack.self-host.ip` / `port` / `protocol` | 本机托管资源包的地址、端口、协议 | 本机、`30080`、`http` | 玩家通过它下载资源包。上线前要换成公网可访问的地址和端口（待服主确认第 3 条） |
| `resource-pack.self-host.deny_non_minecraft_request` | 拒绝非 Minecraft 客户端的下载请求 | `true` | 浏览器直接访问会被拒绝 |
| `resource-pack.self-host.one_time_token` | 下载链接是一次性的 | `true` | 同一链接第二次下载会被拒绝 |
| `resource-pack.delivery.send-on-join` | 玩家进服时发送资源包 | `true` |  |
| `resource-pack.delivery.kick-if-declined` | 玩家拒绝资源包就踢出 | `true` | 对应项目规则「拒绝资源包的玩家不让进服」；改成 `false` 就允许不装包 |
| `resource-pack.workflows.default` | `reload_pack` 时依次做的步骤：生成 → 校验 → 打包 → 上传 → 发给玩家 | 见文件 | 所以执行 `ce reload all` 后，在线玩家会被立刻重发资源包（待服主确认第 9 条） |
| `damage-indicator.enable` | CraftEngine 自带的伤害飘字 | `false` | **必须保持关闭**：引擎自己有一套伤害飘字（[[表-engine.DamageText]]），两套同时开会重复 |

## 说明

- 这一页只写**这个项目实际设置过或用到**的选项；没列出的选项保持插件默认，这里不解释。
- 「当前值」来自服务器上的配置文件；它是不是和插件出厂默认不同，只有 `metrics`、`update-check` 这类由项目加固脚本改的才能确定，页内已标明。
- 密码、密钥、连接口令一律不写在这里（密钥，不在仓库里）。
- 看不懂的词见 [[术语表]]；全部页面见 [[Home]]。
