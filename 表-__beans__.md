# 表-__beans__

结构表：规定「一格里塞多个值」时，值怎么拼。比如料理材料写成 `1001,3;1002,2`：每个元素用逗号拆字段，多个元素用分号分开。

文件：`tables/Data/__beans__.xlsx`。共享文件，只能追加。

## island.Ingredient

料理材料：物品ID,数量；字段之间用 `,` 分隔；用在：[表-island.Recipe](表-island.Recipe)

| 字段名 | 类型 | 说明 |
|---|---|---|
| `item` | 整数，必须是 [表-core.Item](表-core.Item) 里已有的编号 | — |
| `count` | 整数，1–64 | — |

## gift.Reward

礼包奖励：一种物品和数量；字段之间用 `,` 分隔；用在：[表-gift.GiftCode](表-gift.GiftCode)、[表-gift.Starter](表-gift.Starter)

| 字段名 | 类型 | 说明 |
|---|---|---|
| `item` | 文字 | — |
| `count` | 整数，1–2304 | — |

## dungeon.Pos

副本坐标:x,y,z；字段之间用 `,` 分隔；用在：[表-dungeon.Dungeon](表-dungeon.Dungeon)、[表-dungeon.Wave](表-dungeon.Wave)

| 字段名 | 类型 | 说明 |
|---|---|---|
| `x` | 小数 | — |
| `y` | 小数 | — |
| `z` | 小数 | — |

## 相关

- [[表-__enums__]]
- [[术语表]]
