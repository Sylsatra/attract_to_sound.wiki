# ❓ Frequently Asked Questions (FAQ)

Find answers to the most common questions about **Attract to Sound**. For more help, visit the project issue tracker or join the community!

---

### **Q: Does this mod work with mobs from other mods?**
**A:** Yes! Add their entity IDs to the `attractedEntities` list in the config file (`soundattract-common.toml`).

---

### **Q: Can I disable specific features like voice chat detection or camouflage?**
**A:** Absolutely. Almost every feature can be toggled on/off or heavily configured in the `soundattract-common.toml` file.

---

### **Q: Is Attract to Sound compatible with multiplayer servers?**
**A:** Yes, the mod is designed to work on both client-side (singleplayer) and server-side (multiplayer). The config is typically server-authoritative.

---

### **Q: Can I include Attract to Sound in my Minecraft modpack?**
**A:** Yes, you are welcome to include this mod in your modpacks.

---

### **Q: Does the mod impact performance (TPS)?**
**A:** The mod is designed to be performant, with configurable scan rates that adjust to server TPS. However, monitoring performance is always recommended, especially with many mobs and complex configurations.

---

### **Q: How do I add support for custom mobs, blocks, or sounds?**
**A:** Edit the config file to add their IDs to the appropriate lists (`attractedEntities`, `customWoolBlocks`, `nonPlayerSoundIdList`, etc.). See [Modded Content](./Modded-Content) for details.

---

### **Q: How do I reload the config without restarting Minecraft?**
**A:** Use the `/reload` command if supported, or restart Minecraft for changes to take effect. Some server environments may support live config reloads.

---

### **Q: My changes aren't working!**
**A:** Make sure Minecraft is closed when editing the config. Double-check for typos or formatting errors. Refer to the comments in the config file for guidance.

---

### **Q: Where can I report bugs or suggest features?**
**A:** Use the issue tracker on [CurseForge](https://github.com/Sylsatra/attract_to_sound/issues) or [Modrinth](https://github.com/Sylsatra/attract_to_sound/issues).

---

For more advanced questions, see the [Configuration Guide](./Configuration) and [Advanced Customization](./Advanced-Customization).
