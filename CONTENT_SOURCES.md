# 内容核对入口

本轮核对于 2026-12-03。星见雅为 `0.4.224-outfit-preview-arms`，绝区零为 `0.5.139-daylight-moonphase-talismans`。此页记录源码依据与网页资源，游戏内效果仍待实机复核。

源目录为网站仓库同级上两层的 `DST-MiYaBi/` 与 `DST-ZZZ/`。先读两边的 `modinfo.lua`；更新正文后再修改页面对应版本。

| 网站内容 | 当前源码入口 |
| --- | --- |
| 三维、配方、角色依赖版本 | `DST-MiYaBi/modmain.lua` |
| 五刀属性、空挥与 3 秒续接窗口 | `DST-MiYaBi/scripts/miyabi_attack_cycle.lua` |
| 妖刀、飞雪、背包联动位面与旧档返还 | `DST-MiYaBi/scripts/prefabs/miyabi_wuwei.lua`、`miyabi_wuwei_combat.lua`、`miyabi_wuwei_legacy.lua` |
| 妖刀范围冰伤、砍树、收割与攻速 | `DST-MiYaBi/scripts/miyabi_wuwei_area.lua`、`miyabi_wuwei_chop.lua`、`miyabi_wuwei_speed.lua`、`prefabs/miyabi_wuwei.lua` |
| 帽子眼球伞升级 | `DST-MiYaBi/scripts/miyabi_hat_upgrade.lua` |
| 独立帽子与护甲隐藏 | `DST-MiYaBi/modinfo.lua`、`scripts/miyabi_equipment_visuals.lua` |
| 技能文案与基础精通/掌控 | `DST-MiYaBi/scripts/miyabi_character_skills.lua`、`miyabi_character_profile.lua` |
| 落霜、霜月档位、按键与索敌 | `DST-MiYaBi/scripts/miyabi_frost.lua`、`components/miyabi_frost.lua`、`miyabi_moon.lua`、`miyabi_moon_echo.lua`、`miyabi_moon_input.lua` |
| 武痴狐狸巨兽记录与斩杀 | `DST-MiYaBi/scripts/miyabi_boss_memory.lua` |
| 暴击减冷却与护盾 | `DST-MiYaBi/scripts/components/miyabi_battle.lua` |
| 背包驱动盘加成、吞噬、格位与迁移 | `DST-MiYaBi/scripts/miyabi_pack_combat.lua`、`miyabi_pack_devour.lua`、`miyabi_pack_layout.lua`、`miyabi_pack_legacy.lua` |
| BACK/NECK 与帽内发卡 | `DST-MiYaBi/scripts/miyabi_equipment_slots.lua`、`miyabi_hat_hairclip.lua` |
| 套装、主副词条与未生效词条 | `DST-ZZZ/scripts/zzz_drive_defs.lua` |
| 属性、变种与独立异常条 | `DST-ZZZ/scripts/zzz_attributes.lua`、`zzz_anomaly_defs.lua`、`zzz_anomaly.lua`、`components/zzz_anomaly.lua` |
| 霜寒、碎冰、霜灼及紊乱 | `DST-ZZZ/scripts/zzz_anomaly_ice.lua`、`zzz_anomaly_status.lua` |
| 感电、灼烧、侵蚀及紊乱 | `DST-ZZZ/scripts/zzz_anomaly_shock.lua`、`zzz_anomaly_burn.lua`、`zzz_anomaly_corruption.lua`、`zzz_anomaly_attack_proc.lua` |
| 属性伤害、抗性与穿透取高 | `DST-ZZZ/scripts/zzz_elemental_damage.lua`、`zzz_attribute_resistance.lua`、`zzz_penetration.lua` |
| 异常条元素图标 | `DST-ZZZ/scripts/zzz_anomaly_defs.lua`、`zzz_anomaly_ui.lua` |
| 按实际扣血的伤害统计 | `DST-ZZZ/scripts/zzz_damage_meter.lua`、`zzz_damage_meter_ui.lua` |
| 两模组调试模式与默认值 | 两边 `modinfo.lua`、`DST-ZZZ/scripts/zzz_debug_runtime.lua` |
| 面板穿透与异常数值 | `DST-ZZZ/scripts/zzz_character_stats.lua` |
| 首领第70天解锁S、A/B 37.5/62.5、S/A/B 20/30/50与参与窗口 | `DST-ZZZ/scripts/zzz_drive_loot.lua` |
| 物品分类 | `DST-ZZZ/scripts/zzz/crafting_filters.lua` |
| 木箱样本收集与无限堆叠 | `DST-ZZZ/scripts/zzz_crate_collect.lua`、`zzz_crate_upgrade.lua`、`prefabs/zzz_crate.lua` |
| 符箓配方、洞穴天气、天光、月相与临时制作权限 | `DST-ZZZ/scripts/zzz/yunkui.lua`、`zzz/talisman_knowledge.lua` |
| 音像店、信标和退役内容返还 | `DST-ZZZ/modmain.lua`、`scripts/zzz/beacon.lua`、`prefabs/zzz_beacon.lua`、`zzz/retired_materials.lua`、`prefabs/zzz_retired_bangboo.lua` |
| 信标共享裂隙、原版效果与平稳抵达 | `DST-ZZZ/scripts/zzz/beacon.lua`、`zzz/beacon_fx.lua`、`prefabs/zzz_beacon_rift.lua` |

符箓图标取自 `zzz_production/yunkui_v54/qa/`、`daylight_moonphase_v146/` 与 `talisman_knowledge_v145/`。四套衣装图标由 `DST-MiYaBi/images/skin_icons/` 的现行 TEX 导出。

九种属性图标复用 `zzz_production/attribute_icons_v342/icons/` 中的透明原图，缩小导出为网页图片；不修改模组运行资源。

本轮新增核对入口：

| 内容 | 源码入口 |
| --- | --- |
| 飞雪角色校验与帽围巾专属穿戴 | `DST-MiYaBi/scripts/miyabi_wuwei_combat.lua`、`scripts/prefabs/miyabi_dawn_hat.lua`、`scripts/prefabs/miyabi_dawn_scarf.lua` |
| 属性特性自选、保存与变身 | `DST-ZZZ/scripts/zzz_identity_selection.lua`、`components/zzz_identity.lua`、`zzz_identity_screen.lua`、`zzz_specialties.lua` |
| 阵营目录与默认身份 | `DST-ZZZ/scripts/zzz_factions.lua`、`zzz_profile_identity.lua` |
| 生物物种与阵营抗性 | `DST-ZZZ/scripts/zzz_creature_resistance.lua` |
| 四套衣装、修行体质与预览动作 | `DST-MiYaBi/scripts/miyabi_skins.lua`、`miyabi_training_temperature.lua`、`AGENTS.md` v444、v496、v503、v504 |
