# 配置-TAB

TAB 管跨服统一的 Tab 列表、名牌和计分板。它装在**代理**上；岛服只装 TAB-Bridge 桥接。

| 项目 | 内容 |
|---|---|
| 配置文件 | 代理 `plugins/tab/config.yml` |
| 生效方式 | 一般要重启对应服务器（岛服或代理）才读新值 |

## 选项

| 选项 | 大白话意思 | 当前值 | 为什么这样设 / 改了会怎样 |
|---|---|---|---|
| `header-footer` | Tab 列表上下的文字 | 开启 | 改标题、页脚文字就在这里（当前页脚里还有服务器交流方式等宣传文字，这里不重复） |
| `tablist-name-formatting` | Tab 列表里玩家名的格式 | 开启 |  |
| `scoreboard-teams.sorting-types` | Tab 列表里玩家的排序规则 | 先按权限组 `owner,admin,mod,helper,builder,vip,default`，再按玩家名 A–Z | 权限组名要和 LuckPerms 里一致 |
| `scoreboard` | 侧边计分板 | 开启，标题「蛋糕岛」 | 显示日期、在线人数、所在服、称号、是否战斗中、延迟 |
| 计分板里的 `%raftgear_title%` | 玩家当前佩戴的称号 | — | 来自 [[配置-RaftGear]] 对应的称号功能（表见 [[表-gear.Title]]） |
| 计分板里的 `%raftbattle_in%` | 玩家是否在战斗中 | — | 来自 [[配置-RaftBattle]]；文字由它的 `text-yes` / `text-no` 决定 |

## 说明

- 这一页只写**这个项目实际设置过或用到**的选项；没列出的选项保持插件默认，这里不解释。
- 「当前值」来自服务器上的配置文件；它是不是和插件出厂默认不同，只有 `metrics`、`update-check` 这类由项目加固脚本改的才能确定，页内已标明。
- 密码、密钥、连接口令一律不写在这里（密钥，不在仓库里）。
- 看不懂的词见 [[术语表]]；全部页面见 [[Home]]。
