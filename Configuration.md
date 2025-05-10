# ⚙️ Configuration Guide

The **Attract to Sound** mod is highly configurable, allowing you to tailor mob AI, sound detection, muffling, camouflage, integrations, and more to your preferences. This guide explains the configuration file structure and key options, with tips for both beginners and advanced users.

---

## 📄 Where to Find the Config File

- The main config file is: `config/soundattract-common.toml`
- Open this file in a text editor (while Minecraft is closed) to make changes.
- Each option is documented with comments in the file for easy reference.

---

## 🗂️ Configuration Sections

### 1. General AI Settings
- `debugLogging`: Enable detailed logs for troubleshooting.
- `soundLifetimeTicks`: How long (in ticks) a sound remains interesting (20 ticks = 1 second).
- `scanCooldownTicks`: How often (in ticks) mobs scan for new sounds (scales with TPS).
- `minTpsForScanCooldown` / `maxTpsForScanCooldown`: TPS bounds for scan cooldown scaling.
- `arrivalDistance`: Distance (in blocks) at which a mob is considered to have reached the sound.
- `mobMoveSpeed`: Speed modifier for mobs moving toward a sound.
- `soundSwitchRatio`: How easily mobs switch between sound targets.

### 2. Mob & Grouping Settings
- `attractedEntities`: List of mobs that will be attracted to sounds (e.g., `["minecraft:zombie", "modid:custom_mob"]`).
- `edgeMobSmartBehavior`: Experimental feature for smarter mob group edge detection.
- `groupDistance`, `maxLeaders`, `maxGroupSize`, `leaderSpacingMultiplier`: Control group AI and leader behavior.

### 3. Mob Group AI: Roles & Smart Edge Behavior

The Attract to Sound mod implements a group AI system where mobs coordinate to investigate sounds. The system is designed to mimic realistic group hunting and scouting behaviors.

#### **Roles in a Mob Group**

- **Leader**
  - The leader is the central decision-maker in a group, usually the first mob to detect a sound.
  - Only the leader actively scans for and chooses which sound to pursue using the AttractionGoal.
  - The leader’s position is tracked; if the leader dies or is lost, a new leader is elected from the group.
  - The leader can receive “relayed” sound events from edge mobs (see below), allowing the group to react to sounds outside the leader’s immediate range.
  - The leader’s movement and sound pursuit are mirrored by the group.

- **Follower**
  - Followers do not seek sounds directly. Instead, they use the FollowLeaderGoal to track and follow the leader’s movements.
  - Followers maintain formation and spacing, adjusting position dynamically based on group configuration.
  - If a follower loses its leader (e.g., due to obstacles or distance), it may become an deserter.

- **Edge Mob**
  - Edge mobs are followers identified as being on the outer boundary of the group.
  - With Smart Edge AI enabled, edge mobs are responsible for:
    - Scouting for new sounds on the group’s periphery.
    - Relaying detected sound events back to the leader, even if the leader cannot hear them directly.
    - Returning to the leader if they become separated or if their relay mission ends.
    - Acting as scouts, edge mobs can temporarily break formation to investigate or “ping” new sound sources, increasing group awareness and responsiveness.
  - Edge mobs are dynamically determined based on position within the group and group structure.

- **Deserter**
  - If a mob is no longer assigned to a group (e.g., it gets too far away or the group disperses), it becomes a deserter.
  - Deserters may attempt to return to the group or act independently until reassigned.

#### **How Smart Edge AI Actually Works**

With Smart Edge AI enabled, the group’s response to sound is inspired by realistic scouting and communication:

- **Edge Mob as Scout:**  
  When a sound is detected on the group’s periphery, an edge mob is sent to investigate. This edge mob is expected to return to the leader after a short delay (the “reporting window”).

- **Delayed Relay Mechanism:**  
  - If the edge mob returns to the group/leader within the allotted time, it “reports back” and the leader will NOT lead the group to the sound source. This simulates a scout returning with information that the sound was not a threat or was not interesting.
  - If the edge mob does NOT return (e.g., it is distracted, defeated, or otherwise fails to report), the leader assumes something important or dangerous happened. The leader then decides to lead the entire group directly to the sound source to investigate or respond.

- **Leader Decision Logic:**  
  The leader only pursues relayed sound events if the scout does not return in time. This creates a dynamic where the group’s response is not immediate, but context-aware and based on the outcome of the edge mob’s scouting mission.

- **Technical Details:**  
  - This behavior is managed by a delayed relay system (`DelayedRelay` in `AttractionGoal.java`).
  - Edge mobs trigger a relay event, and a timer is started.
  - If the relay is not cancelled (i.e., the edge mob fails to report back), the leader receives the sound relay and acts.
  - If the relay is cancelled (the mob returns), the leader ignores the sound event.

---

**Summary Table (Smart Edge AI Roles)**

| Role      | What it Does                                      | What’s Unique with Smart Edge AI         |
|-----------|---------------------------------------------------|------------------------------------------|
| Leader    | Directs group, chooses where to move               | Waits for scout (edge mob) to report; only moves group to sound if scout does not return |
| Edge Mob  | Sent as scout to check out new sounds              | If returns, group stays; if not, group moves to sound (delayed relay/report system) |
| Follower  | Follows the leader, stays in formation             | No change                                |
| Deserter  | Separated from group, tries to rejoin              | No change                                |

---

### 4. Muffling & Block Settings

The mod simulates how blocks can dampen or “muffle” sound, affecting how far and how strongly mobs can detect noises. This is useful for stealth gameplay and building defensive structures.

#### **How Muffling Works**

- When a sound is produced, the mod traces a line (raycast) from the sound source to each mob within range.
- At each step along this line, it checks for muffling blocks (like wool, solid blocks, or any custom blocks you specify).
- Each muffling block reduces the sound’s range and weight (intensity) based on its type and your configuration.
- If enough muffling is present, the sound may be completely blocked before reaching the mob.

#### **Parameters Explained**

- `mufflingAreaRadius`:
  Controls how many blocks around the direct line between sound and mob are checked for muffling.
  - `0` = check only the direct path (1x1x1 block at each step).
  - `1` = check a 3x3x3 area at every step (the block on the line and all blocks within 1 block in every direction).
  - Higher values = check larger cubes, making muffling more effective but using more resources.
  
  Increasing `mufflingAreaRadius` makes the muffling scan more “forgiving” and realistic, since it will detect muffling blocks that are near—but not exactly on—the direct path between sound and mob. This is especially useful for thick walls, floors, or when sound might “leak” around corners.

  *Performance note*: Higher values will increase CPU usage, since more blocks are checked at every step of the ray.

- `woolMufflingEnabled`, `solidMufflingEnabled`, etc.:
  Enable or disable muffling for specific block types (wool, solid, custom, etc.).

- `customWoolBlocks`, `customSolidBlocks`, etc.:
  Specify additional block IDs to be treated as muffling blocks (e.g., modded blocks).

- `woolBlockRangeReduction`, `woolBlockWeightReduction`, etc.:
  Set how much each block type reduces the detection range and sound intensity. Higher values mean stronger muffling.

#### **Muffling Scan Logic**

- For every sound event, the mod “raycasts” from the sound source to each mob.
- At each step along the ray, it checks a small area (defined by `mufflingAreaRadius`) for muffling blocks.
- Each detected muffling block applies its reduction to the sound’s range and weight.
- If the sound’s range or weight drops to zero before reaching the mob, the mob will not detect the sound.

#### **Tips**

- Use more muffling blocks in walls or floors to reduce mob detection.
- Increasing `mufflingAreaRadius` makes muffling more effective but may slightly impact performance on large servers.
- You can add modded blocks to the muffling lists for custom stealth setups.

### 5. Detection & Camouflage

#### How Detection Range is Calculated

- The detection range for mobs to spot a player is dynamically calculated based on:
  - The player’s stance: **standing**, **sneaking**, or **crawling**.
  - The player’s camouflage: matching armor and nearby blocks.
  - Additional config options (see below) can further influence detection, such as lighting, movement, and distance scaling.

- For each stance, there are two configuration values:
  - **Base detection range** (e.g., `standingDetectionRange`, `sneakDetectionRange`, `crawlDetectionRange`)
  - **Camouflaged detection range** (e.g., `standingDetectionRangeCamouflage`, `sneakDetectionRangeCamouflage`, `crawlDetectionRangeCamouflage`)

- The actual detection range is smoothly interpolated between these two values based on how well the player matches a camouflage set (armor and blocks).

#### Camouflage System (How It Really Works)

- **Camouflage Sets:**  
  Defined in `camouflageSets` as:  
  `color;helmet;chestplate;leggings;boots[;block1;block2;...]`  
  - `color` is a hex color for dyed leather or a custom identifier.
  - The four armor pieces are specified by item ID.
  - Any number of block IDs can be listed after the armor pieces.

- For camouflage to apply, the player must:
  - Wear all four armor pieces that match a set (by item ID and color).
  - Optionally, be adjacent to one or more matching blocks from the set (up to 6 directions: above, below, north, south, east, west).

- **Partial Camouflage:**  
  - If `camouflagePartialMatching` is enabled, partial benefits are granted for each matching armor piece and adjacent block.
  - The more matches, the closer the detection range gets to the camouflaged value.
  - The weights for armor and block matches are set with `camouflageArmorPieceWeight` and `camouflageBlockMatchWeight`.

- **Standing/Sneaking/Crawling:**  
  - Each stance has its own base and camouflaged detection range.
  - Crawling gives the highest stealth bonus when combined with matching blocks.
  - Detection range is calculated using quadratic scaling for block matches (more matching blocks = much stronger effect).

- **Advanced Options:**
  - `camouflageColorSimilarityWeight` and `camouflageColorSimilarityThreshold` allow for color-based matching (e.g., similar shades of green).
  - `camouflageDistanceScaling` and related options can reduce camouflage effectiveness at a distance.
  - Movement penalties (`camouflageMovementPenalty`, `camouflageSprintingPenalty`, `camouflageWalkingPenalty`) can increase detection range if the player is moving.

#### Example

- If a player is sneaking, wearing a full green wool armor set, and is next to four green wool blocks, their detection range will be minimized.
- If only the armor matches, or only one block matches, their detection range will be higher (but still lower than the base value if partial matching is enabled).

#### Parameters

- `baseDetectionRange`, `sneakDetectionRange`, `crawlDetectionRange`, `standingDetectionRange`:  
  Default detection ranges for each stance.
- `sneakDetectionRangeCamouflage`, `crawlDetectionRangeCamouflage`, `standingDetectionRangeCamouflage`:  
  Minimum detection ranges when fully camouflaged.
- `camouflageSets`:  
  List of valid camouflage combinations (armor + optional blocks).
- `camouflagePartialMatching`:  
  Enables partial camouflage effects.
- `camouflageArmorPieceWeight`, `camouflageBlockMatchWeight`:  
  Set the relative importance of armor and blocks in the camouflage calculation.
- `camouflageColorSimilarityWeight`, `camouflageColorSimilarityThreshold`:  
  Allow for color-based camouflage matching.
- `camouflageDistanceScaling`, `camouflageDistanceMax`, `camouflageDistanceMinEffectiveness`:  
  Adjust camouflage effectiveness based on distance.
- `camouflageMovementPenalty`, `camouflageSprintingPenalty`, `camouflageWalkingPenalty`:  
  Penalties for being detected while moving.
### 6. Integrations
- `enableVoiceChatIntegration`: Toggle Simple Voice Chat detection.
- `voiceChatWhisperRange`, `voiceChatNormalRange`, `voiceChatWeight`: Voice chat sound parameters.
- `enableTaczIntegration`: Toggle TacZ gun sound detection.
- `taczReloadRange`, `taczReloadWeight`, `taczShootRange`, `taczShootWeight`: TacZ sound parameters.
- `taczGunShootDecibels`: List of TacZ gun shoot decibel levels (`soundId;decibel`).
- `taczAttachmentReductions`: TacZ gun attachment decibel reductions (`soundId;reduction`).
- `parcoolAnimatorSounds`: Parcool animator sound configs (`AnimatorClass;soundId;range;weight;volume;pitch`).

---

## 🛠️ Advanced Customization & Quick Reference

Take your **Attract to Sound** experience to the next level! This section provides a high-level summary and quick-access tuning tips for power users, server admins, and modpack creators.

**Note:** All advanced options, performance, and compatibility tips below are already explained in detail above. Use this section as a cheat sheet or for quick reminders.

### ⚙️ Fine-Tuning AI & Sound Logic
- `soundLifetimeTicks`: How long (ticks) a sound remains active.
- `scanCooldownTicks`: How often mobs scan for sounds.
- `arrivalDistance`: How close mobs need to get to a sound source to consider it 'reached'.
- `mobMoveSpeed`: Speed multiplier for pursuing mobs.
- `soundSwitchRatio`: Controls how easily mobs change targets between competing sounds.

### 🧱 Muffling & Block Effects
- Adjust muffling strength for each block type (wool, solid, thin, liquid, etc.) using the relevant config options.
- Add or remove block IDs to customize which blocks act as mufflers.
- Experiment with different muffling radii for creative stealth builds.

### 🥷 Camouflage & Stealth Tweaks
- Create new camouflage sets with custom armor and block combinations.
- Adjust detection ranges for standing, sneaking, and crawling stances.
- Fine-tune how much camouflage reduces detection (see parameters and logic above).

### 🧩 Mod Compatibility & Extensions
- Add support for new mobs, blocks, and sounds from other mods by editing the config lists.
- Integrate with additional mods by specifying their IDs in the appropriate config fields.
- For code-level integration, see the mod’s Java classes (e.g., `SoundAttractMod.java`, `SoundAttractionEvents.java`, `ai/AttractionGoal.java`).

### 🚀 Performance Tuning
- Lower scan rates or reduce the number of attracted entities for better server TPS.
- Use sound whitelists to limit which sounds are processed.

---

## 📝 Example Config Snippets

**Add Modded Mobs:**
```toml
attractedEntities = [
  "minecraft:zombie",
  "alexsmobs:grizzly_bear",
  "yourmod:custom_mob"
]
```

**Add Custom Blocks for Muffling:**
```toml
customWoolBlocks = ["minecraft:wool", "moddedwool:blue_wool"]
```

**Add Custom Sounds:**
```toml
nonPlayerSoundIdList = ["yourmod:alarm;40;10"]
```

---

## 🆘 Troubleshooting
- If changes don't take effect, make sure Minecraft is closed before editing the config.
- Check for typos or formatting errors—refer to the comments in the config file for guidance.
- For advanced help, visit the [FAQ](./FAQ) or project issue tracker.

---

For the most up-to-date and detailed documentation, always refer to the comments in your generated `soundattract-common.toml` file.
