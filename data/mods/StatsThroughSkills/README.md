## 影响肢体血量的修改
```JSON
[
  {
    "type": "enchantment",
    "id": "ench_stats_through_skills_str",
    "//": "移植自 Cataclysm-BN 的 data/mods/StatsThroughSkills（原版是 C++ 的 skill_boost 类型，这里改用纯 JSON 附魔实现）。 BN 配置 skill_boost(str): skills = mechanics, swimming, bashing, cutting, melee, throw; skill_offset = -3; scaling_power = 0.4，即 floor( ( 技能等级总和 - 3 ) ^ 0.4 )。 技能差异标注: BN 原版映射了 27 项技能，其中 barter 在 CDDA 0.I 已被删除、其交易职能并入 speech（见 int 条目）；而 CDDA 独有的 chemistry(应用科学) 在 BN 不存在，按约定先归入力量组，日后可自行挪走。 MAX_HP 一条用于复现 BN 中力量加成同时提高各部位血量上限的行为（BN 为 str_boost * 3，CDDA 部位默认 str_mod 也是 3）。",
    "condition": "ALWAYS",
    "values": [
      {
        "value": "STRENGTH",
        "add": {
          "math": [
            "floor( max( u_skill('mechanics') + u_skill('swimming') + u_skill('bashing') + u_skill('cutting') + u_skill('melee') + u_skill('throw') - 3, 0 ) ^ 0.4 )"
          ]
        }
      },
      {
        "value": "MAX_HP",
        "add": {
          "math": [
            "3 * floor( max( u_skill('mechanics') + u_skill('swimming') + u_skill('bashing') + u_skill('cutting') + u_skill('melee') + u_skill('throw') + u_skill('chemistry') - 3, 0 ) ^ 0.4 )"
          ]
        }
      }
    ]
  },
  {
    "type": "enchantment",
    "id": "ench_stats_through_skills_dex",
    "//": "对应 BN 的 skill_boost(dex): skills = driving, survival, tailor, traps, dodge, stabbing, unarmed; skill_offset = -3; scaling_power = 0.4。 这七项技能 id 在 CDDA 0.I 中同名存在，无需调整。",
    "condition": "ALWAYS",
    "values": [
      {
        "value": "DEXTERITY",
        "add": {
          "math": [
            "floor( max( u_skill('driving') + u_skill('survival') + u_skill('tailor') + u_skill('traps') + u_skill('dodge') + u_skill('stabbing') + u_skill('unarmed') - 3, 0 ) ^ 0.4 )"
          ]
        }
      }
    ]
  },
  {
    "type": "enchantment",
    "id": "ench_stats_through_skills_int",
    "//": "对应 BN 的 skill_boost(int): skills = barter, computer, cooking, electronics, fabrication, firstaid, speech; skill_offset = -3; scaling_power = 0.4。 技能差异标注: barter 在 CDDA 0.I 已被删除，其交易职能并入了 speech（本条目已包含 speech），因此这里只有六项。 注意 skill id 拼错不会在 --check-mods 阶段报错，而会在每回合附魔求值时才炸，所以这里的六个 id 已逐一对照 data/json/skills.json 核实。",
    "condition": "ALWAYS",
    "values": [
      {
        "value": "INTELLIGENCE",
        "add": {
          "math": [
            "floor( max( u_skill('computer') + u_skill('cooking') + u_skill('electronics') + u_skill('fabrication') + u_skill('firstaid') + u_skill('speech') - 3, 0 ) ^ 0.4 )"
          ]
        }
      }
    ]
  },
  {
    "type": "enchantment",
    "id": "ench_stats_through_skills_per",
    "//": "对应 BN 的 skill_boost(per): skills = archery, gun, launcher, pistol, rifle, shotgun, smg; skill_offset = -3; scaling_power = 0.4。 这七项技能 id 在 CDDA 0.I 中同名存在，无需调整。",
    "condition": "ALWAYS",
    "values": [
      {
        "value": "PERCEPTION",
        "add": {
          "math": [
            "floor( max( u_skill('archery') + u_skill('gun') + u_skill('launcher') + u_skill('pistol') + u_skill('rifle') + u_skill('shotgun') + u_skill('smg') - 3, 0 ) ^ 0.4 )"
          ]
        }
      }
    ]
  }
]
```