# 配置-RaftEngine

表现引擎的调优开关：资源包流水线、HUD、表现提示、客户端模组通道、世界侧（座椅/贴图/血条/飘字）、按键退路、模型和声音。玩法和外观数值在 `#engine.*` 表里。

| 项目 | 内容 |
|---|---|
| 配置文件 | 服务器上的 `plugins/RaftEngine/config.yml`（出厂版本在代码仓库 `plugins-src/raft-engine/src/main/resources/config.yml`） |
| 生效方式 | 改完要**重启服务器**（配置文件不走 `/raft reload`；只有 Excel 表走 `/raft reload`） |
| 相关的表 | [表-engine.Accessory](表-engine.Accessory)、[表-engine.Action](表-engine.Action)、[表-engine.Cue](表-engine.Cue)、[表-engine.DamageText](表-engine.DamageText)、[表-engine.Decal](表-engine.Decal)、[表-engine.Dialog](表-engine.Dialog)、[表-engine.DialogInput](表-engine.DialogInput)、[表-engine.Emote](表-engine.Emote)、[表-engine.HealthBar](表-engine.HealthBar)、[表-engine.HudRule](表-engine.HudRule)、[表-engine.Icon](表-engine.Icon)、[表-engine.ItemSkin](表-engine.ItemSkin)、[表-engine.KeyBind](表-engine.KeyBind)、[表-engine.Model](表-engine.Model)、[表-engine.Slot](表-engine.Slot)、[表-engine.Sound](表-engine.Sound)、[表-engine.Tooltip](表-engine.Tooltip)、[表-engine.Ui](表-engine.Ui)、[表-engine.WindowSkin](表-engine.WindowSkin)、[表-engine.WorldMusic](表-engine.WorldMusic) |

## 选项

| 选项 | 大白话意思 | 默认值 | 可以填什么 | 改了会怎样 |
|---|---|---|---|---|
| `pack-auto-build` | 启动后和每次重读表后，自动生成资源包文件 | `true` | true / false | false = 要手动 `/raftengine pack build` |
| `pack-auto-reload` | 资源包有变化时，自动执行下面的 `ce-reload-command` | `true` | true / false | false = 要手动执行 CraftEngine 的重载 |
| `ce-reload-command` | 让 CraftEngine 重新生成并托管资源包的控制台指令 | `"ce reload all"` | 一条控制台指令 | 默认 `ce reload all`；在线玩家会被重发资源包 |
| `push-mode` | 玩家怎么收到新资源包 | `join` | `join` = 下次进服收到；`push` = 立刻重发 | push 会打断在线玩家 |
| `pack-check-seconds` | 进服后等客户端报告资源包加载的秒数（资源包是强制的，拒绝的玩家不让进服） | `10` | 正整数（秒） | 越小越容易把网慢的玩家当成没加载 |
| `fallback-text` | 没装资源包的玩家，用纯文字代替图标 | `true` | true / false | false = 这些玩家看到空白或乱码 |
| `refresh-on-join` | 玩家进服时，重新给背包里表内物品套外观 | `true` | true / false | false = 外观要等下次刷新 |
| `refresh-per-tick` | 进服刷新时每 tick 处理几个玩家，其余排队 | `5` | 正整数 | 越大刷新越快，越吃服务器 |
| `boss-hud` | 用 BetterHud 画 Boss 血条，代替原版 Boss 血条 | `false` | true / false | true = 改用 HUD 血条 |
| `boss-hud-range` | 玩家只看到多少格内 Boss 的 HUD | `50` | 正整数（格） | 越大越远也看得到 |
| `hud-refresh-ticks` | 金币/点券缓存的刷新间隔 | `20` | 整数（tick），不低于 10 | 越小越实时、越吃服务器 |
| `cue-min-interval-ticks` | 同一个玩家同一个提示的最小间隔 | `5` | 整数（tick） | 越大，连续触发时越不重复放 |
| `max-cues-per-tick` | 全服每 tick 最多放多少个提示 | `40` | 正整数 | 越小越不卡，但繁忙时提示会丢 |
| `max-particles-per-cue` | 一个提示最多放多少粒子 | `100` | 正整数 | 超过的被截断 |
| `mod-channel` | 是否开启和客户端模组的通信频道 | `true` | true / false | false = 所有人都当没装模组（基础层） |
| `mod-hello-timeout-seconds` | 频道注册后，多少秒内没收到模组的握手，就当没装 | `5` | 正整数（秒） | 越小越快放弃 |
| `mod-max-packets-per-second` | 每个玩家每秒最多收多少个模组入站包，超出丢弃 | `30` | 正整数 | 防刷包 |
| `mod-max-bytes-per-second` | 每个玩家每秒出站（变量/槽更新）字节上限，超出时只保留最新值 | `4096` | 正整数（字节） | 越大数据越实时，流量越大 |
| `key-max-per-second` | 每个玩家每秒最多处理多少次按键 | `10` | 正整数 | 防连点 |
| `ui-sync-ticks` | 界面变量批量下发的最小间隔 | `5` | 整数（tick），不低于 2 | 5 = 每秒约 4 次；越小越实时 |
| `ui-max-vars` | 一个界面最多多少个变量 | `32` | 正整数 | 超出的变量不下发 |
| `ui-max-layout-bytes` | 一个界面编译后布局 JSON 的字节上限 | `65536` | 正整数（字节） | 超过的界面打不开 |
| `mod-download-url` | 模组版本不符时，提示玩家去哪里下载 | `""` | 网址；空 = 不提示 | 上线前要填 |
| `emote.enabled` | 是否开启 `/emote` | `true` | true / false | false = 玩家动作整个关掉 |
| `emote.max-active` | 同时在播模型动画的玩家上限 | `40` | 正整数 | 超出的改用原版替代动作 |
| `sit.enabled` | 是否开启 `/sit` | `true` | true / false | false = 不能坐 |
| `sit.max-seated` | 同时坐着的玩家上限 | `60` | 正整数 | 超出的坐不下 |
| `sit.stand-on-hurt` | 坐着时受伤是否自动站起 | `true` | true / false | 按「大白话意思」改；改完重启服务器生效 |
| `sit.y-offset` | 座椅相对玩家脚的高度（米） | `-0.6` | 小数，负数 = 往下 | 看过实机再调；坐高了/低了就改这个 |
| `decal.enabled` | 是否开启地面贴图（预警圈、传送阵） | `true` | true / false | false = 都不画 |
| `decal.mob-windup` | 怪物技能前摇时，是否用地面贴图画预警圈 | `true` | true / false | false = 只画红色粒子圈 |
| `decal.max-decals` | 全服贴图实体上限 | `64` | 正整数 | 超出的新贴图被拒绝，每分钟警告一次 |
| `decal.max-visible-per-viewer` | 每个玩家最多看到多少个贴图（最近的优先） | `16` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |
| `decal.view-range` | 超过多少格没人看得见贴图 | `40` | 数字（格） | 按「大白话意思」改；改完重启服务器生效 |
| `decal.viewer-refresh-ticks` | 观看者刷新间隔 | `10` | 整数（tick） | 越小越及时、越吃服务器 |
| `decal.pass-budget-micros` | 一轮观看者刷新最多花多少微秒，到点下一轮接着做 | `1000` | 整数（微秒） | 越小越不卡 |
| `decal.fallback-points` | 没装资源包的玩家看到的粒子圈有多少个点 | `16` | 正整数 | 越大越圆、越吃服务器 |
| `decal.text-scale-per-block` | 文字贴图每格直径对应的显示缩放 | `5.0` | 小数 | 文字贴图大了/小了就调它 |
| `healthbar.enabled` | 是否开启怪物头顶血条 | `true` | true / false | false = 不画（装了模组的玩家由模组画则不受影响，见模组开关） |
| `healthbar.max-bars` | 全服血条实体上限（Boss 优先） | `120` | 正整数 | 超出后普通怪暂时没血条 |
| `healthbar.max-visible-per-viewer` | 每个玩家最多看到多少个血条 | `12` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |
| `healthbar.refresh-ticks` | 观看者刷新间隔；被打时会立刻刷新一次 | `10` | 整数（tick） | 按「大白话意思」改；改完重启服务器生效 |
| `healthbar.pass-budget-micros` | 一轮刷新最多花多少微秒 | `1000` | 整数（微秒） | 按「大白话意思」改；改完重启服务器生效 |
| `healthbar.text-flush-ticks` | 血量变化的怪，多久刷新一次文字（每轮最多 40 只） | `2` | 整数（tick） | 按「大白话意思」改；改完重启服务器生效 |
| `healthbar.idle-remove-ticks` | 没人看这么久后，显示实体被移除（记录保留） | `200` | 整数（tick） | 按「大白话意思」改；改完重启服务器生效 |
| `damage-text.enabled` | 是否开启伤害飘字 | `true` | true / false | 开启时 CraftEngine 自带的 `damage-indicator` 必须保持关闭 |
| `damage-text.max-active` | 全服同时飘着的数字上限 | `60` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |
| `damage-text.max-per-attacker-per-second` | 每个攻击者每秒最多产生多少个数字 | `8` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |
| `damage-text.max-new-per-tick` | 每 tick 最多新增多少个数字 | `10` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |
| `damage-text.merge-ticks` | 同一对攻击者和目标在这么多 tick 内的多次伤害合并成一个数字 | `3` | 整数（tick） | 按「大白话意思」改；改完重启服务器生效 |
| `damage-text.big-number-from` | 伤害不小于这个数时写成「1.2万」 | `10000` | 整数 | 按「大白话意思」改；改完重启服务器生效 |
| `key-fallback` | 总开关：没装模组的玩家的 F 键/潜行连按/G 键/Q 键退路 | `true` | true / false | false = 这几个键完全不碰 |
| `key-fallback-swap-default` | F 键是否对从没执行过 `/keys swap` 的玩家也触发 | `false` | true / false | false = 只在手拿菜单物品时触发 |
| `key-fallback-sneak-default` | 连按潜行退路的默认状态 | `false` | true / false | 按「大白话意思」改；改完重启服务器生效 |
| `key-fallback-drop-default` | Q 键退路的默认状态 | `false` | true / false | true = 玩家按 Q 就不能丢东西了 |
| `key-fallback-double-sneak-ms` | 两次潜行相隔多少毫秒内算连按 | `350` | 整数（毫秒） | 越大越容易误触发 |
| `key-fallback-max-per-second` | 每个玩家三种退路合计每秒最多触发几次 | `5` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |
| `quick-actions-pack` | 是否写入 G 键快捷动作用的数据包（服务器只在启动时读） | `true` | true / false | 首次部署和改了按钮后要重启服务器 |
| `quick-actions-title` | G 键快捷动作对话框的标题 | `快捷动作` | 文字 | 只改显示 |
| `quick-actions-max-buttons` | G 键对话框最多多少个按钮 | `20` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |
| `dialog-timeout-seconds` | 对话框打开后多久没回应就忘掉 | `120` | 正整数（秒） | 按「大白话意思」改；改完重启服务器生效 |
| `dialog-max-pending` | 每个玩家最多同时有多少个未回应的对话框，超出时丢弃最早的 | `4` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |
| `dialog-min-interval-ms` | 每个玩家两次打开对话框的最小间隔 | `500` | 整数（毫秒） | 按「大白话意思」改；改完重启服务器生效 |
| `model-auto-import` | 重读表时，是否自动导入改过的 `.bbmodel` | `false` | true / false | false = 只在手动 `/raftengine model import` 时导入 |
| `model-import-min-seconds` | 两次模型导入之间至少隔多少秒（BetterModel 每次会重读全部模型） | `30` | 正整数（秒） | 按「大白话意思」改；改完重启服务器生效 |
| `model-max-instances` | 宠物/NPC/摆件模型同时存在的上限 | `150` | 正整数 | 超出的保留原版外观 |
| `accessory-max-total` | 全服背饰挂件上限 | `60` | 正整数 | 超出的新挂件只有主人自己看得见 |
| `music-category` | 背景音乐走哪个音量滑条 | `MUSIC` | MUSIC / RECORDS / AMBIENT | 玩家在音量设置里调对应滑条 |
| `ui-max-list-rows` | 一个列表变量最多多少行 | `100` | 正整数 | 按「大白话意思」改；改完重启服务器生效 |
| `ui-max-list-bytes` | 一个列表变量编码后的字节上限，超出的行被截掉并警告一次 | `24576` | 正整数（字节） | 按「大白话意思」改；改完重启服务器生效 |
| `key-hold-default-seconds` | 按键表某行没有有效的 `hold_max` 时，「按住」默认最长多少秒 | `30` | 正整数（秒） | 按「大白话意思」改；改完重启服务器生效 |
| `slot-compare` | 额外格是否显示悬停对比提示 | `true` | true / false | 按「大白话意思」改；改完重启服务器生效 |
| `mod-draw-decals` | 装了模组的玩家，地面贴图是否由模组画 | `true` | true / false | false = 一律由服务器画 |
| `mod-draw-bars` | 装了模组的玩家，头顶血条是否由模组画 | `true` | true / false | false = 一律由服务器画 |
| `mod-draw-damage-text` | 装了模组的玩家，伤害飘字是否由模组画 | `true` | true / false | false = 一律由服务器画 |
| `mod-world-max-bytes-per-second` | 每个模组玩家每秒出站的血条/贴图/飘字数据字节上限 | `1024` | 正整数（字节） | 超出时只保留最新值 |
| `mod-world-flush-ticks` | 待发送的世界数据多久发一次 | `2` | 整数（tick），不低于 1 | 按「大白话意思」改；改完重启服务器生效 |
| `healthbar-mod-max-visible-per-viewer` | 模组玩家同时看到的血条数 | `24` | 正整数（客户端硬上限 40） | 按「大白话意思」改；改完重启服务器生效 |

## 相关

- 看不懂的词见 [[术语表]]。
- 全部页面见 [[Home]]。
