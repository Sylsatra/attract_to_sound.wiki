# ➕ Adding Modded Content Support

The **Attract to Sound** mod is designed to be highly extensible and work seamlessly with other mods. You can easily add support for custom mobs, blocks, and sounds from your favorite mods or your own creations. This page shows you how!

---

## 🧟 Add Modded Mobs

To make mobs from other mods react to sound:
1. Find the **entity ID** of the mob you want to add (e.g., `alexsmobs:grizzly_bear`).
2. Add it to the `attractedEntities` list in `soundattract-common.toml`:

```toml
attractedEntities = [
  "minecraft:zombie",
  "alexsmobs:grizzly_bear",
  "yourmod:custom_mob"
]
```

---

## 🧱 Add Custom Blocks for Sound Muffling

You can add any block (vanilla or modded) to the muffling system:
1. Find the **block ID** (e.g., `quark:soul_sandstone`).
2. Add it to the relevant muffling list in the config (`customWoolBlocks`, `customSolidBlocks`, etc.):

```toml
customSolidBlocks = ["minecraft:stone", "quark:soul_sandstone"]
```

---

## 🎵 Add Custom Sound Events

To make mobs react to new or modded sound events:
1. Find the **sound event ID** (e.g., `yourmod:custom_alarm`).
2. Add it to the `nonPlayerSoundIdList` or `soundConfigs` in the config, specifying range and weight:

```toml
nonPlayerSoundIdList = ["yourmod:custom_alarm;50;15"]
```

---

## 🔫 Add Support for Modded Guns & Attachments

If you use mods that add new guns or attachments (besides TacZ Guns):
- Add the gun's sound event ID and decibel level to `taczGunShootDecibels`:

```toml
taczGunShootDecibels = ["modguns:sniper_rifle;170.0"]
```

- Add the attachment's sound event ID and reduction to `taczAttachmentReductions`:

```toml
taczAttachmentReductions = ["modguns:suppressor;40"]
```

---

## 🧩 Tips for Modpack Creators
- You can add as many custom mobs, blocks, and sounds as you want!
- Use the config comments for format guidance.
- Test your changes in-game to ensure everything works as expected.
- Share your config with your community for a tailored experience.

---

For more advanced integration (e.g., custom AI logic), see [Advanced Customization](./Advanced-Customization).
