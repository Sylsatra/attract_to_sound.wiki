# ⚙️ Configuration Guide

The **Attract to Sound** mod is highly configurable. In this guide, you’ll find every configuration section—cleanly organized—so that you can tailor mob AI, sound detection, muffling, camouflage/stealth, integrations, and special mob profiles to your liking.

---

## 📄 Where to Find the Config File

* **Location:**

  ```
  config/soundattract-common.toml
  ```
* **How to Edit:**

  1. Quit Minecraft (ensure the game is fully closed).
  2. Open `soundattract-common.toml` in a text editor (VS Code, Notepad++, etc.).
  3. Edit the values as desired, save the file, and restart Minecraft.
* **Inline Documentation:**
  Every option in the TOML is commented. Before changing any value, read its inline comment in the file for tips on valid ranges and usage.

## 🔁 Config Versioning & Migration (v4.0.9+)

> The mod now supports automatic configuration migration.

* **`configSchemaVersion`**
  * A version field stored in `soundattract-common.toml` and used internally to migrate older configs.
  * When upgrading, renamed or newly added keys are migrated/added automatically with safe defaults.
  * You typically do not need to edit this value manually.
* Existing configs do not need to be deleted. If issues arise, back up your file and let the mod regenerate it to compare differences.

---

## 🗂️ Configuration Overview

1. [[General AI & Sound Settings](https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#1-general-ai--sound-settings)]
2. [[Mob & Group AI Settings](https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#2-mob--group-ai-settings)]
3. [[Mob Profiles](https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#3-mob-profiles)]
4. [[Sound Properties](https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#4-sound-properties)]
5. [[Muffling & Block Settings](https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#5-muffling--block-settings)]
6. [[Stealth & Detection Settings](https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#6-stealth--detection-settings)]
7. [[Integrations](https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#7-integrations)]
8. [[🛠️ Advanced Customization & Quick Reference](https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#8-%F0%9F%9B%A0%EF%B8%8F-advanced-customization--quick-reference)]
   - [[8.0 Glossary & Units](https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#80-glossary--units)]
9. [[📝 Example Config Snippets](https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#9-%F0%9F%93%9D-example-config-snippets)]
   - [[9.9 Scorched Guns Quick Example](https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#99-scorched-guns-quick-example)]
   - [[9.10 Ewewukek’s Musket Mod Quick Example](https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#910-ewewukeks-musket-mod-quick-example)]
   - [[9.11 MrCrayfish’s Gun Mod (Unofficial) Quick Example](https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#911-mrcrayfishs-gun-mod-unofficial-quick-example)]
10. [[🆘 Troubleshooting](https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#10-%F0%9F%86%98-troubleshooting)]

---

## 1 General AI & Sound Settings

> **Located under** `[COMMON.general]` (pushed at the top of `soundattract-common.toml`).

* **`debugLogging`** (boolean)

  * Default: `false`
  * Enable this to output detailed AI decision logs (sound scans, raycasts, group logic).

* **`enableRaycastCache`** (boolean)

  * Default: `true`
  * Cache line-of-sight & muffling raycasts to reduce repeated block scans. Disable only if you see incorrect sound obstruction behavior.

* **`soundLifetimeTicks`** (int)

  * Defaults by platform:
    - Forge: `1200` (60 seconds)
    - NeoForge: `600` (30 seconds)
    - Fabric: not applicable (Fabric does not define a global sound lifetime key)
  * How long (in ticks) a sound event remains “active” for mobs to detect.

* **`scanCooldownTicks`** (int)

  * Default: `25`
  * Minimum number of ticks between sound scans for each mob. Larger → less CPU but slower reaction.

* **`minTpsForScanCooldown`** (double)

  * Defaults by platform:
    - Forge: `15.0`
    - NeoForge: `15.0`
    - Fabric: not applicable
  * If server TPS drops below this, `scanCooldownTicks` is automatically **increased** to alleviate CPU load.

* **`maxTpsForScanCooldown`** (double)

  * Defaults by platform:
    - Forge: `19.0`
    - NeoForge: `19.0`
    - Fabric: not applicable
  * If TPS rises above this, `scanCooldownTicks` is automatically **decreased** (down to the defined minimum).

* **`arrivalDistance`** (double)

  * Default: `6.0`
  * Distance (in blocks) at which a mob is considered to have “reached” its sound target.

* **`mobMoveSpeed`** (double)

  * Default: `1.15`
  * Base speed multiplier for mobs moving toward a sound. (1.0 = vanilla speed; 2.0 = twice as fast, etc.)

* **`maxSoundsTracked`** (int)

  * Defaults by platform:
    - Forge: `20`
    - NeoForge: `10`
    - Fabric: not applicable (handled differently)
  * Maximum number of concurrent “active” sounds any single mob can track.

* **`soundNoveltyBonusWeight`** (double)

  * Default: `0.5`
  * A small weight bonus given to very new sounds to make mobs more likely to switch to them. This helps break ties and makes mobs seem more 'alert' to new threats.

* **`soundNoveltyTimeTicks`** (int)

  * Default: `100`
  * How long (in ticks) a sound is considered 'new' for the novelty bonus to apply.

---

## 2 Mob & Group AI Settings

> **Located under** `[COMMON.mobAI]` in `soundattract-common.toml`.

### 2.1 Basic Mob Interaction

* **`attractedEntities`** (string list)

  * Default (example):

    ```toml
    attractedEntities = [
      "minecraft:zombie",
      "minecraft:skeleton"
    ]
    ```
  * List of mob registry names (`modid:entity_name`) that will react to sound events.

* **`specialMobProfilesRaw`** (string list)

  * See section **3. Mob Profiles** below for how to define each profile entry.

### 2.2 Group AI Core Settings

* **`maxGroupSize`** (int)

  * Defaults by platform:
    - Forge: `64`
    - NeoForge: `64`
    - Fabric: not applicable
  * Maximum number of mobs allowed in a single group.

* **`leaderGroupRadius`** (double)

  * Default: `64.0`
  * When a leader is elected, all mobs within this radius (blocks) are eligible to join as group members.

* **`groupDistance`** (double)

  * Default: `128.0`
  * Two mobs farther apart than this distance cannot belong to the same group.

* **`leaderSpacingMultiplier`** (double)

  * Default: `1.0`
  * Multiplier that affects how far apart leader positions can be when multiple groups form near one another.

* **`numEdgeSectors`** (int)

  * Defaults by platform:
    - Forge: `8`
    - NeoForge: `8`
    - Fabric: not applicable
  * The circle around a leader is divided into this many “sectors.” Each sector’s outermost member becomes an **edge mob** (if `edgeMobSmartBehavior = true`).

* **`groupUpdateInterval`** (int)

  * Default (Forge/NeoForge): `200`
  * How often (in ticks) `MobGroupManager.updateGroups()` runs to recalculate which mobs belong to which groups. Lower = more responsive but higher CPU.
  * Not applicable on Fabric.

* **`maxLeaders`** (int)

  * Default: `16`
  * Maximum number of allowed group leaders on the server simultaneously.
  * v4.0.9: Applied per dimension (each dimension maintains its own leader cap).

* **`edgeMobSmartBehavior`** (boolean)

  * Default: `false`
  * When `true`, **edge mobs** will act as scouts:

    1. They detect peripheral sounds and start a “delayed relay.”
    2. If the edge mob returns within the relay window, the leader ignores that sound.
    3. If the edge mob fails to return (distracted/dead), the leader **then** leads the entire group to investigate.

### 2.3 Performance & Startup (v4.0.9)

* **`initialGroupComputationDelay`** (int)

  * New in v4.0.9. Defers the first full mob group computation after world/server start to prevent a startup spike. Increase if you notice a brief lag right after loading into a world.

* **Per-dimension mob grouping**

  * Groups and leader limits are tracked per dimension. This reduces cross-dimension contention and improves scalability on servers with multiple active dimensions.

* **Behavioral performance improvements**

  * Async sound tracking and per-tick decision caching in `AttractionGoal` reduce redundant scans (no config required).
  * Followers now respect `groupDistance` more consistently, reducing unnecessary path recalculations.

---

## 3 Mob Profiles

> **Located under** `[COMMON.mobAI]` → `specialMobProfilesRaw` in `soundattract-common.toml`.

Use **Mob Profiles** to override default sound/detection settings for specific subtypes of mobs (e.g., “Alpha” variants or any entity with custom NBT tags). Each entry in `specialMobProfilesRaw` must be a single string with **five semicolon-separated parts**:

```
"profileName;mobId;nbtMatcher;soundOverrides;detectionOverrides"
```

1. **`profileName`**

   * A unique identifier for this profile (e.g., `AlphaZombie`, `FastPiglin`).
   * Just for reference—it does not appear anywhere in-game.

2. **`mobId`**

   * The mob’s registry name (e.g., `minecraft:zombie`, `alexsmobs:grizzly_bear`).
   * Use `"*"` or leave blank to match any mob if you only filter by NBT.

3. **`nbtMatcher`**

   * (Optional) An NBT filter in JSON form. For vanilla name‐tags, CustomName is stored as a JSON text component:

     ```
     CustomName:"{\"text\":\"Alpha\"}"
     ```

     Therefore, if you want to match a zombie named “Alpha,” you must write:

     ```
     {CustomName:'{"text":"Alpha"}'}
     ```

     – note that the JSON is wrapped in single quotes so it parses correctly.
   * Leave empty (`""`) if you do not need any NBT-based filtering.

4. **`soundOverrides`** (comma-separated)

   * A list of custom sound entries to override the default sound detection for this mob profile.
   * Format per entry:

     ```
     soundId:range:weight
     ```
   * `soundId` must appear in your `soundIdWhitelist`.
   * `range` (double) = detection range in blocks.
   * `weight` (double) = intensity multiplier for that sound event.
   * Multiple overrides are separated by commas (no spaces).
   * If you don’t need any custom sounds for this profile, leave this field empty (`""`).

5. **`detectionOverrides`** (comma-separated)

   * A list of per‐stance detection ranges (overrides default base/camouflaged values).
   * Format per entry:

     ```
     stanceName:rangeValue
     ```
   * `stanceName` must be one of `standing`, `sneaking`, or `crawling` (case‐insensitive).
   * Example:

     ```
     standing:50.0,sneaking:25.0,crawling:10.0
     ```
   * If you don’t need to override detection for this profile, leave this field empty (`""`).

> **Important:**
>
> * Always include exactly **five** fields (even if one or more are empty). If you need to leave `soundOverrides` or `nbtMatcher` blank, you must still include the semicolons in the correct positions. For example, to skip `soundOverrides` but provide `detectionOverrides`, you’d write `…;;standing:50.0,…`.
> * If you omit the empty‐field placeholder (e.g., write only four semicolons), the parser will skip your profile entirely.

### 3.1 Example Mob Profiles

```toml
specialMobProfilesRaw = [

  # 1. A stronger “Alpha Zombie” that hears player.hurt at 2× distance,
  #    but only applies to zombies named “Alpha” via a vanilla name‐tag.
  #    Notice how we match CustomName as a JSON text component:
  #      {CustomName:'{"text":"Alpha"}'}
  "AlphaZombie;                              # profileName
   minecraft:zombie;                         # mobId
   {CustomName:'{\"text\":\"Alpha\"}'};      # nbtMatcher
   minecraft:entity.player.hurt:60.0:3.0;     # soundOverrides
   standing:80.0,sneaking:40.0,crawling:20.0" # detectionOverrides

  # 2. An “Alpha Zombie (IsAlpha tag)” that inherits an NBT flag IsAlpha:1b
  #    (e.g. from another datapack or mod). It hears player.hurt at 60 blocks:
  "AlphaZombieNBT;
   minecraft:zombie;
   {IsAlpha:1b};
   minecraft:entity.player.hurt:60.0:3.0;
   standing:80.0,sneaking:40.0,crawling:20.0"

  # 3. A generic “Stealth Piglin” (all piglins) that ignores most sounds,
  #    but hears barrel-open very close. DetectionOverrides left blank.
  "StealthPiglin;
   minecraft:piglin;
   ;
   minecraft:block.barrel.open:15.0:1.0;
   "
]
```

> **Notes:**
>
> * If you do not need any `soundOverrides` but still want `detectionOverrides`, include two semicolons back‐to‐back (`;;`).
> * If you do not need either `soundOverrides` or `detectionOverrides`, write three semicolons at the end, e.g.:
>
>   ```
>   "SomeProfile;minecraft:skeleton;;;"
>   ```
>
>   (This sets `nbtMatcher` to empty, `soundOverrides` to empty, and `detectionOverrides` to empty.)
> * You can define as many profiles as you want—each profile must be its own string in the list.


---

## 4 Sound Properties

> **Located under** `[COMMON.soundProperties]` in `soundattract-common.toml`.

* **`soundIdWhitelist`** (string list)

  * Default (example): `["minecraft:block.lever.click", "minecraft:entity.player.hurt", ...]`
  * All `soundId` strings you use in `specialMobProfilesRaw` or `rawSoundDefaults` must appear here.

* **`rawSoundDefaults`** (string list)

  * Default (example):

    ```toml
    rawSoundDefaults = [
      "minecraft:block.anvil.land:30.0:2.0",
      "minecraft:block.dispenser.dispense:20.0:1.5"
    ]
    ```
  * Each entry is `"soundId:range:weight"`. Mobs will detect these sounds if nothing more specific is overridden.

* **`minSoundLevelForPlayer`** (double)

  * Defaults by platform:
    - Forge: `0.1`
    - NeoForge: `0.1`
    - Fabric: not used (Fabric uses per-sound weights via `nonPlayerSoundIdList` / player sounds are governed by those weights)
  * Minimum “weight” (sound intensity) for player-generated sounds to count.

* **`minSoundLevelForMob`** (double)

  * Defaults by platform:
    - Forge: `0.15`
    - NeoForge: `0.15`
    - Fabric: not used (Fabric uses per-sound weights via `nonPlayerSoundIdList`)
  * Minimum “weight” for mob-generated sounds (e.g., skeleton arrows, zombie footsteps).

---

## 5 Muffling & Block Settings

> **Located under** `[COMMON.muffling]` in `soundattract-common.toml`.

### 5.1 Core Muffling Parameters

* **`enableBlockMuffling`** (boolean)

  * Default: `true`
  * If `false`, no blocks will reduce sound.

* **`maxMufflingBlocksToCheck`** (int)

  * Defaults by platform:
    - Forge/NeoForge: `16` (range: 8–256)
    - Fabric: not used
  * Maximum number of blocks to check for muffling between sound source and mob.

* **`mufflingFactorWool`** (double)

  * Default (Forge/NeoForge): `0.15`
  * Sound muffling factor applied per wool block along the path. Higher = stronger dampening.

* **`mufflingFactorSolid`** (double)

  * Default (Forge/NeoForge): `0.35`
  * Sound muffling factor for solid (non-transparent) blocks.

* **`mufflingFactorNonSolid`** (double)

  * Default (Forge/NeoForge): `0.7`
  * Sound muffling factor for non-solid blocks (e.g., leaves, doors, trapdoors).

* **`mufflingFactorThin`** (double)

  * Default (Forge/NeoForge): `0.9`
  * Sound muffling factor for thin blocks (e.g., panes, fences).

* **`mufflingFactorLiquid`** (double)

  * Default (Forge/NeoForge): `0.5`
  * Sound muffling factor for liquids (e.g., water, lava).

* **`mufflingFactorAir`** (double)

  * Default (Forge/NeoForge): `1.0`
  * How much air (empty space) attenuates sound.

### 5.2 Custom Block Lists

Add any modded blocks whose categories should count as mufflers. Use their resource names (`modid:block_name`).

* **`customWoolBlocks`** (string list)

  * Default: `[]`
  * Example: `["moddedwool:blue_wool", "custommod:reinforced_wool"]`.

* **`customSolidBlocks`** (string list)

  * Default: `[]`
  * Example: `["modid:reinforced_concrete", "anothermod:block_metal"]`.

* **`customNonSolidBlocks`** (string list)

  * Default: `[]`
  * Example: `["modid:transparent_plastic", "anothermod:block_fence"]`.

* **`customThinBlocks`** (string list)

  * Default: `[]`
  * Example: `["modid:thin_grate", "anothermod:block_bars"]`.

* **`customLiquidBlocks`** (string list)

  * Default: `[]`
  * Example: `["modid:oil", "anothermod:poison_water"]`.

* **`customAirBlocks`** (string list)

  * Default: `[]`
  * Rarely used—treat special “invisible barrier” or modded “air-like” blocks as mufflers.

### 5.3 Fabric-specific Muffling Settings

Fabric uses explicit per-category enable flags and per-block range/weight reductions instead of the Forge/NeoForge factor model.

* **`mufflingAreaRadius`** (int)

  * Default: `0`
  * Radius around the ray path to check for muffling blocks. 0 = only the direct line; 1 = 3x3; 2 = 5x5, etc.

* **`woolMufflingEnabled`** (boolean) — default: `true`
* **`customWoolBlocks`** (list) — default: `[]`
* **`woolBlockRangeReduction`** (int) — default: `6`
* **`woolBlockWeightReduction`** (double) — default: `0.6`

* **`solidMufflingEnabled`** (boolean) — default: `true`
* **`customSolidBlocks`** (list) — default: `[]`
* **`solidBlockRangeReduction`** (int) — default: `4`
* **`solidBlockWeightReduction`** (double) — default: `0.4`

* **`nonSolidMufflingEnabled`** (boolean) — default: `true`
* **`customNonSolidBlocks`** (list) — default: `[]`
* **`nonSolidBlockRangeReduction`** (int) — default: `3`
* **`nonSolidBlockWeightReduction`** (double) — default: `0.3`

* **`thinMufflingEnabled`** (boolean) — default: `true`
* **`customThinBlocks`** (list) — default: `[]`
* **`thinBlockRangeReduction`** (int) — default: `2`
* **`thinBlockWeightReduction`** (double) — default: `0.2`

* **`liquidMufflingEnabled`** (boolean) — default: `true`
* **`customLiquidBlocks`** (list) — default: `[]`
* **`liquidBlockRangeReduction`** (int) — default: `1`
* **`liquidBlockWeightReduction`** (double) — default: `0.1`

Note: Fabric does not have `mufflingFactorAir` / `customAirBlocks`.

---

## 6 Stealth & Detection Settings

> **Located under** `[COMMON.stealth]` and its sub-sections in `soundattract-common.toml`.
>
> **Platform note:**
> - All platforms (Forge/NeoForge/Fabric) define global stealth and detection options.
> - Additionally, Fabric supports per-mob overrides via `specialMobProfilesRaw` → `detectionOverrides` (see section `3 Mob Profiles`).
> We have four sub-categories here:
>
> 1. **General Stealth**
> 2. **Player Stance Ranges**
> 3. **Environmental Factors (Light, Weather, Env. Camouflage)**
> 4. **Player Actions (Movement, Invisibility, Held-Item/Enchantment Penalties, Camouflage System)**

### 6.1 General Stealth Mechanics

* **`enableStealthMechanics`** (boolean)

  * Default: `true`
  * If `false`, mobs ignore visual stealth (only sound logic applies).

* **`stealthCheckInterval`** (int)

  * Default: `20` (Forge/NeoForge)
  * Fabric: `30`
  * How often (in ticks) the server recalculates “can the mob see the player?” This is separate from sound scanning.

* **`stealthGracePeriodTicks`** (int)

  * Default: `40` (Forge/NeoForge)
  * Fabric equivalent key: `targetLossGracePeriodTicks` = `60`
  * If a player briefly breaks line-of-sight (e.g., ducking behind a pillar), the mob “remembers” visibility for this many ticks before completely forgetting the target.

* **`minStealthDetectionRange`** (double)

  * Default: `8.0`
  * Minimum possible distance (in blocks) a mob can detect a fully camouflaged player+stance.

* **`maxStealthDetectionRange`** (double)

  * Default: `64.0`
  * Maximum detection distance (in blocks) if the player is fully visible (no camouflage or stealth effects) and standing.

---

### 6.2 Player Stance Ranges

These base values apply **before** any camouflage/movement/weather modifiers:

* **`standingDetectionRangePlayer`** (double)

  * Default: `32.0` (Forge/NeoForge)
  * Fabric base: `standingDetectionRange = 32.0` and `standingDetectionRangeCamouflage = 1.0`
  * Base range for a standing player (no camouflage).

* **`sneakingDetectionRangePlayer`** (double)

  * Default: `16.0` (Forge/NeoForge)
  * Fabric base: `sneakDetectionRange = 12.0` and `sneakDetectionRangeCamouflage = 1.0`
  * Base range for a sneaking (crouched) player.

* **`crawlingDetectionRangePlayer`** (double)

  * Default: `8.0` (Forge/NeoForge)
  * Fabric base: `crawlDetectionRange = 4.0` and `crawlDetectionRangeCamouflage = 1.0`
  * Base range for a crawling (shift+forward) player.

---

### 6.3 Environmental Factors

#### 6.3.1 Light & Darkness

* **`neutralLightLevel`** (int)

  * Default: `8` (Forge/NeoForge)
  * Fabric: `7.0`
  * Light level at which no brightness-based stealth bonus/penalty applies.
  * When block light + sky light > this value → better visibility to mobs (range increases).
  * When < this value → player is darker, easier to hide.

* **`lightLevelSensitivity`** (double)

  * Default: `0.1` (Forge/NeoForge)
  * Fabric: `0.8`
  * How strongly light level affects detection range.
  * Each 1 unit of light above `neutralLightLevel` multiplies detection by `(1 + lightLevelSensitivity)`; below → multiplies by `(1 - lightLevelSensitivity)`.

* **`minLightFactor`** (double)

  * Default: `0.5` (Forge/NeoForge)
  * Fabric: `0.2`
  * The smallest multiplier allowed when in total darkness. Example: If light is 0, detection range is `base × minLightFactor`.

* **`maxLightFactor`** (double)

  * Default: `1.5` (Forge/NeoForge)
  * Fabric: `3.0`
  * The largest multiplier allowed under very bright (e.g., sunlight) conditions.

#### 6.3.2 Weather (Rain/Thunder)

* **`rainStealthFactor`** (double)

  * Default: `0.8`
  * If the world is raining (anywhere within mob’s dimension), multiply final detection range by this (20% stealth).

* **`thunderStealthFactor`** (double)

  * Default: `0.6`
  * If there is an active thunderstorm, multiply final detection range by this (40% stealth).

#### 6.3.3 Environmental Camouflage (Color Matching)

> Players can blend into foliage, stone, sand, or other biomes by wearing armor whose color matches the environment. This requires modded “environmental camouflage” settings.

* **`enableEnvironmentalCamouflage`** (boolean)

  * Default: `false`
  * If `true`, the mod will sample nearby block colors and compare them to dyed armor.

* **`environmentalCamouflageMaxEffectiveness`** (double)

  * Default: `0.8`
  * Maximum fraction (0–1) of the camouflage bonus if color matches perfectly.

* **`environmentalCamouflageColorMatchThreshold`** (int)

  * Default: `10`
  * The maximum “color distance” (in RGB space) allowed to count as a match. Lower → stricter matching.

* **`environmentalCamouflageOnlyDyedLeather`** (boolean)

  * Default: `true`
  * If `true`, only dyed leather armor pieces are considered for environmental camouflage. Otherwise, any armor with a custom model showing color is allowed.

* **`customArmorColors`** (string list)

  * Default: `[]`
  * Format per entry: `"itemId;colorHex"` (e.g., `"alexsmobs:grizzly_fur:#A0522D"`).
  * Defines additional blocks or items whose color is used in sampling.

* **`envColorSampleRadius`** (int)

  * Default: `5`
  * Radius (in blocks) around the player to sample block colors (only within ±`envColorSampleYOffsetStart` to ±`envColorSampleYOffsetEnd`).

* **`envColorSampleYOffsetStart`** (int)

  * Default: `-1`
  * How many blocks below the player’s eye level to start sampling.

* **`envColorSampleYOffsetEnd`** (int)

  * Default: `1`
  * How many blocks above the player’s eye level to sample.

* **`enableEnvironmentalMismatchPenalty`** (boolean)

  * Default: `false`
  * If enabled, wearing armor that **does not** match the sampled environment color applies a penalty (makes you easier to see).

* **`environmentalMismatchPenaltyFactor`** (double)

  * Default: `1.2`
  * Multiplier to detection range if camouflage color is badly mismatched.

* **`environmentalMismatchThreshold`** (int)

  * Default: `20`
  * If the color distance between armor and environment blocks exceeds this threshold, the mismatch penalty applies.

---

### 6.4 Player Actions & Camouflage System

#### 6.4.1 Movement & Stationary

* **`movementStealthPenalty`** (double)

  * Default: `1.2`
  * If the player’s horizontal speed ≥ `movementThreshold`, multiply detection range by this (harder to hide while moving).

* **`stationaryStealthBonusFactor`** (double)

  * Default: `0.8`
  * If the player’s horizontal speed < `movementThreshold`, multiply detection range by this (easier to hide while standing still).

* **`movementThreshold`** (double)

  * Default: `0.003`
  * Minimum horizontal velocity required to count as “moving.”

#### 6.4.2 Invisibility

* **`invisibilityStealthFactor`** (double)

  * Default: `0.1`
  * If the player has the vanilla `Invisibility` effect, multiply detection range by this (90% stealth).

#### 6.4.3 Held-Item & Enchantment Penalties

* **`enableHeldItemPenalty`** (boolean)

  * Default: `true`
  * If `true`, any non-empty item in the player’s main hand increases detectability.

* **`heldItemPenaltyFactor`** (double)

  * Default: `1.1`
  * Multiplier to detection range if the player is holding any item (e.g., sword, pickaxe).

* **`enableEnchantmentPenalty`** (boolean)

  * Default: `true`
  * If `true`, visibly enchanted armor or tools/weapons (without a conceal enchantment) multiply detection range.

* **`armorEnchantmentPenaltyFactor`** (double)

  * Default: `1.15`
  * Per-piece multiplier if that armor piece is visibly enchanted. Stacked multiplicatively if multiple pieces.

* **`heldItemEnchantmentPenaltyFactor`** (double)

  * Default: `1.15`
  * Multiplier if the held item is visibly enchanted (e.g., a diamond sword with Sharpness).

#### 6.4.4 “Item Camouflage” (Armor-Only) – Simple Mode

> This is a fallback if you don’t want to define full `camouflageSets`. Instead, you can list a group of armor-only IDs and grant a flat bonus if the player is wearing **all four**.

* **`camouflageArmorItems`** (string list)

  * Default: `[]`
  * Example:

    ```toml
    camouflageArmorItems = [
      "minecraft:leather_helmet",
      "minecraft:leather_chestplate",
      "minecraft:leather_leggings",
      "minecraft:leather_boots"
    ]
    ```
  * If the player is wearing exactly this full set of four items, they get a flat stealth bonus (no adjacent blocks needed).

* **`requireFullSetForCamouflageBonus`** (boolean)

  * Default: `false`
  * If `true`, you must wear exactly all four items from `camouflageArmorItems` to get `fullArmorStealthBonus`.

* **`fullArmorStealthBonus`** (double)

  * Default: `0.85`
  * If wearing the full set listed in `camouflageArmorItems` (and `requireFullSetForCamouflageBonus = true`), multiply detection range by this (15% stealth boost).

#### 6.4.5 Full “Camouflage Sets” (Armor + Adjacent Blocks)

> Use this for more advanced, multi-factor camouflage that combines armor color + adjacent block matching + distance scaling.

* **`enableCamouflage`** (boolean)

  * Default: `true`
  * If `false`, all full-set camouflage logic is disabled (only “item camouflage” applies if configured).

* **`camouflageSets`** (string list)

  * Each entry:

    ```
    "<colorKey>;<helmetID>;<chestplateID>;<leggingsID>;<bootsID>;<block1ID>;<block2ID>;..."
    ```
  * Example:

    ```toml
    camouflageSets = [
      "00FF00;minecraft:leather_helmet;minecraft:leather_chestplate;minecraft:leather_leggings;minecraft:leather_boots;minecraft:green_wool;minecraft:green_stained_glass"
    ]
    ```
  * **How it works:**

    1. The player wears all four matching armor pieces (hex color = first field).
    2. If standing next to up to 6 matching blocks (IDs after the armor IDs), the camouflage “score” approaches the camouflage minimum detection range (per stance).
    3. Partial matching (armor + blocks) if `allowPartialBonusIfFullSetRequired = true` (see below).

* **`allowPartialBonusIfFullSetRequired`** (boolean)

  * Default: `false`
  * If `true`, the player can get partial camouflage even if some armor pieces or blocks are missing. If `false`, you need the full four armor pieces (and optionally at least one adjacent block) to get any benefit from this set.

* **`helmetCamouflageEffectiveness`** (double)

  * Default: `0.25`
  * Fractional weight that each matching helmet contributes to the overall camouflage score.

* **`chestplateCamouflageEffectiveness`** (double)

  * Default: `0.25`

* **`leggingsCamouflageEffectiveness`** (double)

  * Default: `0.25`

* **`bootsCamouflageEffectiveness`** (double)

  * Default: `0.25`
  * (The four armor pieces together sum to 1.0 if fully matching.)

* **`maxCamouflageEffectivenessCap`** (double)

  * Default: `1.0`
  * The maximum fraction (0–1) that armor alone (no blocks) can contribute. Usually less than 1 so that blocks still matter.

* **`camouflageArmorPieceWeight`** (double)

  * Default: `0.5`
  * If partial matching is allowed, each matching armor piece counts this much toward reducing detection range.

* **`camouflageBlockMatchWeight`** (double)

  * Default: `1.0`
  * Each adjacent matching block counts this much. Typically higher than armor so blocks matter more.

* **`camouflageColorSimilarityWeight`** (double)

  * Default: `0.1`
  * If > 0, allows dyed leather that is “close” in color space (rather than exactly matching `colorKey`). Weighted by how close.

* **`camouflageColorSimilarityThreshold`** (double)

  * Default: `0.2`
  * Tolerance (0–1) for color closeness (e.g., 0.2 means up to 20% difference in color values is still considered a match).

* **`camouflageDistanceScaling`** (boolean)

  * Default: `true`
  * If `true`, camouflage becomes less effective at longer ranges.

* **`camouflageDistanceMax`** (double)

  * Default: `32.0`
  * Beyond this distance (in blocks), camouflage effectiveness is scaled down to `camouflageDistanceMinEffectiveness`.

* **`camouflageDistanceMinEffectiveness`** (double)

  * Default: `0.5`
  * The minimal fraction (0–1) that camouflage can provide at `camouflageDistanceMax` and beyond.

## 6.5 Mob Field of View.
* **`fovOverrides`** (list)
  * A list of mobs with an overridden FOV (default 200 horizontal, 135 vertical).
  * Follow this format: "modid:mobid, horizontal fov, vertical fov", ....

* **`fovExclusionList`** (list)
  * A list of mobs that should not use FOV.
  * By default, the Warden, the Ender Dragon, and the Wither do not use FOV.

---

## 7 Integrations

> **Located under** `[COMMON.integrations]` in `soundattract-common.toml`.
>
> **Platform notes:**
> - TacZ: Forge/NeoForge only. Not applicable on Fabric.
> - Simple Voice Chat: available on all platforms (defaults differ on Fabric).
> - Point Blank: Fabric integration provided (Forge/NeoForge use TacZ by default).


### 7.1 TacZ Gun Mod

* **`enableTaczIntegration`** (boolean)

  * Default: `false`
  * If `true`, mobs will detect TacZ reload and shooting sounds.


* **`taczReloadRange`** (double)

  * Default: `30.0`
  * Detection range (blocks) for TacZ reload events.


* **`taczReloadWeight`** (double)

  * Default: `10.0`
  * Sound weight for TacZ reload.


* **`taczShootRange`** (double)

  * Default: `40.0`
  * Detection range (blocks) for TacZ shoot events.


* **`taczShootWeight`** (double)
* **`taczGunShootDecibels`** (string list)

  * Default: `[]`
  * Example entry:

    ```toml
    taczGunShootDecibels = [
      "tacz:ak47;158.9",
      "tacz:deserteagle;154.3"
    ]
    ```
  * Each is `"soundId;decibelValue"`. Used to map TacZ gun registry sounds to decibel levels.


* **`taczAttachmentReductions`** (string list)

  * Default: `[]`
  * Example:

    ```toml
    taczAttachmentReductions = [
      "tacz:suppressor;35.0",
      "tacz:flash_hider;15.0"
    ]
    ```
  * Each is `"attachmentId;reductionValue"`. Lower decibel => less audible.


* **`taczAttachmentReductionDefault`** (double)

  * Default: `10.0`
  * Default reduction to apply if a TacZ gun’s attachment is not explicitly listed above.


* **`gunshotBaseDetectionRange`** (double)

  * Default: `128.0`
  * The base visual detection range (in blocks) when a gunshot occurs, before muzzle attachments are factored in.


* **`gunshotDetectionDurationTicks`** (int)

  * Default: `60`
  * How long (in ticks) the increased detection from a gunshot lasts. 20 ticks = 1 second.

> Note:
> For TacZ muzzle-flash visibility checks, final flash detection range is computed as `gunshotBaseDetectionRange` minus any matching values from `taczMuzzleFlashReductions` for the equipped muzzle attachment. The result is clamped to a minimum of 0.


* **`taczMuzzleFlashReductions`** (string list)

  * Default: `[]`
  * Example:

    ```toml
    taczMuzzleFlashReductions = [
            "tacz:muzzle_silencer_mirage;100.0",
            "tacz:muzzle_silencer_vulture;110.0",
            "tacz:muzzle_silencer_knight_qd;105.0",
    ]
    ```
  * Each is "`attachmentId;reductionValue`". TacZ attachment visual flash reduction. Positive values reduce flash range; negative values increase it (e.g., muzzle brakes). Format: `modid:item;reduction_amount`.

* **`enableVoiceChatIntegration`** (boolean)

  * **Defaults by platform:**
    - **Forge/NeoForge:** `false`
    - **Fabric:** `true`
  * If `true`, mobs will detect player voice chat audio (“speaking” in Simple Voice Chat).


* **`voiceChatWhisperRange`** (int)

  * **Defaults by platform:**
    - **Forge/NeoForge:** `20`
    - **Fabric:** `8`
  * Range (blocks) for detecting “whisper” voice chat.


* **`voiceChatNormalRange`** (int)

  * **Defaults by platform:**
    - **Forge/NeoForge:** `40`
    - **Fabric:** `32`
  * Range (blocks) for normal (unamplified) voice chat.


* **`voiceChatWeight`** (double)

  * **Defaults by platform:**
    - **Forge/NeoForge:** `10.0`
    - **Fabric:** `50.0`
  * Sound weight for voice chat events.


* **`voiceChatDbThresholdMap`** (string list)

  * New in 4.0.7: dynamically scales the effective voice chat range based on live mic loudness.
  * Each entry is `"threshold:multiplier"`.
    - `threshold`: normalized dB in `0…127`.
    - `multiplier`: applied to the base whisper/normal range.
  * Processing: read dBFS in `-127…0`, normalize to `normDb = dbFS + 127` (so `0…127`), then pick the first mapping with `normDb >= threshold`.
  * Default mapping if unset/empty: `50:1.0`, `30:0.7`, `10:0.3` (below `10` → effectively 0).
  * Example:
    ```toml
    voiceChatDbThresholdMap = [
      "70:1.3",  # very loud → extend range ~30%
      "50:1.0",  # normal speaking → base range
      "30:0.7",  # quiet → 70% of base
      "10:0.3"   # near-silence → 30% of base
    ]
    ```

See Section 9.5 for examples of configuring `voiceChatDbThresholdMap`.

> **Platform note (Plasmo Voice):**
> On Forge/NeoForge, the mod can optionally load a Plasmo Voice add-on if present to integrate voice events. On Fabric, the integration uses the Fabric-compatible voice chat plugin API; Plasmo Voice availability differs.


### 7.3 Point Blank (Fabric)

> **Fabric-only** integration for the Point Blank mod. Not applicable on Forge/NeoForge (use TacZ section above).


* **`enablePointBlankIntegration`** (boolean)

  * Default (Fabric): `true`
  * If `true`, custom gun sounds from Point Blank are mapped to Attract to Sound events.


* **`pointblankReloadRange`** (double)

  * Default (Fabric): `9.0`
  * Fallback detection range for reload sounds when a gun-specific value isn’t found.


* **`pointblankReloadWeight`** (int)

  * Default (Fabric): `9`
  * Fallback sound weight for reload events.


* **`pointblankShootRange`** (double)

  * Default (Fabric): `128.0`
  * Fallback detection range for shoot sounds; known guns use their per-weapon mapping in `pointblankGunShootRanges`.


* **`pointblankShootWeight`** (int)

  * Default (Fabric): `10`
  * Fallback sound weight for shoot events; known guns use `per-weapon range / 10.0`.


* **`pointblankBaseAttachmentReduction`** (double)

  * Default (Fabric): `0.0`
  * Flat decibel reduction applied to all gunshots prior to per-attachment adjustments.


* **`gunshotBaseDetectionRange`** (double)

  * Default (Fabric): `128.0`
  * Base visual detection range when a gunshot occurs (before muzzle attachments).


* **`gunshotDetectionDurationTicks`** (int)

  * Default (Fabric): `60`
  * Duration (ticks) for the increased gunshot detection window.


* **`pointblankGunShootRanges`** (string list)

  * Default (example subset on Fabric):

    ```toml
    pointblankGunShootRanges = [
      "pointblank:glock17;128.0",
      "pointblank:deserteagle;140.0",
      "pointblank:m4a1;118.0",
      "pointblank:ak74;128.0",
      "pointblank:javelin;200.0"
    ]
    ```
  * Entries are "`modid:item;range`" (in blocks). These are effective detection ranges, not true decibels. You can add custom guns here.


* **`pointblankAttachmentSoundReductions`** (string list)

  * Default (Fabric): includes common suppressors, e.g.:

    ```toml
    pointblankAttachmentSoundReductions = [
      "pointblank:ar_suppressor;40.0",
      "pointblank:ak_suppressor;40.0",
      "pointblank:smg_suppressor;40.0"
    ]
    ```
  * Each entry is `"attachmentId;reductionValue"` (decibels reduced).


* **`pointblankMuzzleFlashReductions`** (string list)

  * Default (Fabric): mirrors common suppressors, e.g.:

    ```toml
    pointblankMuzzleFlashReductions = [
      "pointblank:ar_suppressor;90.0",
      "pointblank:ak_suppressor;90.0",
      "pointblank:smg_suppressor;90.0"
    ]
    ```
  * Positive values reduce flash range; negative values increase it (e.g., muzzle brakes).


---

## 8 🛠️ Advanced Customization & Quick Reference

{{ ... }}
Use this as a **cheat-sheet** for quickly tuning the most common parameters. All names and descriptions correspond exactly to fields in `soundattract-common.toml`.

### 8.0 Glossary & Units

* **Range (blocks)**

  * Horizontal radius in blocks within which mobs can detect a sound or see a player (after modifiers).
  * Used by `rawSoundDefaults` and as fallbacks in TacZ/Point Blank integrations.

* **Weight (intensity)**

  * Dimensionless “loudness/urgency” factor. Higher = more attractive to mobs and stronger tie-breaker versus other sounds.
  * Heuristics: TacZ weight ≈ gun decibels ÷ 10. Point Blank fallback weight = per-weapon range ÷ 10.

* **Decibels (TacZ) vs. Effective Range (Point Blank)**

  * TacZ: guns define real-world-like `decibels`; attachments subtract dB via `taczAttachmentReductions`.
  * Point Blank (Fabric): per-weapon entries are effective detection ranges (in blocks), not literal dB.
  * Both TacZ and Point Blank share the global visual flash fields: `gunshotBaseDetectionRange` and `gunshotDetectionDurationTicks`.

* **Ticks**

  * 20 ticks = 1 second.
  * Common timing fields: `scanCooldownTicks`, `stealthCheckInterval`, `groupAssignInterval`, `gunshotDetectionDurationTicks`.

* **Multipliers**

  * Voice Chat: `voiceChatDbThresholdMap` chooses a multiplier × base whisper/normal range.
  * Stealth: light/weather/movement/invisibility multiply visual detection ranges.

* **Detection Window (Gunshots)**

  * `gunshotDetectionDurationTicks` = time the enhanced visual detection from a muzzle flash persists.
  * Muzzle flash final range is clamped: `max(0, gunshotBaseDetectionRange − attachmentReduction)`.

* **Global Gates (minimum weights)**

  * `minSoundLevelForPlayer` and `minSoundLevelForMob` act as thresholds before per-sound ranges apply. Integration-generated events below these minima are ignored.

### 8.1 AI & Sound

* `debugLogging`
* `enableRaycastCache`
* `soundLifetimeTicks`
* `scanCooldownTicks`
* `minTpsForScanCooldown` / `maxTpsForScanCooldown`
* `arrivalDistance`
* `mobMoveSpeed`
* `maxSoundsTracked`

### 8.2 Mob & Group AI

* **Mob Interaction:**

  * `attractedEntities`
  * `specialMobProfilesRaw`

* **Group AI:**

  * `maxGroupSize`
  * `leaderGroupRadius`
  * `groupDistance`
  * `leaderSpacingMultiplier`
  * `numEdgeSectors`
  * `groupAssignInterval`
  * `maxLeaders`
  * `edgeMobSmartBehavior`

### 8.3 Sound Properties

* `soundIdWhitelist`
* `rawSoundDefaults`
* `minSoundLevelForPlayer`
* `minSoundLevelForMob`

### 8.4 Muffling & Block Effects

* `enableBlockMuffling`
* `maxMufflingBlocksToCheck`
* `mufflingFactorWool` / `mufflingFactorSolid` / `mufflingFactorNonSolid` / `mufflingFactorThin` / `mufflingFactorLiquid` / `mufflingFactorAir`
* `customWoolBlocks` / `customSolidBlocks` / `customNonSolidBlocks` / `customThinBlocks` / `customLiquidBlocks` / `customAirBlocks`

### 8.5 Stealth & Detection

* **General Stealth:**

  * `enableStealthMechanics`
  * `stealthCheckInterval`
  * `stealthGracePeriodTicks`
  * `minStealthDetectionRange`
  * `maxStealthDetectionRange`

* **Stance Ranges:**

  * `standingDetectionRangePlayer`
  * `sneakingDetectionRangePlayer`
  * `crawlingDetectionRangePlayer`

* **Light & Weather:**

  * `neutralLightLevel`
  * `lightLevelSensitivity`
  * `minLightFactor` / `maxLightFactor`
  * `rainStealthFactor` / `thunderStealthFactor`

* **Environmental Camouflage:**

  * `enableEnvironmentalCamouflage`
  * `environmentalCamouflageMaxEffectiveness`
  * `environmentalCamouflageColorMatchThreshold`
  * `environmentalCamouflageOnlyDyedLeather`
  * `customArmorColors`
  * `envColorSampleRadius` / `envColorSampleYOffsetStart` / `envColorSampleYOffsetEnd`
  * `enableEnvironmentalMismatchPenalty` / `environmentalMismatchPenaltyFactor` / `environmentalMismatchThreshold`

* **Movement & Invisibility:**

  * `movementStealthPenalty`
  * `stationaryStealthBonusFactor`
  * `movementThreshold`
  * `invisibilityStealthFactor`

* **Held-Item & Enchantment:**

  * `enableHeldItemPenalty` / `heldItemPenaltyFactor`
  * `enableEnchantmentPenalty` / `armorEnchantmentPenaltyFactor` / `heldItemEnchantmentPenaltyFactor`

* **Armor-Only Camouflage:**

  * `camouflageArmorItems`
  * `requireFullSetForCamouflageBonus`
  * `fullArmorStealthBonus`

* **Full Camouflage Sets (Armor + Blocks):**

  * `enableCamouflage`
  * `camouflageSets`
  * `allowPartialBonusIfFullSetRequired`
  * `helmetCamouflageEffectiveness` / `chestplateCamouflageEffectiveness` / `leggingsCamouflageEffectiveness` / `bootsCamouflageEffectiveness`
  * `maxCamouflageEffectivenessCap`
  * `camouflageArmorPieceWeight` / `camouflageBlockMatchWeight`
  * `camouflageColorSimilarityWeight` / `camouflageColorSimilarityThreshold`
  * `camouflageDistanceScaling` / `camouflageDistanceMax` / `camouflageDistanceMinEffectiveness`

### 8.6 Integrations

Note: `gunshotBaseDetectionRange` and `gunshotDetectionDurationTicks` are global and shared by both TacZ and Point Blank integrations.

* **TacZ:**

  * `enableTaczIntegration`
  * `taczReloadRange` / `taczReloadWeight`
  * `taczShootRange` / `taczShootWeight`
  * `taczGunShootDecibels`
  * `taczAttachmentReductions`
  * `taczAttachmentReductionDefault`
  * `taczMuzzleFlashReductions` (used with global `gunshotBaseDetectionRange`)

* **Simple VC:**

  * `enableVoiceChatIntegration`
  * `voiceChatWhisperRange` / `voiceChatNormalRange`
  * `voiceChatWeight`
  * `voiceChatDbThresholdMap`

* **Point Blank (Fabric):**

  * `enablePointBlankIntegration`
  * `pointblankReloadRange` / `pointblankReloadWeight`
  * `pointblankShootRange` / `pointblankShootWeight`
  * `pointblankBaseAttachmentReduction`
  * `gunshotBaseDetectionRange` / `gunshotDetectionDurationTicks`
  * `pointblankGunShootRanges`
  * `pointblankAttachmentSoundReductions`
  * `pointblankMuzzleFlashReductions`

---

## 9 📝 Example Config Snippets

Below are **copy-and-paste** examples for common tasks. Insert these into the corresponding section of `soundattract-common.toml`.

### 9.1 Add Modded Mobs to Be Attracted

```toml
# ───────── Mob Interaction ─────────
attractedEntities = [
  "minecraft:zombie",
  "alexsmobs:grizzly_bear",
  "yourmod:custom_mob"
]
```

### 9.2 Create Special Mob Profiles

```toml
# ───────── Mob Profiles ─────────
specialMobProfilesRaw = [
  # Alpha Zombie: hears player.hurt & player.death louder; has longer standing detection
  "AlphaZombie;minecraft:zombie;{IsAlpha:1b};minecraft:entity.player.hurt:60.0:3.0,minecraft:entity.player.death:50.0:4.0;standing:80.0,sneaking:40.0,crawling:20.0",

  # Any piglin hears barrel open at close range, no stance overrides
  "StealthPiglin;minecraft:piglin;;minecraft:block.barrel.open:15.0:1.0;;"
]
```

### 9.3 Add Custom Blocks for Muffling

```toml
# ───────── Muffling ─────────
customWoolBlocks = [
  "minecraft:wool",
  "moddedwool:blue_wool",
  "yourmod:reinforced_wool"
]
customSolidBlocks = [
  "minecraft:stone",
  "yourmod:reinforced_concrete"
]
customNonSolidBlocks = [
  "minecraft:fence",
  "anothermod:transparent_panel"
]
customThinBlocks = [
  "modid:thin_grate"
]
customLiquidBlocks = [
  "anothermod:poison_water"
]
customAirBlocks = [
  "invisiblebarriermod:invisible_barrier"
]
```

### 9.4 Define Camouflage Sets

```toml
# ───────── Item-+-Block Camouflage Sets ─────────
enableCamouflage = true

camouflageSets = [
  # Full leather set dyed green + adjacent green wool or grass grants stealth
  "00FF00;minecraft:leather_helmet;minecraft:leather_chestplate;minecraft:leather_leggings;minecraft:leather_boots;minecraft:green_wool;minecraft:grass_block",
  
  # Desert Camo: dyed tan leather + adjacent sand or sandstone blocks
  "C2B280;minecraft:leather_helmet;minecraft:leather_chestplate;minecraft:leather_leggings;minecraft:leather_boots;minecraft:sand;minecraft:sandstone"
]
```

### 9.5 Enable Simple Voice Chat Integration

> Defaults differ by platform. Choose the block that matches your platform.

```toml
# Minimal (any platform)
enableVoiceChatIntegration = true
```

```toml
# ───────── Simple VC (Forge/NeoForge) ─────────
enableVoiceChatIntegration = true
voiceChatWhisperRange = 20
voiceChatNormalRange = 40
voiceChatWeight = 10.0
# Optional dB→multiplier map (dynamic range scaling)
voiceChatDbThresholdMap = [
  "50:1.0",
  "30:0.7",
  "10:0.3"
]
```

```toml
# ───────── Simple VC (Fabric) ─────────
enableVoiceChatIntegration = true
voiceChatWhisperRange = 8
voiceChatNormalRange = 32
voiceChatWeight = 50.0
# Optional dB→multiplier map (dynamic range scaling)
voiceChatDbThresholdMap = [
  "50:1.0",
  "30:0.7",
  "10:0.3"
]
```

### 9.6 Fine-Tune Edge Mob Scout Timing

```toml
# ───────── Group AI ─────────
edgeMobSmartBehavior = true
numEdgeSectors = 12
groupAssignInterval = 100   # runs group-assignment every 100 ticks instead of 200
```

### 9.7 TacZ Quick Example (Forge/NeoForge)

```toml
# Minimal
enableTaczIntegration = true
```

```toml
# ───────── TacZ (Forge/NeoForge) ─────────
enableTaczIntegration = true
  
# Map gun sound IDs to decibel levels (higher = louder)
taczGunShootDecibels = [
  "tacz:ak47;158.9",
  "tacz:deserteagle;154.3"
]
 
# Attachment sound reductions (decibels subtracted)
taczAttachmentReductions = [
  "tacz:suppressor;35.0",
  "tacz:flash_hider;15.0"
]
taczAttachmentReductionDefault = 10.0
  
# Visual flash tuning: base flash visibility and per-muzzle reductions
gunshotBaseDetectionRange = 128.0
gunshotDetectionDurationTicks = 60
taczMuzzleFlashReductions = [
  "tacz:muzzle_silencer_mirage;100.0",
  "tacz:muzzle_silencer_vulture;110.0",
  "tacz:muzzle_silencer_knight_qd;105.0"
]
```

### 9.8 Point Blank Quick Example (Fabric)

```toml
# Minimal
enablePointBlankIntegration = true
```

```toml
# ───────── Point Blank (Fabric) ─────────
enablePointBlankIntegration = true

# Per-weapon detection range mapping (in blocks)
pointblankGunShootRanges = [
  "pointblank:glock17;128.0",
  "pointblank:deserteagle;140.0",
  "pointblank:m4a1;118.0",
  "pointblank:ak74;128.0",
  "pointblank:javelin;200.0"
]

# Fallbacks (used if a gun is not listed above)
pointblankShootRange = 128.0
pointblankShootWeight = 10
pointblankReloadRange = 9.0
pointblankReloadWeight = 9

# Attachment sound reductions (decibels subtracted)
pointblankBaseAttachmentReduction = 0.0
pointblankAttachmentSoundReductions = [
  "pointblank:ar_suppressor;40.0",
  "pointblank:ak_suppressor;40.0",
  "pointblank:smg_suppressor;40.0"
]

# Visual flash tuning: base flash visibility and per-muzzle reductions
gunshotBaseDetectionRange = 128.0
gunshotDetectionDurationTicks = 60
pointblankMuzzleFlashReductions = [
  "pointblank:ar_suppressor;90.0",
  "pointblank:ak_suppressor;90.0",
  "pointblank:smg_suppressor;90.0"
]
```

### 9.9 Scorched Guns Quick Example

```toml
# ───────── Scorched Guns ─────────
# Whitelist Scorched Guns sound IDs and give ranges/weights
soundIdWhitelist = [
  "scorchedguns:weapon.pistol.fire",
  "scorchedguns:weapon.rifle.fire",
  "scorchedguns:weapon.pistol.reload"
]

rawSoundDefaults = [
  "scorchedguns:weapon.pistol.fire:40.0:10.0",  # pistol fire → 40-block range, weight 10.0
  "scorchedguns:weapon.rifle.fire:60.0:20.0",   # rifle fire  → 60-block range, weight 20.0
  "scorchedguns:weapon.pistol.reload:15.0:5.0"  # reload      → 15-block range, weight 5.0
]
```

### 9.10 Ewewukek’s Musket Mod Quick Example

```toml
# ───────── Ewewukek’s Musket Mod ─────────
soundIdWhitelist = [
  "musketmod:musket_fire",
  "musketmod:musket_reload",
  "musketmod:flintlock_fire",
  "musketmod:flintlock_reload"
]

rawSoundDefaults = [
  "musketmod:musket_fire:50.0:18.0",      # musket shot → 50-block range, weight 18.0
  "musketmod:musket_reload:20.0:5.0",     # reload      → 20-block range, weight 5.0
  "musketmod:flintlock_fire:40.0:15.0",   # flintlock   → 40-block range, weight 15.0
  "musketmod:flintlock_reload:15.0:4.0"   # reload      → 15-block range, weight 4.0
]
```

### 9.11 MrCrayfish’s Gun Mod (Unofficial) Quick Example

```toml
# ───────── MrCrayfish’s Gun Mod (Unofficial) ─────────
soundIdWhitelist = [
  "gunmod:handgun_fire",
  "gunmod:handgun_reload",
  "gunmod:rifle_fire",
  "gunmod:rifle_reload"
]

rawSoundDefaults = [
  "gunmod:handgun_fire:35.0:12.0",  # handgun    → 35-block range, weight 12.0
  "gunmod:handgun_reload:12.0:4.0", # reload     → 12-block range, weight 4.0
  "gunmod:rifle_fire:60.0:22.0",    # rifle      → 60-block range, weight 22.0
  "gunmod:rifle_reload:18.0:6.0"     # reload     → 18-block range, weight 6.0
]
```

## 10 🆘 Troubleshooting

* **Config Changes Not Applying?**

  1. Ensure Minecraft is completely closed before editing.
  2. Check `latest.log` (in `logs/`) for parsing errors (e.g., missing commas, invalid types).
  3. Verify all resource locations (`modid:entity_or_block_or_sound`) are spelled exactly (including case).

* **Server TPS Drops with Many Mobs?**

  * Increase `scanCooldownTicks` (e.g., to `50` or `100`).
  * Reduce `maxGroupSize` (e.g., from `64` down to `32`).
  * Disable `edgeMobSmartBehavior` or lower `numEdgeSectors`.
  * Lower `mufflingFactor*` values or reduce `maxMufflingBlocksToCheck`.

* **Camouflage Isn’t Working?**

  * Confirm `enableCamouflage = true`.
  * Check that armor IDs/hex colors match exactly.
  * If using “item-only” mode, ensure `camouflageArmorItems` is filled and `requireFullSetForCamouflageBonus = true`.
  * If environment-camouflage is on, ensure `enableEnvironmentalCamouflage = true` and that `customArmorColors` covers your dyed colors.

* **Mobs Ignore TacZ or Voice Chat Sounds?**

  * Verify the integration is enabled (`enableTaczIntegration = true` or `enableVoiceChatIntegration = true`).
  * Confirm you have the TacZ mod or Simple Voice Chat mod installed on both client and server.
  * Ensure ranges/weights are high enough to be heard (larger ranges for distant triggers).

* **Line-of-Sight Issues (Mob Doesn’t See Player Even in Plain Sight)?**

  * Double-check `stealthCheckInterval` is reasonable (e.g., `20`).
  * Confirm `stealthGracePeriodTicks` isn’t too large (players might remain “invisible” briefly).
  * Examine `neutralLightLevel`, `lightLevelSensitivity`, and `minLightFactor` / `maxLightFactor`—bright lights can make players more visible.

---

> **Reminder:**
> For the most up-to-date and detailed commentary on each field (valid ranges, example values), always refer to the inline comments in the generated `soundattract-common.toml`. Each setting is annotated with guidance directly in the file.

---