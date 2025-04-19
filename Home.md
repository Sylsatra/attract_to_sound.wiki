<hr>
<h1>🎧 Sound Attract Mod – Build &amp; Run Guide</h1>
<hr>
<h2>⚙️ Setting Up the Development Environment</h2>
<p>Before building the mod, you need to set up your development environment.</p>
<h3>1️⃣ Install Java 17</h3>
<p>Ensure you have <strong>Java 17</strong> installed, as Forge 47.3+ requires it.</p>
<h3>2️⃣ Generate Minecraft Forge Workspace</h3>
<p>Once Java 17 is installed, navigate to your mod folder and run the setup script.</p>
<hr>
<h2>🚀 Running the Mod in Development</h2>
<p>To test the mod in Minecraft without building a <code inline="">.jar</code> file, use the development environment's run configuration.</p>
<hr>
<h2>📦 Building the Mod</h2>
<p>When you're ready to package your mod into a <code inline="">.jar</code> file:</p>
<p>Once finished, the <code inline="">.jar</code> file will be located in:<br>
📂 <code inline="">build/libs/soundattract-1.1.0.jar</code> <em>(Filename may vary based on <code inline="">gradle.properties</code>)</em></p>
<hr>
<h2>🛠️ Modifying the Code &amp; Configuration</h2>
<p>The main config file is generated on first run:<br>
📂 <code inline="">config/soundattract-common.toml</code></p>
<p>You can also modify default values directly in the source code before building:</p>

File | What It Does | Location
-- | -- | --
SoundAttractMod.java | Main mod class, initialization | src/main/java/com/example/soundattract/
SoundAttractConfig.java | Defines all configuration options and defaults | src/main/java/com/example/soundattract/config/
SoundAttractionEvents.java | Event listeners (AI goals, sound tracking) | src/main/java/com/example/soundattract/
AttractionGoal.java | Core AI logic for sound attraction | src/main/java/com/example/soundattract/ai/
SoundTracker.java | Manages active/interesting sounds | src/main/java/com/example/soundattract/
SoundMessage.java / SoundAttractNetwork.java | Network synchronization for sounds | src/main/java/com/example/soundattract/
VoiceChatIntegration.java | Integration with Simple Voice Chat | src/main/java/com/example/soundattract/integration/
TaczIntegrationEvents.java | Integration with Timeless and Classics Zero (TACZ) | src/main/java/com/example/soundattract/integration/
mods.toml | Mod metadata and dependencies | src/main/resources/META-INF/
build.gradle / gradle.properties | Build script and project properties | Root folder


<hr>
<h3>⚙️ Editing Configuration (<code inline="">soundattract-common.toml</code>)</h3>
<p>This file controls how the mod behaves.</p>
<h4>[General]</h4>
<ul>
<li>
<p><code inline="">attractedEntities</code>: List of entity IDs (e.g., <code inline="">"minecraft:zombie"</code>) that react to sound.</p>
</li>
<li>
<p><code inline="">soundConfigs</code>: List of sound definitions:</p>
<ul>
<li>
<p>Format: <code inline="">"sound_event_id;range;weight"</code></p>
</li>
<li>
<p>Example: <code inline="">"minecraft:block.chest.open;10;3"</code><br>
(Chest heard up to 10 blocks, weight 3).</p>
</li>
</ul>
</li>
<li>
<p><code inline="">soundLifetimeTicks</code>: Sound duration in ticks (20 ticks = 1s).</p>
</li>
<li>
<p><code inline="">scanCooldownTicks</code>: Delay between mob sound scans.</p>
</li>
<li>
<p><code inline="">arrivalDistance</code>: How close a mob gets to a sound.</p>
</li>
<li>
<p><code inline="">mobMoveSpeed</code>: Movement speed multiplier.</p>
</li>
<li>
<p><code inline="">mobScanRadius</code>: Initial sound detection radius.</p>
</li>
</ul>
<h4>[Player Movement Sounds]</h4>
<ul>
<li>
<p><code inline="">enableSoundBasedDetection</code>: If <code inline="">true</code>, mobs react to player footsteps.</p>
</li>
<li>
<p><code inline="">enableMovementBasedDetection</code>: If <code inline="">true</code>, mobs react based on player speed.</p>
</li>
<li>
<p><code inline="">movementCheckFrequencyTicks</code>: How often player speed is checked.</p>
</li>
<li>
<p><code inline="">playerStepSounds</code>: List of sound IDs considered player steps.</p>
</li>
<li>
<p><code inline="">playerSpeedConfigs</code>: Detection logic based on speed:</p>
<ul>
<li>
<p>Format: <code inline="">"minSpeed;maxSpeed;range;weight"</code></p>
</li>
<li>
<p>Example: <code inline="">"0.0;1.5;4;1"</code> (sneaking)</p>
</li>
<li>
<p>Example: <code inline="">"4.0;6.0;16;3"</code> (sprinting)</p>
</li>
</ul>
</li>
</ul>
<blockquote>
<p><strong>Note:</strong> Speed ranges should be contiguous and ordered.</p>
</blockquote>
<h4>[Voice Chat Integration] <em>(Requires Simple Voice Chat)</em></h4>
<ul>
<li>
<p><code inline="">enableVoiceChatIntegration</code>: Enables integration.</p>
</li>
<li>
<p><code inline="">enableVoiceChatDetection</code>: Mobs react to voice chat.</p>
</li>
<li>
<p><code inline="">voiceChatWhisperRange</code>: Whisper detection range.</p>
</li>
<li>
<p><code inline="">voiceChatNormalRange</code>: Normal voice detection range.</p>
</li>
<li>
<p><code inline="">voiceChatWeight</code>: Priority of voice sound.</p>
</li>
</ul>
<h4>[TACZ Integration] <em>(Requires Timeless and Classics Zero)</em></h4>
<ul>
<li>
<p><code inline="">enableTaczIntegration</code>: Enables integration.</p>
</li>
<li>
<p><code inline="">taczReloadRange</code> / <code inline="">taczReloadWeight</code>: Sound settings for reloads.</p>
</li>
<li>
<p><code inline="">taczShootRange</code> / <code inline="">taczShootWeight</code>: Sound settings for gunshots.</p>
</li>
</ul>
<hr>
<h2>❓ Troubleshooting</h2>
<h3>1️⃣ Gradle Fails to Build</h3>
<h4>Java Version Issue</h4>
<p>Make sure you're using Java 17.</p>
<h3>2️⃣ Game Crashes on Launch</h3>
<p>Check logs: 📂 <code inline="">run/logs/latest.log</code></p>
<ul>
<li>
<p><strong>Dependency Issues</strong>: Check <code inline="">mods.toml</code> version ranges (Minecraft <code inline="">[1.20,1.21)</code>, Forge <code inline="">[47,)</code>)</p>
</li>
<li>
<p><strong>Invalid Config</strong>: Delete <code inline="">soundattract-common.toml</code> to regenerate if syntax errors are present.</p>
</li>
</ul>
<h3>3️⃣ Mobs Not Reacting?</h3>
<ul>
<li>
<p><strong>Mob Not Listed?</strong> Add it to <code inline="">attractedEntities</code>.</p>
</li>
<li>
<p><strong>Sound Not Listed?</strong> Add it to <code inline="">soundConfigs</code>.</p>
</li>
<li>
<p><strong>Range Too Small?</strong> Increase the <code inline="">range</code> or <code inline="">mobScanRadius</code>.</p>
</li>
<li>
<p><strong>Weight Too Low?</strong> Raise the <code inline="">weight</code> for the desired sound.</p>
</li>
<li>
<p><strong>Player Movement Issues?</strong></p>
<ul>
<li>
<p>Confirm <code inline="">enableSoundBasedDetection</code> and <code inline="">enableMovementBasedDetection</code> are <code inline="">true</code>.</p>
</li>
<li>
<p>Check if step sounds are in <code inline="">playerStepSounds</code>.</p>
</li>
<li>
<p>Ensure <code inline="">playerSpeedConfigs</code> cover all speed ranges.</p>
</li>
</ul>
</li>
<li>
<p><strong>Integration Issues?</strong></p>
<ul>
<li>
<p>Check that <code inline="">enableVoiceChatIntegration</code> / <code inline="">enableTaczIntegration</code> are <code inline="">true</code>.</p>
</li>
<li>
<p>Ensure <code inline="">enableVoiceChatDetection</code> is also <code inline="">true</code> (for voice).</p>
</li>
<li>
<p>Verify ranges/weights are correctly configured.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>🎯 Conclusion</h2>
<p>You’re now equipped to build, configure, and troubleshoot the <strong>Sound Attract</strong> mod. Have fun making mobs <em>hear</em> the chaos!</p>
<hr>
