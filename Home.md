<html><head></head><body><h1>🎧 Sound Attract Mod – Build &amp; Run Guide</h1>
<h2>📚 Table of Contents</h2>
<ul>
<li><strong>Cloning the Mod</strong></li>
<li><strong>Setting Up the Development Environment</strong></li>
<li><strong>Running the Mod in Development</strong></li>
<li><strong>Building the Mod</strong></li>
<li><strong>Modifying the Code &amp; Configuration</strong></li>
<li><strong>Troubleshooting</strong></li>
</ul>
<hr>
<h2>📞 Cloning the Mod</h2>
<p>First, clone the <strong>Sound Attract Mod</strong> from GitHub.</p>
<h3><strong>Mac &amp; Linux:</strong></h3>
<pre><code class="language-sh">git clone https://github.com/Sylsatra/attracted_to_sound.git
cd attracted_to_sound
</code></pre>
<h3><strong>Windows (CMD or PowerShell):</strong></h3>
<pre><code class="language-powershell">git clone https://github.com/Sylsatra/attracted_to_sound.git
cd attracted_to_sound
</code></pre>
<hr>
<h2>⚙️ Setting Up the Development Environment</h2>
<p>Before building the mod, you need to set up your development environment.</p>
<h3><strong>1️⃣ Install Java 17</strong></h3>
<p>Ensure you have <strong>Java 17</strong> installed, as Forge 1.18.2 requires it.</p>
<h3><strong>2️⃣ Generate Minecraft Forge Workspace</strong></h3>
<p>Once Java 17 is installed, navigate to your mod folder and run:</p>
<h4><strong>Mac &amp; Linux:</strong></h4>
<pre><code class="language-sh">./gradlew genEclipseRuns
</code></pre>
<h4><strong>Windows (CMD or PowerShell):</strong></h4>
<pre><code class="language-powershell">gradlew genEclipseRuns
</code></pre>
<p>This sets up <strong>Forge and dependencies</strong> for development.</p>
<hr>
<h2>🚀 Running the Mod in Development</h2>
<p>To test the mod in Minecraft without building a <code inline="">.jar</code> file:</p>
<h3><strong>Run the Mod in a Dev Environment</strong></h3>
<h4><strong>Mac &amp; Linux:</strong></h4>
<pre><code class="language-sh">./gradlew runClient
</code></pre>
<h4><strong>Windows (CMD or PowerShell):</strong></h4>
<pre><code class="language-powershell">gradlew runClient
</code></pre>
<ul>
<li>This launches <strong>Minecraft Forge with your mod installed</strong>.</li>
<li>Any code changes will <strong>take effect immediately</strong> after restarting the client.</li>
</ul>
<hr>
<h2>📦 Building the Mod</h2>
<p>When you’re ready to package your mod into a <code inline="">.jar</code> file:</p>
<h4><strong>Mac &amp; Linux:</strong></h4>
<pre><code class="language-sh">./gradlew build
</code></pre>
<h4><strong>Windows (CMD or PowerShell):</strong></h4>
<pre><code class="language-powershell">gradlew build
</code></pre>
<p>Once finished, the <code inline="">.jar</code> file will be located in:
📂 <code inline="">build/libs/attracted_to_sound-1.18.2.jar</code></p>
<hr>
<h2>🛠️ Modifying the Code &amp; Configuration</h2>

File | What It Does | Location
-- | -- | --
SoundAttractMod.java | Main mod class | src/main/java/com/example/soundattract/
SoundAttractConfig.java | Config file settings | src/main/java/com/example/soundattract/config/
SoundAttractionEvents.java | Handles entity AI registration | src/main/java/com/example/soundattract/
AttractionGoal.java | Defines entity attraction AI | src/main/java/com/example/soundattract/ai/
SoundTracker.java | Tracks recent sounds | src/main/java/com/example/soundattract/
SoundMessage.java | Handles network messages | src/main/java/com/example/soundattract/
SoundAttractNetwork.java | Manages network interactions | src/main/java/com/example/soundattract/
mods.toml | Mod metadata & dependencies | src/main/resources/META-INF/mods.toml
build.gradle | Gradle build script | Root folder (attracted_to_sound/)


<h3><strong>Editing Configuration</strong></h3>
<p>Modify <code inline="">SoundAttractConfig.java</code> to:</p>
<ul>
<li>Change <strong>sound hearing radius</strong> (<code inline="">SOUND_HEARING_RADIUS</code>).</li>
<li>Adjust <strong>sound lifetime and cooldown</strong> for better responsiveness.</li>
<li>Add <strong>new entities and sounds</strong> that trigger attraction.</li>
</ul>
<hr>
<h2>❓ Troubleshooting</h2>
<h3><strong>1️⃣ Gradle Fails to Build</strong></h3>
<h4><strong>Error: Java Version Issue</strong></h4>
<p>If Gradle fails with a <strong>Java version error</strong>, check your Java version:</p>
<pre><code class="language-sh">java -version
</code></pre>
<p>Ensure it's <strong>Java 17</strong>. If not, install it as shown earlier.</p>
<h3><strong>2️⃣ Game Crashes on Launch</strong></h3>
<p>Check your logs in:
📂 <code inline="">run/logs/latest.log</code></p>
<p>Common issues:</p>
<ul>
<li><strong>Incorrect dependency in <code inline="">mods.toml</code></strong> → Check <code inline="">versionRange</code>.</li>
<li><strong>Entities not reacting to sound?</strong> → Add them to <code inline="">ATTRACTED_ENTITIES</code> in <code inline="">SoundAttractConfig.java</code>.</li>
<li><strong>Sound event not triggering movement?</strong> → Make sure it's listed in <code inline="">SOUNDS_TO_ATTRACT</code>.</li>
</ul>
<hr>
<h2>🎯 Conclusion</h2>
<p>Now you can <strong>build, test, and modify</strong> the <strong>Sound Attract Mod</strong> with ease! 🚀🎵
If you have any issues, open an <strong>issue on GitHub</strong>.</p></body></html>