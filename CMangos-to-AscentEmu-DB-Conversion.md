# CMaNGOS TBC to Ascent World Database Mapping

This document defines the initial migration target for importing a CMaNGOS TBC-style world database into the AscentEmu 2.4.3 world schema.

It is intentionally written as an importer mapping, not as a promise that the Ascent core can run directly against a CMaNGOS schema. The Ascent core is tightly coupled to its own world tables such as `creature_names`, `creature_proto`, `creature_spawns`, `gameobject_names`, `gameobject_spawns`, `quests`, and `vendors`.

## Status

- `Ascent` table names and field expectations are confirmed from [world_structure.sql](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/Core/sql/world_structure.sql) and the core loaders in [ObjectStorage.cpp](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/Core/src/ascent-world/ObjectStorage.cpp), [ObjectMgr.cpp](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/Core/src/ascent-world/ObjectMgr.cpp), [Creature.cpp](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/Core/src/ascent-world/Creature.cpp), and [GameObject.cpp](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/Core/src/ascent-world/GameObject.cpp).
- `CMaNGOS` source table names below are confirmed from the attached [mangos.sql](C:/Users/colby/Downloads/mangos.sql). Field-level transforms still need exact validation as the importer is implemented.

## Principles

- Keep the Ascent runtime schema intact.
- Import high-value content first: creatures, gameobjects, quests, quest relations, and vendors.
- Preserve source identifiers where possible so later diffing is easier.
- Prefer nullable-safe defaults over silent lossy coercion.
- Treat every unsupported field as one of:
  - `direct`
  - `transform`
  - `derive`
  - `drop`
  - `manual`

## Confirmed Ascent Runtime Targets

The current core loads or mutates these world tables directly:

- `creature_names`
- `creature_proto`
- `creature_spawns`
- `creature_waypoints`
- `gameobject_names`
- `gameobject_spawns`
- `quests`
- `creature_quest_starter`
- `creature_quest_finisher`
- `gameobject_quest_starter`
- `gameobject_quest_finisher`
- `vendors`

Relevant code paths:

- [ObjectStorage.cpp](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/Core/src/ascent-world/ObjectStorage.cpp)
- [ObjectMgr.cpp](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/Core/src/ascent-world/ObjectMgr.cpp)
- [Creature.cpp](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/Core/src/ascent-world/Creature.cpp)
- [GameObject.cpp](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/Core/src/ascent-world/GameObject.cpp)
- [Map.cpp](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/Core/src/ascent-world/Map.cpp)

## Migration Phases

### Phase 1

- creature names
- creature templates
- creature spawns
- creature spawn waypoints
- gameobject templates
- gameobject spawns

Phase 1 implementation artifact:

- [CMANGOS_TBC_PHASE1_IMPORT.sql](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/DB/CMANGOS_TBC_PHASE1_IMPORT.sql)

Current importer policy:

- stage rows into `migration_*` tables first
- review row counts and spot-check transformed fields
- promote staged rows into live Ascent tables only after validation

### Phase 2

- quests
- creature quest starters/finishers
- gameobject quest starters/finishers

### Phase 3

- vendors
- localized text if needed
- follow-up content tables such as loot and trainers

## Table Mapping

### 1. Creature names

CMaNGOS source:

- primary table: `creature_template`

Ascent target:

- `creature_names`

Confirmed Ascent target fields:

- `entry`
- `name`
- `subname`
- `info_str`
- `Flags1`
- `type`
- `family`
- `rank`
- `unk4`
- `spelldataid`
- `male_displayid`
- `female_displayid`
- `male_displayid2`
- `female_displayid2`
- `unknown_float1`
- `unknown_float2`
- `civilian`
- `leader`

Initial mapping:

| CMaNGOS | Ascent | Mode | Notes |
| --- | --- | --- | --- |
| `Entry` | `entry` | `direct` | Preserve source id. |
| `Name` | `name` | `direct` | Straight copy. |
| `SubName` | `subname` | `direct` | Null-safe empty string fallback. |
| `IconName` | `info_str` | `transform` | Best available string match for the client info field. |
| `CreatureTypeFlags` | `Flags1` | `transform` | Best current structural match; verify client query behavior in game. |
| `CreatureType` | `type` | `direct` | Straight copy. |
| `Family` | `family` | `transform` | Clamp negative values to zero before loading the unsigned Ascent field. |
| `Rank` | `rank` | `direct` | Straight copy. |
| `PetSpellDataId` | `spelldataid` | `direct` | Straight copy. |
| `DisplayId1..4` | `male_displayid`, `female_displayid`, `male_displayid2`, `female_displayid2` | `transform` | Preserve the four source display ids in order. |
| `RacialLeader` | `leader` | `direct` | Straight copy. |
| no clean source match | `unk4`, `unknown_float1`, `unknown_float2`, `civilian` | `derive` | Use conservative defaults in phase 1. |

### 2. Creature templates

CMaNGOS source:

- primary table: `creature_template`
- possible supporting tables: `creature_template_addon`, `creature_equip_template`, `creature_equip_template_raw`, `creature_model_info`

Ascent target:

- `creature_proto`

Confirmed Ascent target fields:

- `entry`
- `minlevel`, `maxlevel`
- `faction`
- `minhealth`, `maxhealth`
- `mana`
- `scale`
- `npcflags`
- `attacktime`, `attacktype`
- `mindamage`, `maxdamage`
- `rangedattacktime`, `rangedmindamage`, `rangedmaxdamage`
- `mountdisplayid`
- `equipmodel1..3`, `equipinfo1..3`, `equipslot1..3`
- `respawntime`
- `armor`
- `resistance1..6`
- `combat_reach`
- `bounding_radius`
- `auras`
- `boss`
- `money`
- `invisibility_type`
- `death_state`
- `walk_speed`, `run_speed`, `fly_speed`
- `extra_a9_flags`
- `spell1..4`
- `spell_flags`

Initial mapping:

| CMaNGOS | Ascent | Mode | Notes |
| --- | --- | --- | --- |
| `creature_template.entry` | `creature_proto.entry` | `direct` | Preserve source id. |
| `minlevel`, `maxlevel` | `minlevel`, `maxlevel` | `direct` | Straight copy. |
| `faction_A` or resolved faction field | `faction` | `transform` | Pick the faction actually used by TBC runtime data. Verify whether alliance/horde split is present in your source. |
| `minhealth`, `maxhealth` | `minhealth`, `maxhealth` | `direct` | Straight copy if source uses the same level-independent storage. |
| `mana` | `mana` | `direct` | Straight copy. |
| `scale` | `scale` | `direct` | Straight copy. |
| `npcflag` | `npcflags` | `direct` | Bitmask semantics should be reviewed but are expected to be close. |
| `baseattacktime` | `attacktime` | `direct` | Straight copy. |
| `rangedattacktime` | `rangedattacktime` | `direct` | Straight copy. |
| `mindmg`, `maxdmg` | `mindamage`, `maxdamage` | `direct` | Verify exact column names in chosen CMaNGOS dump. |
| ranged damage fields | `rangedmindamage`, `rangedmaxdamage` | `direct` | Verify presence in source. |
| `mount` | `mountdisplayid` | `direct` | Straight copy. |
| equipment template | `equipmodel*`, `equipinfo*`, `equipslot*` | `transform` | Prefer `creature_equip_template_raw`; fall back to `creature_equip_template` + `item_template` when raw rows are missing or zeroed. |
| `armor` | `armor` | `direct` | Straight copy. |
| `resistance holy..arcane` | `resistance1..6` | `transform` | Preserve school ordering expected by Ascent. |
| `combat_reach` | `combat_reach` | `direct` | Straight copy. |
| `bounding_radius` | `bounding_radius` | `direct` | Straight copy. |
| addon auras | `auras` | `transform` | Serialize into the Ascent longtext format. |
| rank/type | `boss` | `derive` | Likely infer from elite/boss rank. |
| `mingold`, `maxgold` | `money` | `derive` | Ascent stores one integer; choose an importer rule such as midpoint or source max. |
| movement or addon visibility flags | `invisibility_type` | `manual` | Not a clean one-to-one match yet. |
| death state/addon flags | `death_state` | `manual` | Verify whether source data even persists this. |
| movement speeds | `walk_speed`, `run_speed`, `fly_speed` | `transform` | Use source defaults if explicit values are absent. |
| AI/addon flags | `extra_a9_flags` | `manual` | Ascent-specific behavior flag bucket. |
| source spell list | `spell1..4`, `spell_flags` | `transform` | Truncate or remap carefully if source stores more than four spells. |
| spawn timer defaults | `respawntime` | `derive` | Better sourced from spawn rows when available. |

Open questions:

- Which CMaNGOS table actually holds the authoritative equipment payload for your chosen dataset?
- Whether `money` should be imported as an average, minimum, or source maximum.
- Whether `extra_a9_flags` can remain zero for imported rows in phase 1.

### 3. Creature spawns

CMaNGOS source:

- primary table: `creature`
- possible supporting table: `creature_addon`

Ascent target:

- `creature_spawns`

Observed Ascent usage:

- [Creature.cpp](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/Core/src/ascent-world/Creature.cpp)
- [Map.cpp](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/Core/src/ascent-world/Map.cpp)
- [ObjectMgr.cpp](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/Core/src/ascent-world/ObjectMgr.cpp)

Initial mapping:

| CMaNGOS | Ascent | Mode | Notes |
| --- | --- | --- | --- |
| `guid` | `id` | `direct` | Preserve source spawn guid if the id space is compatible. |
| `id` or `entry` | `entry` | `direct` | Template id. |
| `map` | `map` | `direct` | Straight copy. |
| `position_x`, `position_y`, `position_z` | `x`, `y`, `z` | `direct` | Straight copy. |
| `orientation` | `o` | `direct` | Straight copy. |
| `spawntimesecs` | `movetime` or `respawntime` equivalent | `transform` | Needs exact Ascent spawn column order verification before importer work starts. |
| `spawndist`, `MovementType` | movement flags/waypoint mode | `manual` | Ascent spawn row semantics differ and must be field-mapped carefully. |
| `curhealth`, `curmana` | spawn current state fields | `drop` | Usually not worth importing for phase 1. |
| `spawnMask`, `phaseMask` | spawn mode fields | `manual` | Ascent may not support the same semantics directly. |
| addon bytes/emotes/auras | spawn-specific flags | `manual` | Likely a second-pass import. |

Primary risk:

- `creature_spawns` is one of the most schema-sensitive imports. We need the exact Ascent column order extracted before writing the importer, because [Map.cpp](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/Core/src/ascent-world/Map.cpp) explicitly warns on wrong column counts.
- The phase 1 SQL importer now uses the exact `world_structure.sql` column order. Remaining risk is semantic rather than structural, especially for `flags`, `bytes`, `bytes2`, and movement/addon behavior that CMaNGOS stores differently.

### 4. Creature waypoints

CMaNGOS source:

- primary table: `creature_movement`
- deferred follow-up table: `creature_movement_template`

Ascent target:

- `creature_waypoints`

Confirmed Ascent target fields:

- `spawnid`
- `waypointid`
- `position_x`
- `position_y`
- `position_z`
- `waittime`
- `flags`
- `forwardemoteoneshot`
- `forwardemoteid`
- `backwardemoteoneshot`
- `backwardemoteid`
- `forwardskinid`
- `backwardskinid`

Initial mapping:

| CMaNGOS | Ascent | Mode | Notes |
| --- | --- | --- | --- |
| `Id` | `spawnid` | `direct` | CMaNGOS spawn guid matches the Ascent spawn-scoped waypoint key. |
| `Point` | `waypointid` | `direct` | Preserve point order. |
| `PositionX`, `PositionY`, `PositionZ` | `position_x`, `position_y`, `position_z` | `direct` | Straight copy. |
| `WaitTime` | `waittime` | `direct` | Straight copy. |
| `Orientation` | none | `drop` | Ascent `creature_waypoints` has no orientation column. |
| `ScriptId`, `Comment` | none | `drop` | Needs a later scripting strategy if you want movement-side scripts preserved. |
| no clean source match | `flags`, emote, skin fields | `derive` | Phase 1 uses safe zero defaults. |

Primary recommendation:

- Import `creature_movement` in phase 1 because it is keyed by spawn guid already.
- Defer `creature_movement_template` to a later pass because Ascent has no template-path table. That data must be expanded onto actual spawns by `entry`, which requires a duplication policy.

### 5. Gameobject templates

CMaNGOS source:

- primary table: `gameobject_template`

Ascent target:

- `gameobject_names`

Observed Ascent usage:

- [ObjectStorage.cpp](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/Core/src/ascent-world/ObjectStorage.cpp)
- [GameObject.cpp](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/Core/src/ascent-world/GameObject.cpp)

Initial mapping:

| CMaNGOS | Ascent | Mode | Notes |
| --- | --- | --- | --- |
| `entry` | `entry` | `direct` | Preserve source id. |
| `type` | `type` | `direct` | Verify enum compatibility. |
| `displayId` | `DisplayID` | `direct` | Straight copy. |
| `name` | `Name` | `direct` | Straight copy. |
| `faction` | `Faction` | `direct` | Straight copy. |
| `flags` | `Flags` | `direct` | Verify bit compatibility. |
| `size` | `Size` | `direct` | Straight copy. |
| `data0..data23` | `sound*`, `spellfocus`, `linkedtrap`, custom data fields | `manual` | This is the biggest template mismatch area and likely needs per-type transforms. |
| script name | script column if present | `manual` | Ascent scripting linkage may differ. |

Primary recommendation:

- Treat gameobject template import as type-driven. Some rows can be copied nearly directly, but transport/chest/door/fishing node semantics often diverge between cores.
- The phase 1 SQL importer currently maps `data0..data23` sequentially into `spellfocus`, `sound1..sound9`, and `unknown1..unknown14`, which matches the Ascent table shape but still needs runtime validation by gameobject type.

### 6. Gameobject spawns

CMaNGOS source:

- primary table: `gameobject`

Ascent target:

- `gameobject_spawns`

Initial mapping:

| CMaNGOS | Ascent | Mode | Notes |
| --- | --- | --- | --- |
| `guid` | `id` | `direct` | Preserve source spawn guid if possible. |
| `id` | `Entry` | `direct` | Template id. |
| `map` | `Map` | `direct` | Straight copy. |
| `position_x`, `position_y`, `position_z` | `x`, `y`, `z` | `direct` | Straight copy. |
| `orientation` | `o` | `direct` | Straight copy. |
| quaternion rotation fields | quaternion columns | `direct` | Ascent stores quaternion components explicitly. |
| `spawntimesecs` | respawn column | `transform` | Needs exact Ascent column name verification. |
| `animprogress` | animation progress column | `direct` | Likely straight copy. |
| `state` | state column | `direct` | Verify enum meaning. |
| `phaseMask`, `spawnMask` | spawn mode fields | `manual` | May need flattening or per-map policy. |
| `size` override | scale column | `direct` | Ascent stores a scale field in sample rows. |

### 7. Quests

CMaNGOS source:

- primary table: `quest_template`

Ascent target:

- `quests`

Observed Ascent usage:

- [ObjectStorage.cpp](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/Core/src/ascent-world/ObjectStorage.cpp)
- [Quest.cpp](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/Core/src/ascent-world/Quest.cpp)
- [Quest.h](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/Core/src/ascent-world/Quest.h)

Initial mapping:

| CMaNGOS | Ascent | Mode | Notes |
| --- | --- | --- | --- |
| `entry` | `entry` | `direct` | Preserve source quest id. |
| `ZoneOrSort` | `ZoneId`, `sort` | `transform` | Split zone vs sort according to sign/meaning in source. |
| `Flags` | `flags` | `direct` | Verify bit semantics. |
| `MinLevel` | `MinLevel` | `direct` | Straight copy. |
| `QuestLevel` | `questlevel` | `direct` | Straight copy. |
| `Type` | `Type` | `direct` | Straight copy. |
| `RequiredRaces` | `RequiredRaces` | `direct` | Straight copy. |
| `RequiredClasses` | `RequiredClass` | `direct` | Straight copy. |
| `RequiredSkill`, `RequiredSkillValue` | `RequiredTradeskill`, `RequiredTradeskillValue` | `direct` | Straight copy. |
| reputation requirements | `RequiredRepFaction`, `RequiredRepValue` | `direct` | Straight copy. |
| `LimitTime` | `LimitTime` | `direct` | Straight copy. |
| special flags | `SpecialFlags` | `transform` | Verify daily/repeatable semantics. |
| `PrevQuestId`, `NextQuestId` | same | `direct` | Straight copy. |
| source item fields | `srcItem`, `SrcItemCount` | `direct` | Straight copy. |
| all title/detail/objective text | matching text columns | `direct` | Straight copy, preserving UTF-8 where appropriate. |
| required item ids/counts | matching req item columns | `direct` | Straight copy. |
| required creature or GO ids/counts | `ReqKillMobOrGOId*`, `ReqKillMobOrGOCount*` | `transform` | Verify sign convention for GO objectives if source uses negatives. |
| required cast spell ids | `ReqCastSpellId*` | `direct` | Straight copy. |
| reward item and choice item fields | matching reward columns | `direct` | Straight copy. |
| reward rep fields | matching reward rep columns | `direct` | Straight copy. |
| reward money/xp/spells | matching reward columns | `direct` | Straight copy. |
| point of interest fields | `PointMapId`, `PointX`, `PointY`, `PointOpt` | `direct` or `transform` | Verify exact field names on both sides. |
| required quest chain fields | `required_quests[]` in runtime | `manual` | May need derived relation rows or second-pass chain processing. |

Primary risk:

- Quest schemas are structurally similar, but chain semantics, daily flags, and objective encoding need careful verification before bulk import.

### 8. Quest giver/finisher relations

CMaNGOS source:

- inferred source tables:
  - `creature_questrelation`
  - `gameobject_questrelation`
  - `creature_involvedrelation`
  - `gameobject_involvedrelation`

Ascent targets:

- `creature_quest_starter`
- `creature_quest_finisher`
- `gameobject_quest_starter`
- `gameobject_quest_finisher`

Initial mapping:

| CMaNGOS | Ascent | Mode | Notes |
| --- | --- | --- | --- |
| `creature_questrelation(id, quest)` | `creature_quest_starter(id, quest)` | `direct` | Straight copy. |
| `creature_involvedrelation(id, quest)` | `creature_quest_finisher(id, quest)` | `direct` | Straight copy. |
| `gameobject_questrelation(id, quest)` | `gameobject_quest_starter(id, quest)` | `direct` | Straight copy. |
| `gameobject_involvedrelation(id, quest)` | `gameobject_quest_finisher(id, quest)` | `direct` | Straight copy. |

This is one of the cleanest import areas and should be part of the first quest phase.

### 9. Vendors

CMaNGOS source:

- primary table: `npc_vendor`

Ascent target:

- `vendors`

Confirmed Ascent target fields:

- `entry`
- `item`
- `amount`
- `max_amount`
- `inctime`

Observed Ascent loader:

- [ObjectMgr.cpp](/D:/Server/Github/Ascent-2.4.3/AscentEmu-2.4.3/Alpha/Core/src/ascent-world/ObjectMgr.cpp)

Initial mapping:

| CMaNGOS | Ascent | Mode | Notes |
| --- | --- | --- | --- |
| `entry` | `entry` | `direct` | Creature template id. |
| `item` | `item` | `direct` | Straight copy. |
| `maxcount` | `max_amount` | `direct` | Straight copy. |
| `incrtime` | `inctime` | `direct` | Straight copy. |
| `ExtendedCost` | none | `drop` | Requires a later Ascent-side feature decision. |
| importer-derived stock amount | `amount` | `derive` | Use `1` for stocked rows, or source `maxcount` policy if appropriate. |

Primary recommendation:

- Ignore `ExtendedCost` in the first importer version unless you are also modernizing the vendor purchase logic and database schema.

## Known Gaps

- Localization tables are not mapped yet.
- Loot, trainers, gossip menus, trainer spells, and reputation-on-kill data are not mapped yet.
- Spawn/addon bytes, emotes, and movement generators need a second-pass design.
- Direct CMaNGOS phase masks and difficulty spawn masks may not fit Ascent cleanly.

## Importer Strategy

Recommended implementation order:

1. schema introspection helpers for the chosen CMaNGOS dump
2. creature template import
3. creature spawn import
4. gameobject template and spawn import
5. quest import
6. quest relation import
7. vendor import

Recommended safety checks:

- fail if a required source table is missing
- fail if a required Ascent target column count changed unexpectedly
- emit per-table row counts before and after import
- write rejected rows to a sidecar error table or CSV
- support idempotent reruns for each table family

## First Deliverable

The first importer milestone should load these targets correctly:

- `creature_names`
- `creature_proto`
- `creature_spawns`
- `creature_waypoints`
- `gameobject_names`
- `gameobject_spawns`

That gets most of the visible world populated and gives us real data to validate before touching quests and vendors.

## Next Follow-Up

Before promoting staged rows into live tables, validate the exact runtime behavior for:

- `creature_names`
- `creature_spawns`
- `gameobject_names`
- `gameobject_spawns`

Those tables are the most format-sensitive and are the first place where a naive one-to-one import will break the running server.
