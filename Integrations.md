# 🔗 Integrations

The **Attract to Sound** mod supports seamless integration with several popular Minecraft mods to enhance gameplay and realism. This page details how to enable, configure, and use each integration.

---

## 🗣️ Simple Voice Chat Integration

- **What it does:**
    - Allows mobs to detect and react to your real voice in-game.
    - Whispering generates a smaller sound radius than normal talking.
- **How to enable:**
    1. Download and install [Simple Voice Chat](https://modrinth.com/mod/simple-voice-chat).
    2. Place it in your `mods` folder alongside Attract to Sound.
    3. Enable and configure voice chat integration in `soundattract-common.toml`:
        ```toml
        enableVoiceChatIntegration = true
        voiceChatWhisperRange = 8
        voiceChatNormalRange = 24
        voiceChatWeight = 12
        ```
- **Gameplay Tips:**
    - Use whisper mode to avoid attracting mobs.
    - Use your voice to lure mobs into traps or away from allies.

---

## 🔫 TacZ Guns Integration

- **What it does:**
    - Gunshots and reloads from [TacZ Guns](https://www.curseforge.com/minecraft/mc-mods/tacz-guns) create powerful sound events that attract mobs from great distances.
    - Each gun and attachment can have custom loudness and muffling.
- **How to enable:**
    1. Download and install TacZ Guns.
    2. Place it in your `mods` folder.
    3. Enable and configure TacZ integration in `soundattract-common.toml`:
        ```toml
        enableTaczIntegration = true
        taczShootRange = 48
        taczShootWeight = 24
        taczReloadRange = 16
        taczReloadWeight = 8
        taczGunShootDecibels = ["tacz:ak47;158.9"]
        taczAttachmentReductions = ["tacz:suppressor;35"]
        ```
- **Gameplay Tips:**
    - Use suppressed weapons to reduce mob attraction.
    - Plan your gunfights—loud weapons can draw mobs from far away!

---

## 🏃 Parcool Animator Integration

- **What it does:**
    - Allows custom sound events to be triggered by Parcool animations.
    - Adds new ways for mobs to detect player movement and actions.
- **How to enable:**
    1. Download and install Parcool (if available).
    2. Place it in your `mods` folder.
    3. Configure Parcool animator sounds in `soundattract-common.toml`:
        ```toml
        parcoolAnimatorSounds = ["AnimatorClass;soundId;range;weight;volume;pitch"]
        ```
- **Gameplay Tips:**
    - Use Parcool moves strategically to manage sound generation and mob attraction.

---

## ⚙️ Custom Integrations
- Attract to Sound is designed to be mod-friendly. You can add support for other mods by specifying their entity, block, or sound IDs in the config.
- For advanced integration, see [Modded Content](./Modded-Content) and [Advanced Customization](./Advanced-Customization).

---

For troubleshooting or more advanced integration help, visit the [FAQ](./FAQ) or open an issue on the mod’s project page.
