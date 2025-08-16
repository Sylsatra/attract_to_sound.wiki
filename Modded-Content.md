# ➕ Adding Modded Content Support

The **Attract to Sound** mod is designed to be highly extensible and work seamlessly with other mods. You can easily add support for custom mobs, blocks, and sounds from your favorite mods or your own creations. This page shows you how!

---

## 🔎 Quick Links

- Configuration guide: https://github.com/Sylsatra/attract_to_sound/wiki/Configuration
- Integrations overview: https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#7-integrations
- TacZ (Forge/NeoForge): https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#71-tacz-gun-mod
- Simple Voice Chat: https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#72-simple-voice-chat-mod
- Point Blank (Fabric): https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#73-point-blank-fabric

## 🧟 Add Modded Mobs

To make mobs from other mods react to sound:

1. **Find the entity ID** of the mob you want to add (e.g., `alexsmobs:grizzly_bear` or `yourmod:custom_mob`).
2. **Add it to** the `attractedEntities` list in `soundattract-common.toml`:

```toml
   # ── Attracted Mob List ──
   attractedEntities = [
     "minecraft:zombie",
     "alexsmobs:grizzly_bear",
     "yourmod:custom_mob"
   ]
```

* Any mob in this list will now respond to configured sound events just like vanilla mobs.
* Make sure the mod is loaded, and the entity ID is spelled exactly as registered (case-sensitive).
* Need per-variant behavior (e.g., only NBT-tagged elites)? Use Mob Profiles below → see [Mob Profile Syntax](#1-mob-profile-syntax).

---

## 🦾 Define a Mob Profile (Advanced Overrides)

If you need more fine-grained control over how a specific modded mob hears or detects players, use a **Mob Profile**. A Mob Profile lets you override default sound ranges, weights, and detection ranges for a particular entity (or even only certain variants via NBT).

### 1. Mob Profile Syntax

Each entry in `specialMobProfilesRaw` is a single string with **five semicolon-separated** fields:

```
"profileName;mobId;nbtMatcher;soundOverrides;detectionOverrides"
```

1. **profileName**
   → A friendly label (e.g., `AlphaBear`, `SilentGhast`). Used for your reference only.

2. **mobId**
   → The entity’s registry name (e.g., `alexsmobs:grizzly_bear`, `scorchedguns:elite_infantry`). Use `"*"` to match any entity if you rely solely on an NBT matcher.

3. **nbtMatcher**
   → Optional JSON NBT filter (e.g., `"{IsAlpha:1b}"`). If left blank (`""`), the profile applies to every instance of `mobId`.

   * Example: `"{tier:2b,customName:'\"Boss\"'}"` to match only named or tier-2 variants.

4. **soundOverrides**
   → Comma-separated list of `"soundId:range:weight"` entries (no spaces). Mobs with this profile will only use these sound definitions instead of global defaults.

   * Example:

     ```
     "alexsmobs:bear_growl:60.0:4.0,minecraft:entity.player.hurt:80.0:5.0"
     ```

     (This Bear hears its growl at 60 blocks with weight 4.0, and player-hurt at 80 blocks weight 5.0.)

5. **detectionOverrides**
   → Comma-separated list of `"stanceName:rangeValue"` pairs. Overrides how far this mob can see a player based on stance.

   * Allowed stanceName values: `standing`, `sneaking`, `crawling`.
   * Example:

     ```
     "standing:80.0,sneaking:40.0,crawling:20.0"
     ```

### 2. Example Mob Profile Entries

```toml
# ── Special Mob Profiles ──
specialMobProfilesRaw = [
  # Example 1: An “Alpha Bear” that only hears player.hurt loudly and has extended sight
  "AlphaBear;alexsmobs:grizzly_bear;{IsAlpha:1b};
    minecraft:entity.player.hurt:80.0:5.0;
    standing:90.0,sneaking:45.0,crawling:25.0",

  # Example 2: A “Silent Ghast” variant (NBT {Silent:1b}) that ignores all default ghast sounds and only hears fireball impacts
  "SilentGhast;minecraft:ghast;{Silent:1b};
    minecraft:entity.ghast.shoot:0.0:0.0,minecraft:entity.ghast.scream:0.0:0.0,minecraft:entity.ghast.death:0.0:0.0,minecraft:entity.ghast.charge:0.0:0.0;
    standing:100.0,sneaking:50.0,crawling:30.0"
]
```

* **Profile 1 (`AlphaBear`)**

  * Applies only to `alexsmobs:grizzly_bear` entities with NBT `{IsAlpha:1b}`.
  * Ignores every other sound except `entity.player.hurt` (heard at 80-block range, weight 5.0).
  * Overrides detection to be especially sharp (90/45/25).

* **Profile 2 (`SilentGhast`)**

  * Applies to any `minecraft:ghast` where `Silent:1b` is true.
  * Explicitly sets all default ghast noises to range 0/weight 0 (i.e., Ghast remains oblivious).
  * Still “sees” players at 100/50/30 depending on stance.

**How to add your own:**

1. Copy one of the examples above into `specialMobProfilesRaw`.
2. Edit each field:

   * **profileName**: Any name you like (no spaces).
   * **mobId**: Must match the mod’s registered entity (e.g., `yourmod:custom_creature`).
   * **nbtMatcher**: Leave `""` if you want all variants; otherwise include valid NBT JSON.
   * **soundOverrides**: Fill with exactly the sounds and ranges you want for that mob.
   * **detectionOverrides**: Adjust sight ranges for each stance.

---

## 🧱 Add Custom Blocks for Sound Muffling

To include modded blocks in the muffling system:

1. **Find the block ID** (e.g., `quark:soul_sandstone`, `thermal:silver_block`).
2. **Add it to the appropriate muffling list** in `soundattract-common.toml`:

   ```toml
   # ── Muffling Blocks ──
   customSolidBlocks = [
     "minecraft:stone",
     "quark:soul_sandstone",
     "thermal:silver_block"
   ]

   customWoolBlocks = [
     "minecraft:wool",
     "yourmod:insulated_wool"
   ]

   customThinBlocks = [ "modfurnaces:iron_grate" ]
   customNonSolidBlocks = [ "quark:thin_brick_slab" ]
   customLiquidBlocks = [ "biomesoplenty:maple_sap" ]
   customAirBlocks = [ "invisiblebars:air_barrier" ]
   ```

* **customSolidBlocks**: Treat these as heavy mufflers (stone, metal).
* **customWoolBlocks**: Treat as moderate mufflers (wool, carpet).
* **customThinBlocks**: Treat as light mufflers (fences, grates).
* **customNonSolidBlocks**: Doors, trapdoors, gates, etc.
* **customLiquidBlocks**: Water, lava, or any modded liquid.
* **customAirBlocks**: Rare; for invisible or barrier-type blocks that still muffle slightly.

---

## 🎵 Add Custom Sound Events

To make mobs react to new or modded sound events:

1. **Find the sound event ID** in the mod’s `sounds.json` (e.g., `yourmod:custom_alarm`, `immersivepetroleum:engine_start`).
2. **Add it to** `soundIdWhitelist` (so the system recognizes the ID) **and** to `rawSoundDefaults` (to set its range/weight). For example:

   ```toml
   # ── Custom Sound Whitelist ──
   soundIdWhitelist = [
     "minecraft:block.lever.click",
     "yourmod:custom_alarm",
     "immersivepetroleum:engine_start"
   ]

   rawSoundDefaults = [
     "yourmod:custom_alarm:50.0:15.0",        # 50-block range, weight 15.0
     "immersivepetroleum:engine_start:30.0:8.0"
   ]
   ```

* **nonPlayerSoundIdList** is an alias for `rawSoundDefaults` if you want a single, comma-separated list:

  ```toml
  nonPlayerSoundIdList = [
    "yourmod:custom_alarm;50;15",
    "immersivepetroleum:engine_start;30;8"
  ]
  ```

---

## 🔫 Add Support for Modded Guns & Attachments

If you use any gun mod other than TacZ (e.g., Scorched Guns, Musket Mod, MrCrayfish’s Gun Mod):

1. **Find the firing sound event** (e.g., `scorchedguns:weapon.pistol.fire`, `musketmod:musket_fire`, `gunmod:rifle_fire`).

2. **Add it to** `soundIdWhitelist` **and** `rawSoundDefaults`:

   ```toml
   # ── Scorched Guns Example ──
   soundIdWhitelist = [
     "scorchedguns:weapon.pistol.fire",
     "scorchedguns:weapon.pistol.reload"
   ]

   rawSoundDefaults = [
     "scorchedguns:weapon.pistol.fire:40.0:10.0",
     "scorchedguns:weapon.pistol.reload:15.0:5.0"
   ]
   ```

3. **If the mod has attachments** (e.g., a suppressor), add them to the attachment list so Attract to Sound can apply a decibel reduction:

   * Platform-specific note:
     * **TacZ (Forge/NeoForge):** Uses TacZ-specific keys for decibel and muzzle-flash reductions. See Configuration → https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#71-tacz-gun-mod
     * **Point Blank (Fabric):** Uses Fabric-specific keys for attachment sound and muzzle-flash reductions. See Configuration → https://github.com/Sylsatra/attract_to_sound/wiki/Configuration#73-point-blank-fabric
     * **Generic gun mods (e.g., Scorched Guns, Musket Mod, MrCrayfish):** They do not use TacZ/Point Blank attachment keys. Instead, simulate suppression by adding separate sound IDs (if the mod provides them) or by lowering weights/ranges in `rawSoundDefaults`.

   Example (generic mod with a separate suppressed sound event):

   ```toml
   soundIdWhitelist = [
     "scorchedguns:weapon.pistol.fire",
     "scorchedguns:weapon.pistol.fire_suppressed"
   ]

   rawSoundDefaults = [
     "scorchedguns:weapon.pistol.fire:40.0:10.0",
     "scorchedguns:weapon.pistol.fire_suppressed:28.0:5.0"
   ]
   ```

   If the mod does not expose a separate suppressed sound, choose conservative values for the main fire sound or use a per-mob profile to reduce sensitivity.

* **For Musket Mod:**

  ```toml
  soundIdWhitelist = [
    "musketmod:musket_fire",
    "musketmod:musket_reload"
  ]

  rawSoundDefaults = [
    "musketmod:musket_fire:50.0:18.0",
    "musketmod:musket_reload:20.0:5.0"
  ]
  ```

* **For MrCrayfish’s Gun Mod:**

  ```toml
  soundIdWhitelist = [
    "gunmod:handgun_fire",
    "gunmod:handgun_reload",
    "gunmod:rifle_fire",
    "gunmod:rifle_reload"
  ]

  rawSoundDefaults = [
    "gunmod:handgun_fire:35.0:12.0",
    "gunmod:handgun_reload:12.0:4.0",
    "gunmod:rifle_fire:60.0:22.0",
    "gunmod:rifle_reload:18.0:6.0"
  ]
  ```

---

## 🧩 Tips for Modpack Creators

* **Bulk-add custom mobs** by listing all `modid:entity_name` IDs under `attractedEntities`.
* **Define Mob Profiles** for any “elite” variants (e.g., only certain NBT tags) to tweak how they hear or see the player.
* **Share your configuration** so players get the intended experience out of the box—include a `README` snippet to help them fine-tune.
* **Test in-game** after each change:

  * Summon the mob (`/summon yourmod:custom_mob`) and verify it hears default sounds (e.g., break a block).
  * Use `/playsound yourmod:custom_sound @p` to ensure the sound ID works and attracts nearby mobs.

---

*For more advanced integration (e.g., tying into other mods’ AI hooks), see [[Integrations](https://github.com/Sylsatra/attract_to_sound/wiki/Integrations)]. For detailed configuration options, refer to the [[Configuration Guide](https://github.com/Sylsatra/attract_to_sound/wiki/Configuration)]*

