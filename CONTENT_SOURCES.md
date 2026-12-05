# 内容核对入口

本轮核对于 2026-12-05，对应星见雅 `0.4.389-skill-talisman-cast` 和绝区零 `0.5.174-talisman-skill-cast`。模组目录位于此网站项目同一工作区。网站内容依据本地运行源码与工坊发布说明核对。

| 网站内容 | 当前源码入口 |
| --- | --- |
| 星见雅基础属性、配方、制书、前置依赖 | `DST-MiYaBi/modmain.lua`、`modinfo.lua` |
| 巨兽熟练度与武痴狐狸条件 | `DST-MiYaBi/scripts/miyabi_boss_memory.lua`、`miyabi_martial_fox.lua` |
| 技能节点、洞察、世界存档、修行 | `DST-MiYaBi/scripts/miyabi_skilltree_preview.lua`、`miyabi_insight.lua`、`miyabi_skill_progress.lua`、`miyabi_daily_practice.lua` |
| 轮盘、四种术法、地图传送和筋斗云 | `DST-MiYaBi/scripts/miyabi_spellwheel.lua`、`miyabi_skill_cast.lua`、`miyabi_guard_talisman.lua`、`miyabi_skyfire.lua`、`miyabi_ice_seal.lua`、`miyabi_landstep.lua`、`miyabi_myth_cloud.lua` |
| 落霜、自动霜月、妖刀五段普攻与飞雪 | `DST-MiYaBi/scripts/miyabi_frost.lua`、`miyabi_moon.lua`、`miyabi_moon_echo.lua`、`miyabi_attack_cycle.lua`、`miyabi_wuwei_combat.lua` |
| 武器攻速、伤害、耐久和发卡 | `DST-MiYaBi/scripts/miyabi_wuwei_speed.lua`、`miyabi_weapon_damage.lua`、`miyabi_hairclip_damage.lua` |
| 背包吞噬、容量、护甲联动与护盾 | `DST-MiYaBi/scripts/miyabi_pack_devour.lua`、`miyabi_pack_layout.lua`、`miyabi_pack_armor.lua`、`components/miyabi_battle.lua` |
| 三套衣装、围巾及旧帽返还 | `DST-MiYaBi/scripts/miyabi_skins.lua`、`prefabs/miyabi_dawn_scarf.lua`、`prefabs/miyabi_retired_dawn_hat.lua` |
| 蜜瓜种植、收获及切片 | `DST-MiYaBi/scripts/miyabi_honeydew.lua`、`prefabs/miyabi_honeydew.lua` |
| 九种云岿山术法、首次施法供品、读档及抛符 | `DST-ZZZ/scripts/zzz/yunkui_rules.lua`、`zzz/yunkui_recipes.lua`、`zzz/yunkui.lua`、`zzz/talisman_animation.lua`、`zzz/talisman_knowledge.lua` |
| 绝区零属性、异常、抗性与伤害统计 | `DST-ZZZ/scripts/zzz_attributes.lua`、`zzz_anomaly_defs.lua`、`components/zzz_anomaly.lua`、`zzz_creature_resistance.lua`、`zzz_damage_meter.lua` |
| 角色身份、驱动盘、掉落与制作 | `DST-ZZZ/scripts/zzz_identity_selection.lua`、`zzz_factions.lua`、`zzz_drive_defs.lua`、`zzz_drive_loot.lua`、`modmain.lua` |
| 木箱、信标及退役物品 | `DST-ZZZ/scripts/zzz_crate_collect.lua`、`zzz_crate_upgrade.lua`、`zzz/beacon.lua`、`zzz/retired_materials.lua` |

两模组首页图标、现役衣柜、装备、灵魂、符纸、驱动盘及建筑配图由对应的现行 TEX 导出。蜜瓜按原 XML 裁取图集中的果实槽。衣柜默认使用 `miyabi_none`，站姿图取自 `art/joined_outfit_legs/双图集修复·三套站姿回读.png`。冰与凛刃说明图取自 `zzz_production/attribute_icons_v342/icons/` 的原稿。
