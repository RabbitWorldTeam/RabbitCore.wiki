# 任务箱与 FTB 周常

安装 RabbitCore 时，两端都需安装 Architectury API、FTB Library、FTB Teams、FTB Quests 和 FTB XMod Compat。[依赖版本](https://github.com/RabbitWorldTeam/RabbitCore/blob/master/docs/neoforge.md)

## 任务箱

放置 `rabbitcore:rabbit_chest`，把放置提示中的 `questId` 添加到 FTB Quests **子任务**标签。玩家打开绑定后的箱子时会触发子任务完成。使用 `/rabbitcore chests list` 查看登记位置和标识。

## 周常与工程订单

在 FTB Quests **任务**上添加 `rabbit_weekly` 标签，并关闭 FTB 自带的「可重复」。周常在香港时间每周一 04:00 重置，跨周停机时会在开服后补做刷新。

工程订单还需添加 `rabbit_engineering_order`，并配置三个消耗型交付子任务。清单按站台翻新、隧道加固、港口扩建依次轮换。

| 子任务标签 | 目标 |
| --- | --- |
| `quest_damage` | 队员对怪物累计造成 6657 点伤害 |
| `quest_damage_deep_dark` | 对深暗之域内的监守者累计造成 500 点伤害 |

[完整任务设置与验证](https://github.com/RabbitWorldTeam/RabbitCore/blob/master/docs/neoforge.md#ftb-quests-周常)
