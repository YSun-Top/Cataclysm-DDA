# 传送技术（teleportation_tech）

把 Cataclysm-BN 的 `data/mods/teleportation_mod`（作者 Borsek，纯 Lua 实现）移植到本项目（CDDA 0.I-branch）。
移植没有复刻 BN 的 Lua 逻辑，而是改用 CDDA 引擎内置的 **translocator（传送门网络）**，因此整个 mod 是纯 JSON，不含任何脚本。

## 快速上手

1. 在世界里找 **传送网络图纸**（`schematics_teleportation`）。它被追加进了原版 `science` 与 `schematics` 掉落组，实验室、科学器材柜一类地方会出。
2. 读到 electronics 6 级并从图纸学会配方，做出 **传送遥控器**（`tp_remote`）。
3. 在想要标记的位置造一个 **传送锚点（折叠状态）**（`tp_anchor`），激活它 → 选相邻格子展开成 `f_tp_anchor`。
4. **检查（examine）展开后的锚点** → 弹窗给这扇门起名字 → 它就被登记进你的传送网络（登记数据存在角色存档里，跨会话保留）。
5. 之后随时使用遥控器：激活 → 在列表里挑一个门（右侧显示距离与该地块的地图预览）→ 确认后即可瞬间抵达。每次消耗遥控器 20 点电量。
6. 遥控器没电时，用同一个物品的第二个选项「接入电源充电」把它挂到载具电池、UPS 或太阳能背包上（850 W，`link_up` 机制）。
7. **传送基站**（`tp_station` → `f_tp_station`）是更强的门：除了当目的地，站在它旁边检查它会多出「Translocate」选项，不带遥控器也能跳走。适合当基地主门。
8. 收回设备：对展开状态用拆解命令（`EASY_DECONSTRUCT` + `deconstruct`），会返还对应物品。想彻底注销这扇门，请在拆解前检查一下取消登记。

## 物品清单

| id | 名称 | 说明 |
| --- | --- | --- |
| `tp_remote` | 传送遥控器 | TOOL，中/重型电池弹匣，`charges_per_use` 20；`use_action` = 施放 `tp_translocate` + `link_up` 充电 |
| `tp_anchor` | 传送锚点（折叠状态） | TOOL，`use_action` = `deploy_furn` → `f_tp_anchor` |
| `tp_station` | 传送基站（折叠状态） | TOOL，`use_action` = `deploy_furn` → `f_tp_station` |
| `f_tp_anchor` | 传送锚点 | 家具，旗标 `TRANSLOCATOR`，`examine_action: "translocator"` |
| `f_tp_station` | 传送基站 | 家具，旗标 `TRANSLOCATOR` + `TRANSLOCATOR_GREATER`，`examine_action: "translocator"` |
| `tp_translocate` | 空间置换 | SPELL，`effect: "translocate"`，`valid_targets: self`，`NON_MAGICAL` + `NO_FAIL` |
| `schematics_teleportation` | 传送网络图纸 | BOOK，`copy-from: schematics_generic`，read_skill electronics，6→10 级 |

配方都在 `CC_ELECTRONIC` / `CSC_ELECTRONIC_TOOLS` 下，`autolearn` 关闭，只能从图纸学（`book_learn` 6/7/9），另外仍要求 `skills_required` electronics 6/7/9。

## BN → CDDA 机制映射

| BN 的做法 | CDDA 本 mod 的做法 | 引擎位置 |
| --- | --- | --- |
| `game.iuse_functions["teleporter_anchor_use"]` + `map:set_furn_at` 手动放家具 | `use_action: { "type": "deploy_furn", "furn_type": "f_tp_anchor" }` | `deploy_furn_actor`（`src/iuse_actor.cpp`） |
| `storage.anchor_omt` / `station_pos` / `station_charge` / `station_placement_time` + `on_game_load` / `on_game_save` 钩子记账 | 家具旗标 `TRANSLOCATOR` + `examine_action: "translocator"`，登记进 `avatar::translocators`，随存档自动序列化 | `teleporter_list`（`src/magic_teleporter_list.cpp`）、`iexamine::translocator`（`src/iexamine.cpp`） |
| `gapi.place_player_overmap_at(anchor)` 落到锚点所在 OMT | `spell_effect::translocate` → `teleporter_list::place_avatar_overmap`，在目标 OMT 内搜索第一格 `TRANSLOCATOR` 家具并落位 | `src/magic_spell_effect.cpp`、`magic_teleporter_list.cpp` |
| `UiList` 手写目的地菜单（带坐标与 `rl_dist` 距离） | 引擎自带 `uilist` + imgui 回调，显示门名、距离与 overmap 预览 | `teleporter_list::choose_teleport_location` |
| 遥控器 `use_action` 六项菜单（传送 / 充电站 / 网络状态 / 移除 / Info / Config） | 遥控器两项：施放 `tp_translocate`、`link_up` 接电源；网络状态与距离直接看引擎列表 | `cast_spell_actor`、`link_up_actor` |
| 从电网 `distribution_grid` 抽 kJ 灌进电站的电量银行 | `link_up` 把遥控器接到载具电池 / UPS / 太阳能背包充电（`charge_rate: 850 W`） | `link_up_actor::use` |
| 拆家具后 `scan_omt_remove_furn` 手写扫全 OMT 找家具并 `create_item_at` 返还 | `EASY_DECONSTRUCT` + `deconstruct` 直接返还物品；mapgen 删除家具时引擎还会自动 `remove_translocator` | `src/mapgen.cpp` |

## 有意简化（或放弃）的部分

这些不是漏做，而是 0.I 的 JSON 层拿不到对应能力：

- **按距离计费**（BN：1 OMT 距离 = 1 单位电量）。道具施法只走 `charges_per_use`，与距离无关：`activity_handlers::spellcasting_finish` 对设备施法跳过 `consume_spell_cost`，只调用一次 `consume_charges( it, it->type->charges_to_use() )`。因此改成固定 20 点电量/次。
- **每座电站独立的充能银行 + 每小时被动涓流充电**。`charge_info`（relic 的 periodic/solar 涓流）只在 relic 实例层生效，`itype` 顶层不读取；EOC 也没有修改物品充能的数学函数。改为「遥控器自带电池 + 接外部电源充电」这条 CDDA 常规路径。
- **放置即登记**。引擎只在 `iexamine::translocator` 里调用 `activate_teleporter`，JSON 没有「部署成功后自动登记」的钩子，所以流程多一步检查。
- **Config 菜单调节 `charge_multiplier` / `power_charge_kj_multiplier`**。改成 JSON 常量（`charges_per_use`、`charge_rate`），要调数值直接改本 mod 的 `items/teleportation_tech.json`。
- **载具化的电站/锚点**（BN 的 TODO）。CDDA 里对应做法是给 `TRANSLOCATOR` 家具挂载具部件，超出本次移植范围。
- 没有单独的 tileset 资源：家具与物品用 `looks_like`（`t_metal_floor` / `f_MRI` / `teleporter`）继承各贴图集的图形。

另外两条引擎行为值得知道：

- 登记以 **OMT 地块**为键，同一地块放第二座门只会有第一条名字生效。
- 拆掉门而没先取消登记时，列表里会留下失效条目；下次传送到它，引擎会提示 `Failed to teleport. Teleporter obstructed or destroyed.` 并自动注销，不会永久卡住。
- 落点由引擎在目标 OMT 内自找，和 BN 一样不保证精确到你站的那一格，所以别把锚点塞在只有一格缝隙的位置。
- 两座门的 `move_cost_mod` 都是 **0（可站立）**，不是普通大家具的 -1：`place_avatar_overmap` 会把角色直接放到传送家具所在的那一格，若家具不可通行就容易把自己卡进去。Magiclysm、Xedra_Evolved、Backrooms 的 translocator 家具同样是可站立的。

## 文件结构

```
data/mods/teleportation_tech/
├── modinfo.json
├── books/teleportation_tech.json
├── furniture/teleportation_tech.json
├── item_groups/teleportation_tech.json
├── items/teleportation_tech.json
├── recipes/teleportation_tech.json
└── spells/teleportation_tech.json
```

## 校验方式

```powershell
.\cataclysm-tiles.exe --check-mods teleportation_tech
```

成功时只输出一行 `Checking mod 传送技术 [teleportation_tech]`；JSON 语法、id 引用、旗标合法性、必填成员等错误都会打印在 stdout（退出码不可信，要看文本）。
