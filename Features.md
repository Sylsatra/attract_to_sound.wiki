
# ✨ Features

The **Attract to Sound** mod brings a new dimension of realism and challenge to Minecraft by making hostile mobs (and any you add via configuration) truly react to the world around them. Below is a detailed, consolidated overview of every core feature—organized by category—so you can see exactly what makes this mod unique.

---

## 🎵 1. Realistic Sound-Based Mob AI

* **Every Action Is a Sound Event**

  * Mobs can now hear (and pursue) a wide array of player‐ and environment‐generated noises:

    * Walking, running, sneaking, jumping, crouch‐sprinting
    * Breaking or placing blocks
    * Opening/closing doors, chests, barrels, and other containers
    * Swapping hotbar slots (“clicking” sounds)
    * Attacking mobs or players (sword swipes, arrow shots)
    * Projectile impacts (arrows hitting blocks, fire charges, snowballs)
    * Natural ambient events (e.g., animals moving, minecart collisions)

* **Configurable Range & Weight (Loudness)**

  * Each sound type has two numerical properties:

    1. **Range**: How many blocks away the sound can be heard.
    2. **Weight**: How “intense” or “urgent” the sound is (determines how likely mobs are to prioritize it).
  * Louder actions (e.g., breaking obsidian, TNT explosions) attract mobs from farther away and “override” quieter sounds (e.g., walking on grass).

 ![Mobs swarming toward an explosion source](./img/mobs_attracted_to_explosion.png)

 ![Piston activity drawing nearby mobs](./img/mobs_attracted_to_piston.png)

* **Dynamic Sound Lifetime**

  * Every sound event remains “active” for a configurable number of ticks (default: 600 ticks = 30 seconds). Mobs only track recent, relevant noises.

* **Sound Prioritization & Switching**

  * If multiple sounds occur simultaneously, mobs compare “weights.”
  * A new sound must exceed a configurable fraction of the current target’s weight before a mob switches targets (default `soundSwitchRatio = 0.7`).

---

## 🧱 2. Sound Muffling & Block Attenuation

* **Block‐By‐Block Raycast for Muffling**

  * When a sound occurs, the mod traces a straight line from the source to each mob.
  * At each step, it checks for “muffling blocks” in a small cube (size controlled by `mufflingAreaRadius`).
  * Each muffling block reduces both **range** and **weight** of the sound. If either drops to zero before reaching the mob, that mob cannot hear it.

* **Pre‐Configured Muffling Categories**

  * **Wool** (default: moderate muffling)
  * **Solid Blocks** (stone, metal, reinforced concrete; default: heavy muffling)
  * **Non‐Solid Blocks** (doors, trapdoors, gates; default: light muffling)
  * **Thin Blocks** (fences, iron bars; default: very light muffling)
  * **Liquid Blocks** (water, lava; default: moderate muffling)
  * **Air** (empty space slightly attenuates sound)

* **Custom Muffling Lists**

  * Add any modded block IDs to:

    * `customWoolBlocks`
    * `customSolidBlocks`
    * `customNonSolidBlocks`
    * `customThinBlocks`
    * `customLiquidBlocks`
    * `customAirBlocks`
  * Example: If your mod adds “reinforced\_concrete,” you can include it in `customSolidBlocks` so it muffles like stone.

* **Performance‐Tuning Options**

  * `enableBlockMuffling = true/false` to toggle the entire system.
  * `maxMufflingBlocksToCheck` to limit how many mufflers each raycast can count (prevents extreme CPU in cavernous structures).
  * Per‐category “factor” values adjust how much each block reduces the sound’s remaining range and weight (e.g., set `mufflingFactorSolid = 2.0` for maximum attenuation through stone walls).

---

## 🧠 3. Advanced Mob Grouping & Pathfinding

* **Dynamic Group Formation**

  * When a mob hears a sound, it either:

    1. Investigates **alone**, or
    2. Joins a nearby group if one exists within `leaderGroupRadius` (default: 64 blocks).
  * Each group has a single **Leader**; all other members are **Followers**.

* **Leader Behavior**

  * **Scans & Chooses** which sound to pursue (using `AttractionGoal`).
  * When the Leader “locks on” to a sound, it sets a path for the entire group.
  * If the Leader dies or is unreachable, a new Leader is elected automatically from surviving members.

* **Follower Behavior**

  * Follow the Leader’s path to the sound.
  * Maintain spacing and formation (spacing can be tuned via `leaderSpacingMultiplier`).
  * If a Follower wanders too far (e.g., beyond `groupDistance`), it becomes a **Deserter**—wandering alone until it can rejoin or dies.

* **Smart Edge AI (Scout & Relay System)**

  * When `edgeMobSmartBehavior = true`, the group designates certain members as **Edge Mobs** based on their angular sector around the Leader (circle divided into `numEdgeSectors`, default: 8).
  * **Edge Mob Scout Mission:**

    1. If a new, peripheral sound arises, the designated Edge Mob “scouts” it (breaks formation).
    2. This Edge Mob starts a **delayed relay timer** (configurable).
    3. **If the Edge Mob returns** to the Leader before the timer expires → the Leader ignores the sound (no threat).
    4. **If the Edge Mob fails to return** (distracted or killed) → the Leader assumes the sound was critical and leads the **entire group** to investigate.

* **Fine‐Tuning Group AI**

  * `maxGroupSize`: Maximum members per group (default: 64).
  * `groupAssignInterval`: How often (in ticks) the server recalculates group membership (default: 200 ticks).
  * `maxLeaders`: Total Leaders simultaneously allowed on the server (default: 16).
  * `groupDistance`: Maximum distance between members to count as “together” (default: 128).

---

## 🥷 4. Dynamic Camouflage & Stealth System

### 4.1 Player Stances & Base Detection

* **Three Stances**

  1. **Standing** (default detection range: 32 blocks)
  2. **Sneaking** (default detection range: 16 blocks)
  3. **Crawling** (sneak+forward; default detection range: 8 blocks)

* **Interpolation with Camouflage**

  * Each stance also has a “minimum camouflaged” range (e.g., if fully camouflaged while crawling, mobs might need to be within 6 blocks to spot you).
  * Detection range = interpolated value between “base” and “camouflage” range, based on your camouflage score (armor + blocks + distance + environment).

### 4.2 Full “Item‐Only” Armor Camouflage (Simple Mode)

* **`camouflageArmorItems`** (list of exactly four armor IDs)

  * If you equip precisely those four pieces (e.g., a full set of dyed leather), you receive a flat detection‐range multiplier.
  * Example:

    ```toml
    camouflageArmorItems = [
      "minecraft:leather_helmet",
      "minecraft:leather_chestplate",
      "minecraft:leather_leggings",
      "minecraft:leather_boots"
    ]
    requireFullSetForCamouflageBonus = true
    fullArmorStealthBonus = 0.85  # 15% stealth boost if wearing that full set
    ```

* **Partial Matching Disabled** by default (you must have all four pieces to get the bonus).

### 4.3 “Armor + Block” Camouflage Sets (Advanced Mode)

* **Define `camouflageSets`** in TOML as:

  ```
  "<hexColorKey>;<helmetID>;<chestplateID>;<leggingsID>;<bootsID>;<blockID_1>;<blockID_2>;..."
  ```

  * Example (forest‐green set):

    ```toml
    "00FF00;minecraft:leather_helmet;minecraft:leather_chestplate;minecraft:leather_leggings;minecraft:leather_boots;minecraft:green_wool;minecraft:grass_block"
    ```
  * You must wear all four matching armor pieces (color‐coded leather or exactly matching item IDs).
  * Stand adjacent (up to 6 directions) to matching blocks to maximize stealth.
  * **More adjacent blocks yield a quadratically stronger effect** (6 blocks = nearly full camouflage; fewer blocks = intermediate effect).

* **Partial vs. Full Matching**

  * If `allowPartialBonusIfFullSetRequired = false`, you only get **any** camouflage if you have:

    1. All four armor pieces, **and**
    2. At least one adjacent matching block.
  * If `allowPartialBonusIfFullSetRequired = true`, you can earn partial stealth for:

    * Matching armor pieces alone (each piece has its own “effectiveness” weight).
    * Each adjacent block (blocks are weighted more heavily than armor pieces by default).

* **Distance Scaling**

  * If `camouflageDistanceScaling = true`, camouflage loses potency at longer distances.
  * At a certain threshold (`camouflageDistanceMax`, default: 32 blocks), your camouflage effect is scaled down to a minimal fraction (e.g., 50% at max distance).

### 4.4 Environmental & Color‐Matching Camouflage

* **Enable Environmental Sampling** (`enableEnvironmentalCamouflage = true`)

  * The mod samples block colors around your eye height in a small box (`envColorSampleRadius`, default: 5 blocks horizontally; `envColorSampleYOffsetStart/End` = –1 to +1 vertically).
  * If your dyed armor closely matches the sampled blocks’ average color (within `environmentalCamouflageColorMatchThreshold`), you gain an extra stealth multiplier (up to `environmentalCamouflageMaxEffectiveness`, default: 0.8).
  * Helpful in dense forests, deserts, or other biomes where wearing the “right” color truly blends you with the terrain.

* **Mismatch Penalty**

  * If `enableEnvironmentalMismatchPenalty = true`, wearing armor that **does not** match the environment (color distance exceeds `environmentalMismatchThreshold`) multiplies your detection range by `environmentalMismatchPenaltyFactor` (default: 1.2).
  * This means wearing bright or highly contrasting armor in a dim setting makes you more visible.

### 4.5 Movement, Light, Weather & Other Modifiers

* **Movement Penalties / Stationary Bonus**

  * If you move faster than `movementThreshold` (default: 0.003), your detection range is multiplied by `movementStealthPenalty` (default: 1.2 → 20% easier to spot).
  * If you are nearly stationary (speed below threshold), you receive a “stationary stealth” multiplier (`stationaryStealthBonusFactor`, default: 0.8 → 20% harder to see).

* **Light Level Effects**

  * Mobs gauge your visibility by ambient light:

    * If ambient light > `neutralLightLevel` (default: 8), your detection range is multiplied by `(1 + lightLevelSensitivity)` per extra light level (brightly lit → easier to spot).
    * If ambient light < `neutralLightLevel`, your detection range is multiplied by `(1 – lightLevelSensitivity)` per missing light level (darker → harder to see).
    * Capped between `minLightFactor` (default: 0.5) and `maxLightFactor` (default: 1.5).

* **Weather (Rain & Thunder)**

  * **Rain:** multiplies final detection range by `rainStealthFactor` (default: 0.8 → 20% stealth).
  * **Thunderstorm:** multiplies by `thunderStealthFactor` (default: 0.6 → 40% stealth).
  * This reflects how rainfall or thunder noise can mask movement and help you stay hidden.

* **Invisibility Effect**

  * If you have the vanilla `Invisibility` potion effect, mobs reduce your detection range by `invisibilityStealthFactor` (default: 0.1 → 90% stealth).

* **Held‐Item & Enchantment Penalties**

  * If `enableHeldItemPenalty = true` and you are holding any non‐empty item, your detection range is multiplied by `heldItemPenaltyFactor` (default: 1.1 → 10% easier to see).
  * If `enableEnchantmentPenalty = true` and your armor or held item is visibly enchanted (with no concealment enchant), your detection range is multiplied by `armorEnchantmentPenaltyFactor` (default: 1.15 per piece) or `heldItemEnchantmentPenaltyFactor` (default: 1.15 for one held item).
  * Multiple enchantments stack multiplicatively (e.g., two enchanted armor pieces = 1.15 × 1.15 ≈ 1.3225).

 ![Concealment enchantment hides glint to avoid penalties](./img/enchantment_concealment.png)

### 4.6 Mob Field of View
* Mobs now have a realistic FOV. (Any mob NOT in this list will use the default FOV (200 horizontal, 135 vertical).)
                        // --- 360° OMNI-DIRECTIONAL VISION ---
                        "minecraft:spider, 360.0, 360.0",
                        "minecraft:cave_spider, 360.0, 360.0",

                        // --- AERIAL VISION (Enhanced Vertical) ---
                        "minecraft:phantom, 200.0, 280.0",
                        "minecraft:vex, 200.0, 280.0",
                        "minecraft:allay, 200.0, 280.0",
                        "minecraft:bat, 20.0, 20.0",    
                        "minecraft:parrot, 200.0, 280.0",
                        "minecraft:ghast, 200.0, 280.0",
                        "minecraft:blaze, 200.0, 280.0",

                        // --- PREY VISION (Wide Horizontal) ---
                        "minecraft:axolotl, 270.0, 90.0",
                        "minecraft:camel, 270.0, 90.0",
                        "minecraft:chicken, 270.0, 90.0",
                        "minecraft:cow, 270.0, 90.0",
                        "minecraft:donkey, 270.0, 90.0",
                        "minecraft:goat, 270.0, 90.0",
                        "minecraft:horse, 270.0, 90.0",
                        "minecraft:mule, 270.0, 90.0",
                        "minecraft:mooshroom, 270.0, 90.0",
                        "minecraft:panda, 270.0, 90.0",
                        "minecraft:pig, 270.0, 90.0",
                        "minecraft:rabbit, 270.0, 90.0",
                        "minecraft:sheep, 270.0, 90.0",
                        "minecraft:sniffer, 270.0, 90.0",
                        "minecraft:strider, 270.0, 90.0",
                        "minecraft:turtle, 270.0, 90.0",
                        "minecraft:villager, 270.0, 90.0",
                        "minecraft:wandering_trader, 270.0, 90.0",
                        "minecraft:slime, 270.0, 120.0",
                        "minecraft:magma_cube, 270.0, 120.0",
                        
                        // --- AQUATIC PREY VISION (Wide Horizontal) ---
                        "minecraft:cod, 300.0, 100.0",
                        "minecraft:pufferfish, 300.0, 100.0",
                        "minecraft:salmon, 300.0, 100.0",
                        "minecraft:squid, 300.0, 100.0",
                        "minecraft:glow_squid, 300.0, 100.0",
                        "minecraft:tadpole, 300.0, 100.0",
                        "minecraft:tropical_fish, 300.0, 100.0",

                        // --- PREDATOR VISION (Focused Forward) ---
                        "minecraft:cat, 140.0, 140.0",
                        "minecraft:ocelot, 140.0, 140.0",
                        "minecraft:wolf, 140.0, 140.0",
                        "minecraft:polar_bear, 140.0, 140.0",
                        "minecraft:fox, 140.0, 140.0",      
                        "minecraft:frog, 140.0, 140.0",      

                        // --- HUMANOID/STANDARD VISION ---
                        "minecraft:zombie, 200.0, 135.0",
                        "minecraft:husk, 200.0, 135.0",
                        "minecraft:drowned, 200.0, 135.0",
                        "minecraft:skeleton, 200.0, 135.0", 
                        "minecraft:stray, 200.0, 135.0",
                        "minecraft:pillager, 200.0, 135.0",
                        "minecraft:vindicator, 200.0, 135.0",
                        "minecraft:evoker, 200.0, 135.0",
                        "minecraft:witch, 200.0, 135.0",
                        "minecraft:piglin, 200.0, 135.0",
                        "minecraft:piglin_brute, 200.0, 135.0",
                        "minecraft:iron_golem, 200.0, 135.0",
                        
                        // --- SPECIAL CASES & MONSTROSITIES ---
                        "minecraft:creeper, 90.0, 90.0",       
                        "minecraft:enderman, 180.0, 240.0",     
                        "minecraft:guardian, 320.0, 180.0",     
                        "minecraft:elder_guardian, 320.0, 180.0",
                        "minecraft:ravager, 160.0, 100.0",     
                        "minecraft:hoglin, 160.0, 100.0",      
                        "minecraft:zoglin, 160.0, 100.0",      
                        "minecraft:shulker, 270.0, 45.0"     
---

## 🗣️ 5. Voice Chat Integration ([Simple Voice Chat](https://modrinth.com/mod/simple-voice-chat))

* **If [Simple Voice Chat](https://modrinth.com/mod/simple-voice-chat) is installed**:
  
  * **Forge/NeoForge defaults**
    - Whisper range: 20 blocks
    - Normal range: 40 blocks
    - `voiceChatWeight`: 10.0
  * **Fabric defaults**
    - Whisper range: 8 blocks
    - Normal range: 32 blocks
    - `voiceChatWeight`: 50.0
  * **Dynamic range via dB map (new):**
    - Your actual attraction range scales with live microphone loudness using `voiceChatDbThresholdMap`.
    - We read peak audio level (dBFS, clamped −127…0), normalize to `normDb = dbFS + 127` (0…127), then choose the first mapping whose threshold ≤ `normDb` to compute a multiplier.
    - Final range = base range × chosen multiplier. Example defaults: `50:1.0`, `30:0.7`, `10:0.3` (below 10 → 0).
    - See Configuration → [Simple Voice Chat](https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#72-simple-voice-chat-mod) for format and examples.
  * Mobs assign voice as a “sound event” with configurable weight.
  * Plasmo Voice note (Forge/NeoForge): if present, an optional add-on can be loaded to integrate voice events.
  * Available on both Forge/NeoForge and Fabric (defaults differ; see Configuration).
  
  * Allows you to **literally whisper** to teammates without swarming zombies, or broadcast your location if you shout.

---

## 🔫 6. TacZ Gun & Attachment Integration (Forge/NeoForge)

* **If [[TacZ Guns](https://www.curseforge.com/minecraft/mc-mods/tacz-guns)](https://www.curseforge.com/minecraft/mc-mods/tacz-guns) is installed (Forge/NeoForge)**:

  * **Gunshot Sounds**: configurable range (default: 40 blocks) and weight (default: 20.0).
  * **Reload Sounds**: slightly quieter (default: 30‐block range, weight: 10.0).
  * **Per‐Gun & Per‐Attachment Decibel Mapping** (`taczGunShootDecibels` & `taczAttachmentReductions`):
  * **Per‐Attachment Flash Mapping** (`taczAttachmentReductionDefault` & `taczMuzzleFlashReductions`):

    * Example: `"tacz:springfield1873:161.0"` means the rifle’s shooting sound has a “161 dB” baseline that translates to a sound weight of 16.1.
    * Adding `tacz:muzzle_silencer_vulture;110.0` reduces decibels of any attached suppressor by 110 dB, making shots much quieter.
    * Muzzle flash visual detection uses a base range and subtracts any matching values from `taczMuzzleFlashReductions` for the equipped muzzle (clamped to ≥ 0).
  * Mobs will focus on high‐decibel gunshots first, enabling tactical suppression and stealth‐takedowns.

> Fabric note: TacZ is not available on Fabric. See Point Blank integration below for Fabric guns.

> See Configuration → [TacZ](https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#71-tacz-gun-mod) for keys and defaults.

## 🔫 6.1 Point Blank Integration (Fabric)

* **If [Point Blank](https://modrinth.com/mod/point-blank) is installed (Fabric)**:

  * **Gunshot/Reload Sounds**: configurable ranges and weights similar to TacZ, using Fabric-specific defaults.
  * **Attachment Sound Reductions** and **Muzzle Flash Reductions** supported.
  * Uses a base visual detection range for muzzle flash, reduced by configured attachment values.
  * See Configuration → [Point Blank (Fabric)](https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#73-point-blank-fabric) for exact keys and defaults.

---

## 🐾 7. Mob Profiles (Custom Behavior Overrides)

* **Define “Special Mob Profiles”** in `specialMobProfilesRaw` to override default sound/detection settings for certain variants or subtypes.

  * **Syntax:**

    ```
    "profileName;mobId;nbtMatcher;soundOverrides;detectionOverrides"
    ```

    1. **`profileName`**: Friendly label (e.g., “AlphaZombie”, “TacticalSkeleton”).
    2. **`mobId`**: Registry name (e.g., `minecraft:zombie`, `alexsmobs:grizzly_bear`, or `*` for any).
    3. **`nbtMatcher`**: Optional JSON NBT filter (e.g., `"{IsElite:1b}"`) to target only mobs with that tag.
    4. **`soundOverrides`**: Comma‐separated `"soundId:range:weight"` entries to replace defaults.
    5. **`detectionOverrides`**: Comma‐separated `"stanceName:rangeValue"` (e.g., `standing:80.0,sneaking:40.0,crawling:20.0`).

* **Example Entry:**

  ```toml
  specialMobProfilesRaw = [
    # Alpha Zombie: hears player.hurt twice as far and has extended vision
    "AlphaZombie;minecraft:zombie;{IsAlpha:1b};
      minecraft:entity.player.hurt:60.0:3.0,minecraft:entity.player.death:50.0:4.0;
      standing:80.0,sneaking:40.0,crawling:20.0"
  ]
  ```

  * Only zombies with the NBT tag `IsAlpha:1b` will use this profile.
  * They hear hurt‐player sounds up to 60 blocks (weight 3.0) instead of the default.
  * Their sight/detection ranges are doubled compared to vanilla.

---

## 🌐 8. Multiplayer & Server Support

* **Server‐Authoritative Configuration**

  * All sound, stealth, and AI logic runs server‐side (no client can bypass it).
  * Client settings (e.g., volume) do not affect mob detection—only the server’s “weight” and “range” values matter.

* **Optimized for TPS**

  * Dynamic scan cooldown scaling:

    * If server TPS drops below `minTpsForScanCooldown`, mobs will automatically slow their “sound scans” (reduce CPU).
    * If TPS is high (> `maxTpsForScanCooldown`), mobs scan more frequently.
  * Caching of raycast results (`enableRaycastCache`) to avoid repeated block checks along the same line.

* **Works in Singleplayer & Any Server Type**

  * Self‐contained: no external dependencies except optional integration mods (Simple Voice Chat, TacZ, Point Blank on Fabric).
  * Compatible with both vanilla multiplayer and modded servers (Forge/Fabric).

### 8.1 Performance Optimizations (v4.0.9)

* **Async sound tracking + per‑tick caching**

  * `AttractionGoal` prioritizes asynchronous sound results and caches decisions each tick to cut redundant scans.

* **Per‑dimension mob grouping**

  * `MobGroupManager` tracks groups and leader caps independently per dimension, reducing cross‑dimension contention.

* **Follower AI pathing fix**

  * Followers now respect `groupDistance` consistently, reducing pointless path recalculations and thrashing.

* **Startup lag mitigation**

  * New `initialGroupComputationDelay` defers the first full group scan after world load to avoid a spike on server start.

* **Quality‑of‑life: config migration**

  * `configSchemaVersion` enables automatic migration of renamed/added keys—no need to delete existing configs.

---

## 🧩 9. Extensible & Mod-Friendly

* **Add Custom Entities, Blocks & Sounds** via the TOML:

  * List additional mob IDs under `attractedEntities`.
  * Include modded block IDs in muffling lists.
  * Add new sound IDs (e.g., `"mod:alarm;40.0;10.0"`) to `rawSoundDefaults` or special profiles.

* **Easy Integration Hooks**

  * Designed to “just work” alongside other mods.
  * If you install any mod that plays custom sounds (e.g., a magic mod, a tech mod, or a machinery mod), simply add those sound IDs to the whitelist or override lists—mobs will react immediately.

* **Data‐Driven Design**

  * All key parameters (ranges, weights, delays, multipliers) are defined in `soundattract-common.toml`.
  * No need to recompile or touch code when tuning—just edit the TOML and reload.

---

## 🙌 10. Intuitive & Immersive Gameplay

* **High Stakes, High Reward**

  * Every footstep, every block‐break, every creaking door can summon a horde if you’re not careful.
  * Build silent tunnels, craft camouflage armor, or sneak around during thunderstorms to stay alive.

* **New Stealth Strategies**

  * Coordinate your camo gear with your surroundings.
  * Duck into thick foliage or tunnels to break line‐of‐sight.
  * Use weather to your advantage—rain can mask your movements.
  * Whisper via voice chat if you need to coordinate with friends without alerting nearby mobs.

* **Dynamic World Reactions**

  * A single arrow fired in the middle of the night can echo through a cave system, summoning every nearby creeper and skeleton.
  * Silo your gunshots behind thick stone walls or muffling blocks to avoid drawing a dangerous crowd.

---

Ready for the next step? Explore our [[Installation Guide](https://github.com/Sylsatra/attract_to_sound/wiki/Installation)], dive into the [[Gameplay Mechanics](https://github.com/Sylsatra/attract_to_sound/wiki/Gameplay-Mechanics)], or fine-tune everything in the [[Configuration Guide](https://github.com/Sylsatra/attract_to_sound/wiki/Configuration)]. Enjoy the hunt—and may your footsteps stay silent!