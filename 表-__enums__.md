# 表-__enums__

枚举表：规定某些列「只能填哪几个值」。Excel 里填中文别名即可（也可填英文名）。

文件：`tables/Data/__enums__.xlsx`。共享文件，**只能追加**，不要改别人的行。改完要导表，加了新枚举要重新编译插件。

## menu.ActionType

菜单按钮点击后的动作；用在：[表-menu.Button](表-menu.Button)

| 英文名 | 中文别名（Excel 里填这个） | 数值 | 说明 |
|---|---|---|---|
| `NONE` | 无 | 0 | 什么都不做 |
| `OPEN_MENU` | 打开菜单 | 1 | 参数填菜单ID |
| `PLAYER_CMD` | 玩家指令 | 2 | 以玩家身份执行，参数填指令(不带/)，{player}换成玩家名 |
| `CONSOLE_CMD` | 控制台指令 | 3 | 以控制台身份执行，参数同上 |
| `CLOSE` | 关闭 | 4 | 关闭菜单 |

## core.Currency

货币种类；用在：[表-shop.Goods](表-shop.Goods)

| 英文名 | 中文别名（Excel 里填这个） | 数值 | 说明 |
|---|---|---|---|
| `COINS` | 金币 | 0 | EssentialsX 金币 |
| `POINTS` | 点券 | 1 | PlayerPoints 点券 |

## npc.ClickAction

点击 NPC 后的动作；用在：[表-npc.NpcAction](表-npc.NpcAction)

| 英文名 | 中文别名（Excel 里填这个） | 数值 | 说明 |
|---|---|---|---|
| `OPEN_MENU` | 打开菜单 | 1 | 参数填菜单ID |
| `OPEN_SHOP` | 打开商店 | 2 | 参数填商店ID |
| `PLAYER_CMD` | 玩家指令 | 3 | 以玩家身份执行，参数填指令(不带/)，{player}换成玩家名 |
| `DISPLAY_ONLY` | 仅展示 | 4 | 不能点击，只用来展示模型（参数留空） |

## quest.QuestType

任务类型；用在：[表-quest.DailyQuest](表-quest.DailyQuest)

| 英文名 | 中文别名（Excel 里填这个） | 数值 | 说明 |
|---|---|---|---|
| `BREAK_BLOCK` | 挖方块 | 1 | 目标填方块名，空=任意 |
| `KILL_MOB` | 杀生物 | 2 | 目标填生物名，空=任意 |
| `HARVEST_CROP` | 收获作物 | 3 | 目标填作物方块名，空=任意 |
| `COOK_DISH` | 做料理 | 4 | 灶台领取料理(暂无计数来源) |
| `ONLINE_MINUTES` | 在线分钟 | 5 | 目标留空 |

## gear.Slot

装备栏位；用在：[表-gear.Gear](表-gear.Gear)

| 英文名 | 中文别名（Excel 里填这个） | 数值 | 说明 |
|---|---|---|---|
| `WEAPON` | 武器 | 1 | 主手 |
| `HELMET` | 头盔 | 2 | — |
| `CHEST` | 胸甲 | 3 | — |
| `LEGS` | 护腿 | 4 | — |
| `BOOTS` | 靴子 | 5 | — |
| `NECKLACE` | 项链 | 6 | 饰品栏(第二期) |
| `RING` | 戒指 | 7 | 饰品栏(第二期) |
| `CHARM` | 护符 | 8 | 饰品栏(第二期) |

## gear.Bind

绑定类型；用在：[表-gear.Gear](表-gear.Gear)

| 英文名 | 中文别名（Excel 里填这个） | 数值 | 说明 |
|---|---|---|---|
| `NONE` | 不绑定 | 0 | 从不绑定 |
| `ON_EQUIP` | 穿戴绑定 | 1 | 第一次生效时绑定 |
| `ON_OBTAIN` | 获得绑定 | 2 | 第二期 |

## gear.Attr

属性；用在：[表-gear.Gem](表-gear.Gem)

| 英文名 | 中文别名（Excel 里填这个） | 数值 | 说明 |
|---|---|---|---|
| `ATK` | 攻击 | 1 | — |
| `DEF` | 防御 | 2 | — |
| `HP` | 生命 | 3 | — |
| `CRIT_RATE` | 暴击率 | 4 | — |
| `CRIT_DMG` | 暴击伤害 | 5 | — |

## gear.FailResult

强化失败后果；用在：[表-gear.Enhance](表-gear.Enhance)

| 英文名 | 中文别名（Excel 里填这个） | 数值 | 说明 |
|---|---|---|---|
| `KEEP` | 不变 | 0 | 等级不变 |
| `DROP` | 降一级 | 1 | 等级 -1，最低 0 |

## skill.Effect

天赋效果；用在：[表-skill.Talent](表-skill.Talent)

| 英文名 | 中文别名（Excel 里填这个） | 数值 | 说明 |
|---|---|---|---|
| `ATK` | 攻击 | 1 | 并进 raft-gear 属性 |
| `DEF` | 防御 | 2 | — |
| `HP` | 生命 | 3 | — |
| `CRIT_RATE` | 暴击率 | 4 | — |
| `CRIT_DMG` | 暴击伤害 | 5 | — |
| `SAVE_DURABILITY` | 不耗耐久 | 6 | 百分比概率 |
| `EXTRA_DROP` | 额外掉落 | 7 | 百分比概率，第一个掉落物 +1 |

## skill.Kind

技能经验事件类型；用在：[表-skill.XpSource](表-skill.XpSource)

| 英文名 | 中文别名（Excel 里填这个） | 数值 | 说明 |
|---|---|---|---|
| `BLOCK_BREAK` | 挖方块 | 1 | 目标填方块名 |
| `KILL` | 击杀 | 2 | 目标填生物名，空=任意敌对生物 |
| `FISH` | 钓鱼 | 3 | 目标填钓上来的物品名，空=任何 |
| `BREED` | 繁殖 | 4 | 目标填生物名，空=任意动物 |

## mob.Trigger

怪物技能触发时机；用在：[表-mob.MobSkill](表-mob.MobSkill)

| 英文名 | 中文别名（Excel 里填这个） | 数值 | 说明 |
|---|---|---|---|
| `TIMER` | 定时 | 1 | 每隔N tick试一次 |
| `DAMAGED` | 受伤 | 2 | 被玩家打伤时试一次 |
| `HP_BELOW` | 血量低于 | 3 | 血量第一次低于百分比时放一次 |
| `DEATH` | 死亡 | 4 | 死亡时放一次 |

## mob.SkillKind

怪物技能效果类型；用在：[表-mob.MobSkill](表-mob.MobSkill)

| 英文名 | 中文别名（Excel 里填这个） | 数值 | 说明 |
|---|---|---|---|
| `AREA_DAMAGE` | 范围伤害 | 1 | — |
| `DASH` | 冲刺 | 2 | — |
| `PROJECTILE` | 投射物 | 3 | — |
| `POTION` | 药水 | 4 | — |
| `SUMMON` | 召唤 | 5 | — |
| `HEAL` | 回血 | 6 | — |
| `TELEPORT` | 瞬移 | 7 | — |
| `STUN` | 眩晕 | 8 | — |

## mob.Shot

投射物种类；用在：[表-mob.MobSkill](表-mob.MobSkill)

| 英文名 | 中文别名（Excel 里填这个） | 数值 | 说明 |
|---|---|---|---|
| `ARROW` | 箭 | 1 | — |
| `FIREBALL` | 火球 | 2 | — |
| `WITHER_SKULL` | 凋零头 | 3 | — |
| `SNOWBALL` | 雪球 | 4 | — |

## mob.BarColor

Boss血条颜色；用在：[表-mob.Monster](表-mob.Monster)

| 英文名 | 中文别名（Excel 里填这个） | 数值 | 说明 |
|---|---|---|---|
| `RED` | 红 | 1 | — |
| `PINK` | 粉 | 2 | — |
| `BLUE` | 蓝 | 3 | — |
| `GREEN` | 绿 | 4 | — |
| `YELLOW` | 黄 | 5 | — |
| `PURPLE` | 紫 | 6 | — |
| `WHITE` | 白 | 7 | — |

## mob.Announce

Boss击杀公告范围；用在：[表-mob.Monster](表-mob.Monster)

| 英文名 | 中文别名（Excel 里填这个） | 数值 | 说明 |
|---|---|---|---|
| `SERVER` | 全服 | 1 | — |
| `WORLD` | 同世界 | 2 | — |
| `NONE` | 不播 | 3 | — |

## engine.ActionType

界面按钮/按键的动作类型；用在：[表-engine.Action](表-engine.Action)、[表-engine.Ui](表-engine.Ui)

| 英文名 | 中文别名（Excel 里填这个） | 数值 | 说明 |
|---|---|---|---|
| `NONE` | 无 | 0 | 只用于界面退路；动作表里不要用 |
| `OPEN_MENU` | 打开菜单 | 1 | 参数填 raft-menu 的菜单ID |
| `PLAYER_CMD` | 玩家指令 | 2 | 以玩家身份执行，参数填指令(不带/)，{player}换成玩家名 |
| `CONSOLE_CMD` | 控制台指令 | 3 | 以控制台身份执行，参数同上，慎用 |
| `OPEN_UI` | 打开界面 | 4 | 参数填引擎界面ID(engine.Ui) |
| `CLOSE_UI` | 关闭界面 | 5 | 关闭玩家当前的引擎界面 |
| `PLUGIN` | 插件处理 | 6 | 参数填 EngineApi.registerAction 注册的处理器ID |

## engine.KeyFallback

没装模组的玩家怎么触发按键动作；用在：[表-engine.KeyBind](表-engine.KeyBind)

| 英文名 | 中文别名（Excel 里填这个） | 数值 | 说明 |
|---|---|---|---|
| `NONE` | 无 | 0 | 没装模组就不能用这个键 |
| `SWAP_HAND` | 换手键F | 1 | 按换手键 F |
| `DOUBLE_SNEAK` | 潜行连按 | 2 | 快速连按两次潜行 |
| `QUICK_ACTION` | 快捷动作G | 3 | 快捷动作键 G |
| `DROP_ITEM` | 丢弃键Q | 4 | 按丢弃键 Q（只在手持菜单物品或玩家用 /keys 打开时拦截） |

## 相关

- [[表-__beans__]]
- [[术语表]]
