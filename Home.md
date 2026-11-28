# 竹筏服开发 Wiki

这是开发用的查表 Wiki：想知道「每张 Excel 表是干什么的、每个字段每个选项是什么意思」，在这里查。

**想知道某个表/某个配置是什么意思 → 看配置速查**：[战斗状态](配置-战斗状态)、[Boss](配置-Boss)、[核心物品](配置-核心物品)、[签到与在线](配置-签到与在线)、[副本](配置-副本)、[表现引擎](配置-表现引擎)、[装备](配置-装备)、[礼包](配置-礼包)、[公会](配置-公会)、[岛屿](配置-岛屿)、[掉落](配置-掉落)、[邮件](配置-邮件)、[市场](配置-市场)、[菜单](配置-菜单)、[小功能](配置-小功能)、[怪物](配置-怪物)、[NPC](配置-NPC)、[宠物](配置-宠物)、[任务与通行证](配置-任务与通行证)、[商店](配置-商店)、[技能](配置-技能)、[刷怪装置](配置-刷怪装置)、[堆叠](配置-堆叠)、[仓库](配置-仓库)、[结构](配置-结构)、[跨服同步](配置-跨服同步)、[资源世界](配置-资源世界)。

## 怎么查

- **按模块找**：下面「按模块查」，每个模块列出它的表和配置。
- **按「我想改 X」找**：下面「常见查询」。
- **不认识的词**：[[术语表]]。
- **怎么让改动生效**：[[改表指南]]；表改完导表后 `/raft reload`，配置文件改完要重启。

## 常见查询：我想改……

### 改表（Excel）

| 我想…… | 去哪页 |
|---|---|
| 改强化成功率、消耗、失败后果 | [表-gear.Enhance](表-gear.Enhance) |
| 改装备的攻击/防御/生命/暴击 | [表-gear.Gear](表-gear.Gear) |
| 改宝石数值和镶嵌费用 | [表-gear.Gem](表-gear.Gem) |
| 改防御公式常数、基础暴击伤害 | [表-gear.Rule](表-gear.Rule) |
| 改称号属性 | [表-gear.Title](表-gear.Title) |
| 改技能每日经验上限、升级经验曲线 | [表-skill.Skill](表-skill.Skill) |
| 改天赋效果和花费 | [表-skill.Talent](表-skill.Talent) |
| 改挖/杀/钓给多少经验 | [表-skill.XpSource](表-skill.XpSource) |
| 改洗点花费 | [表-skill.SkillRule](表-skill.SkillRule) |
| 改怪的血量、攻击、防御 | [表-mob.Monster](表-mob.Monster) |
| 改怪的技能效果和冷却 | [表-mob.MobSkill](表-mob.MobSkill) |
| 改 Boss 伤害排名奖励 | [表-boss.RankReward](表-boss.RankReward) |
| 改狩猎区的点数和召唤的 Boss | [表-boss.Hunt](表-boss.Hunt) |
| 改副本人数、门票、每日次数、限时 | [表-dungeon.Dungeon](表-dungeon.Dungeon) |
| 改副本每一波刷什么怪 | [表-dungeon.Wave](表-dungeon.Wave) |
| 改副本通关奖励 | [表-dungeon.Reward](表-dungeon.Reward) |
| 改每日任务内容和奖励 | [表-quest.DailyQuest](表-quest.DailyQuest) |
| 改通行证每级奖励 | [表-quest.PassLevel](表-quest.PassLevel) |
| 改签到奖励 | [表-daily.SignIn](表-daily.SignIn) |
| 改在线奖励档位 | [表-daily.OnlineReward](表-daily.OnlineReward) |
| 改岛心每级半径和升级费用 | [表-island.CoreLevel](表-island.CoreLevel) |
| 改料理配方 | [表-island.Recipe](表-island.Recipe) |
| 改刷矿概率 | [表-island.OreGen](表-island.OreGen) |
| 改作物离线补长时间 | [表-island.Crop](表-island.Crop) |
| 改商店商品价格和限购 | [表-shop.Goods](表-shop.Goods) |
| 改兑换码和有效期 | [表-gift.GiftCode](表-gift.GiftCode) |
| 改新手礼包 | [表-gift.Starter](表-gift.Starter) |
| 改仓库解锁价格 | [表-storage.StoragePage](表-storage.StoragePage) |
| 改公会人数上限和升级费用 | [表-guild.GuildLevel](表-guild.GuildLevel) |
| 改宠物效果 | [表-pet.Pet](表-pet.Pet) |
| 改刷怪装置的怪和间隔 | [表-spawner.Spawner](表-spawner.Spawner) |
| 改怪物掉落 | [表-loot.Loot](表-loot.Loot) |
| 改自动公告 | [表-misc.Announcement](表-misc.Announcement) |
| 改电梯 | [表-misc.Elevator](表-misc.Elevator) |
| 改 NPC 点击动作 | [表-npc.NpcAction](表-npc.NpcAction) |
| 改菜单和按钮 | [表-menu.Button](表-menu.Button) |
| 加一个新物品 | [表-core.Item](表-core.Item) |

### 改配置文件（`config.yml`）

| 我想…… | 去哪页 |
|---|---|
| 改资源世界重置周期、边界大小 | [配置-RaftWorld](配置-RaftWorld) |
| 改战斗状态持续多久、战斗中禁用指令 | [配置-RaftBattle](配置-RaftBattle) |
| 改每天几个任务、赛季编号、高级通行证价格 | [配置-RaftQuest](配置-RaftQuest) |
| 改在线防挂机分钟数 | [配置-RaftDaily](配置-RaftDaily) |
| 改公会创建费用 | [配置-RaftGuild](配置-RaftGuild) |
| 改邮件保留天数、邮资 | [配置-RaftMail](配置-RaftMail) |
| 改市场抽成、上架时限 | [配置-RaftMarket](配置-RaftMarket) |
| 改每岛刷怪装置上限 | [配置-RaftSpawner](配置-RaftSpawner) |
| 改同种怪堆叠上限 | [配置-RaftStack](配置-RaftStack) |
| 改副本同时场次数 | [配置-RaftDungeon](配置-RaftDungeon) |
| 改全服怪物数量上限 | [配置-RaftMob](配置-RaftMob) |
| 开启结构生成 | [配置-RaftStructure](配置-RaftStructure) |
| 改资源包托管地址、模组下载页 | [配置-RaftEngine](配置-RaftEngine) |
| 改岛屿间距、初始保护半径 | [配置-BentoBox](配置-BentoBox) |
| 关掉传送指令、改基础指令 | [配置-EssentialsX](配置-EssentialsX) |

## 按模块查

| 模块 | 表 | 配置 |
|---|---|---|
| Boss（RaftBoss） | [Hunt](表-boss.Hunt)、[HuntMob](表-boss.HuntMob)、[RankReward](表-boss.RankReward) | [配置-RaftBoss](配置-RaftBoss) |
| NPC（RaftNpc） | [NpcAction](表-npc.NpcAction) | [配置-RaftNpc](配置-RaftNpc) |
| 仓库（RaftStorage） | [StoragePage](表-storage.StoragePage) | 无 |
| 任务与通行证（RaftQuest） | [DailyQuest](表-quest.DailyQuest)、[PassLevel](表-quest.PassLevel) | [配置-RaftQuest](配置-RaftQuest) |
| 公会（RaftGuild） | [GuildLevel](表-guild.GuildLevel) | [配置-RaftGuild](配置-RaftGuild) |
| 刷怪装置（RaftSpawner） | [Spawner](表-spawner.Spawner) | [配置-RaftSpawner](配置-RaftSpawner) |
| 副本（RaftDungeon） | [Dungeon](表-dungeon.Dungeon)、[Reward](表-dungeon.Reward)、[Wave](表-dungeon.Wave) | [配置-RaftDungeon](配置-RaftDungeon) |
| 商店（RaftShop） | [Goods](表-shop.Goods)、[Shop](表-shop.Shop) | [配置-RaftShop](配置-RaftShop) |
| 宠物（RaftPet） | [Pet](表-pet.Pet) | 无 |
| 小功能（RaftMisc） | [Announcement](表-misc.Announcement)、[Elevator](表-misc.Elevator) | [配置-RaftMisc](配置-RaftMisc) |
| 岛屿（RaftIsland） | [CoreLevel](表-island.CoreLevel)、[Crop](表-island.Crop)、[OreGen](表-island.OreGen)、[Recipe](表-island.Recipe) | [配置-RaftIsland](配置-RaftIsland) |
| 怪物（RaftMob） | [MobSkill](表-mob.MobSkill)、[Monster](表-mob.Monster) | [配置-RaftMob](配置-RaftMob) |
| 技能（RaftSkill） | [LevelReward](表-skill.LevelReward)、[Skill](表-skill.Skill)、[SkillRule](表-skill.SkillRule)、[Talent](表-skill.Talent)、[XpSource](表-skill.XpSource) | [配置-RaftSkill](配置-RaftSkill) |
| 掉落（RaftLoot） | [Loot](表-loot.Loot) | [配置-RaftLoot](配置-RaftLoot) |
| 核心物品（RaftCore） | [Item](表-core.Item) | 无 |
| 礼包（RaftGift） | [GiftCode](表-gift.GiftCode)、[Starter](表-gift.Starter) | [配置-RaftGift](配置-RaftGift) |
| 签到与在线（RaftDaily） | [OnlineReward](表-daily.OnlineReward)、[SignIn](表-daily.SignIn) | [配置-RaftDaily](配置-RaftDaily) |
| 菜单（RaftMenu） | [Button](表-menu.Button)、[Menu](表-menu.Menu) | 无 |
| 表现引擎（RaftEngine） | [Accessory](表-engine.Accessory)、[Action](表-engine.Action)、[Cue](表-engine.Cue)、[DamageText](表-engine.DamageText)、[Decal](表-engine.Decal)、[Dialog](表-engine.Dialog)、[DialogInput](表-engine.DialogInput)、[Emote](表-engine.Emote)、[HealthBar](表-engine.HealthBar)、[HudRule](表-engine.HudRule)、[Icon](表-engine.Icon)、[ItemSkin](表-engine.ItemSkin)、[KeyBind](表-engine.KeyBind)、[Model](表-engine.Model)、[Slot](表-engine.Slot)、[Sound](表-engine.Sound)、[Tooltip](表-engine.Tooltip)、[Ui](表-engine.Ui)、[WindowSkin](表-engine.WindowSkin)、[WorldMusic](表-engine.WorldMusic) | [配置-RaftEngine](配置-RaftEngine) |
| 装备（RaftGear） | [Enhance](表-gear.Enhance)、[Gear](表-gear.Gear)、[Gem](表-gear.Gem)、[Rule](表-gear.Rule)、[Title](表-gear.Title) | [配置-RaftGear](配置-RaftGear) |

没有表的模块的配置：[配置-RaftStack](配置-RaftStack)、[配置-RaftStructure](配置-RaftStructure)、[配置-RaftSync](配置-RaftSync)、[配置-RaftWorld](配置-RaftWorld)、[配置-RaftMail](配置-RaftMail)、[配置-RaftMarket](配置-RaftMarket)、[配置-RaftBattle](配置-RaftBattle)。
没有配置文件的自研插件：RaftCore、RaftMenu、RaftPet、RaftStorage、RaftProxy（它的签名密钥，不在仓库里）。

### 共享定义表

- [[表-__enums__]]：枚举（只能填哪几个值）
- [[表-__beans__]]：「一格塞多个值」的写法
- [[表-__tables__]]：导表登记表

### 第三方插件的配置

只写项目实际设置过的选项：[配置-BentoBox](配置-BentoBox)、[配置-CraftEngine](配置-CraftEngine)、[配置-BetterHud](配置-BetterHud)、[配置-BetterModel](配置-BetterModel)、[配置-TAB](配置-TAB)、[配置-HuskSync](配置-HuskSync)、[配置-EssentialsX](配置-EssentialsX)、[配置-LuckPerms](配置-LuckPerms)。

## 其他页面

| 页面 | 讲什么 |
|---|---|
| [[总览]] | 整个服的组成、玩家流程、旧 132 个插件的结果 |
| [[改表指南]] | 导表、热更新、物品号段、菜单和 NPC 怎么配、常见错误 |
| [[运维]] | 开关服、备份、日志、上传、上线清单 |
| [[引擎与模组]] | 装没装模组各看到什么、怎么发模组、按键、美术文件放哪 |
| [[插件对照表]] | 旧 132 个插件逐个去了哪里 |
| [[待测与待定]] | 实机测试清单、待服主确认的事 |
| [[开发方式]] | 这个项目怎么用 AI 做出来 |
| [[术语表]] | 配置和表里的词 |

### 玩法索引（每页一句话，指向表和配置）

- [[岛屿|玩法-岛屿]]
- [[装备|玩法-装备]]
- [[技能|玩法-技能]]
- [[怪物与Boss|玩法-怪物与Boss]]
- [[副本|玩法-副本]]
- [[任务与通行证|玩法-任务与通行证]]
- [[公会|玩法-公会]]
- [[宠物|玩法-宠物]]
- [[市场与商店|玩法-市场与商店]]
- [[邮件与礼包|玩法-邮件与礼包]]
- [[仓库|玩法-仓库]]
- [[刷怪装置|玩法-刷怪装置]]
- [[掉落|玩法-掉落]]
- [[结构|玩法-结构]]
- [[资源世界|玩法-资源世界]]
- [[其他功能|玩法-其他功能]]

## 约定

- 数值（经验、价格、概率）都是表里的示例值，以表为准。
- 密钥、口令一律不记录，只写「密钥，不在仓库里」。
- 完整的原始资料在代码仓库的 `docs/` 里，最全的是 `docs/最终交付.md`。
