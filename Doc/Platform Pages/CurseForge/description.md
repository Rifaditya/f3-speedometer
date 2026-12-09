<p align="center">
    <img src="https://img.shields.io/badge/Platform-Fabric-blue?style=for-the-badge&amp;logo=fabric" alt="Fabric">
    <img src="https://img.shields.io/badge/Minecraft-1.20.1_--_26.x-brightgreen?style=for-the-badge" alt="Minecraft 1.20.1 - 26.x">
    <img src="https://img.shields.io/badge/Language-Java_17+-orange?style=for-the-badge&amp;logo=java" alt="Java 17+">
    <img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License">
</p>
<h2>⚡ Speedometer</h2>
<blockquote><p><strong>Player Speed but blocks per second.</strong></p></blockquote>
<p><strong>Active Version Policy:</strong> I build <strong>1 JAR for 1 Version</strong>. Each release is built specifically for a single Minecraft version anchor. Please make sure you download the matching JAR file for your game version.</p>
<p>Every Minecraft player knows the frustration: you press F3, look for your speed, and vanilla gives you <code>0.215 blocks/tick</code>. A raw physics calculation unit that means nothing during normal gameplay. Is that fast? Is that slow? How fast are you actually flying with Elytra or riding a horse?</p>
<p><strong>Speedometer</strong> fixes this foundation. It converts your movement into real-world readable <strong>blocks per second (b/s)</strong>. Powered directly by vanilla's 20 TPS physics engine, it updates dynamically, breaks down horizontal vs vertical velocity, works on mounts and vehicles, and seamlessly consolidates with vanilla's <code>player_speed</code> on modern Minecraft versions.</p>
<p>Part of the <strong>Vanilla Outsider Collection</strong> — mods that refine the vanilla experience with modern standards.</p>
<hr>
<h2>🎬 Showcase Video</h2>
<p><iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/Y1DDyWD-5es" title="Speedometer Showcase" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe></p>
<p><em>Click the player above to watch the mod showcase in action!</em></p>
<hr>
<h2>✨ Features</h2>
<h3>⚡ Native F3 Debug Integration</h3>
<p>Speedometer integrates seamlessly into Minecraft's debug display:</p>
<ul>
  <li><strong>Modern Versions (1.21.11, 26.x+)</strong>: Registers a dedicated <code>speedometer</code> entry directly inside Minecraft's native <code>DebugScreenEntries</code> system (<code>F3 + F6</code>).</li>
  <li><strong>Legacy Versions (1.20.1, 1.21.1)</strong>: Hooks directly into the F3 debug screen overlay, appearing immediately when you open F3.</li>
</ul>
<h3>🛠️ Smart Display Layouts &amp; Consolidation (F3 + F6)</h3>
<p>On versions with Minecraft's debug options menu (<code>F3 + F6</code>), choose your preferred display layout:</p>
<ol>
  <li><strong>Speedometer Only</strong> <em>(Default)</em>:</li>
</ol>
<p><code>Speed: 58.79 b/s (H: 58.62, V: 4.47)</code></p>
<ol>
  <li><strong>Both Enabled (Smart Consolidation)</strong>:</li>
</ol>
<p><code>Speed: 2.049 blocks/tick, 40.97 b/s (H: 37.46, V: 16.60)</code></p>
<ol>
  <li><strong>Vanilla Player Speed Only</strong>:</li>
</ol>
<p><code>Speed: 0.215 blocks/tick</code></p>
<blockquote><p><strong>Smart Consolidation</strong>: When both vanilla's <code>player_speed</code> and <code>speedometer</code> are enabled in F3 options, they automatically merge into a single clean line to save HUD space.</p></blockquote>
<p><strong>Speedometer Only (Standalone):</strong></p>
<p align="center">
  <img src="https://raw.githubusercontent.com/Rifaditya/f3-speedometer/main/Doc/Assets/screenshot_speedometer_only.png" alt="Speedometer Only" width="100%">
</p>
<p><strong>Both Enabled (Consolidated):</strong></p>
<p align="center">
  <img src="https://raw.githubusercontent.com/Rifaditya/f3-speedometer/main/Doc/Assets/screenshot_combined.png" alt="Both Speedometer and Player Speed Enabled" width="100%">
</p>
<h3>📌 ALWAYS_ON HUD Pinning</h3>
<p>Want to track your speed without keeping the entire F3 debug wall open? On supported modern versions, toggle <code>speedometer</code> to <strong><code>Always</code></strong> in the <code>F3 + F6</code> menu to keep a minimal speedometer pinned to your screen at all times.</p>
<h3>📐 Dynamic Scaling &amp; Jitter-Free Physics</h3>
<p>Unlike static formatted debug text, Speedometer uses dynamic string sizing that expands and shrinks flawlessly as your velocity changes. By sampling vanilla's pre-calculated velocity vector once per tick and multiplying by 20 TPS, it provides smooth, jitter-free output with <strong>zero performance overhead</strong>.</p>
<h3>↔️ Horizontal (H) &amp; Vertical (V) Breakdown</h3>
<p>Get instant insight into your movement dynamics:</p>
<ul>
  <li><strong>Total Speed</strong>: Complete 3D velocity vector magnitude.</li>
  <li><strong>H (Horizontal)</strong>: Ground, sprinting, and lateral movement speed.</li>
  <li><strong>V (Vertical)</strong>: Jump height velocity, falling speed, and Elytra pitch rate.</li>
</ul>
<h3>🚗 Vehicle &amp; Mount Tracking</h3>
<p>Speedometer automatically detects when you are riding a horse, minecart, boat, pig, or strider, tracking the vehicle's actual movement velocity instead of player entity position.</p>
<hr>
<h2>📦 Installation &amp; Environment</h2>
<h3>⚛️ Environment Support</h3>
<ul>
  <li>[x] <strong>Client-side only</strong>: All functionality runs purely on the client and is fully compatible with vanilla and modded servers.</li>
  <li>[x] Works in singleplayer</li>
  <li>[x] Works in multiplayer (you see your own speed)</li>
  <li>[ ] <strong>Server-side only</strong></li>
  <li>[ ] <strong>Client and server</strong></li>
</ul>
<h3>📋 Dependencies</h3>
<ul>
  <li><strong>Fabric Loader</strong></li>
  <li><strong>Fabric API</strong></li>
  <li><strong>Dasik Library</strong></li>
</ul>
<h3>📥 Install Instructions</h3>
<ol>
  <li>Install <strong><a href="https://fabricmc.net/use/installer/">Fabric Loader</a></strong>.</li>
  <li>Install <strong><a href="https://www.curseforge.com/minecraft/mc-mods/fabric-api">Fabric API</a></strong> and <strong><a href="https://www.curseforge.com/minecraft/mc-mods/dasik-libary">Dasik Library</a></strong>.</li>
  <li>Download the matching <strong>Speedometer</strong> JAR for your Minecraft version.</li>
  <li>Place the JAR in your <code>.minecraft/mods</code> folder.</li>
  <li>Launch Minecraft — press <code>F3</code> (or <code>F3 + F6</code> to configure layouts on modern versions).</li>
</ol>
<hr>
<h2>🔗 Compatibility</h2>
<table>
  <thead>
    <tr>
      <th>Feature</th>
      <th>Support</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Singleplayer</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Multiplayer (LAN/Dedicated Server)</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Vanilla Servers</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Dedicated Server Required</td>
      <td>❌ (Client-side mod)</td>
    </tr>
  </tbody>
</table>
<h3>🎮 Version Compatibility</h3>
<table>
  <thead>
    <tr>
      <th>Minecraft Version</th>
      <th>Architecture Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>MC 1.20.1</td>
      <td>✅ Supported (Legacy Immortal Anchor)</td>
    </tr>
    <tr>
      <td>MC 1.21.1</td>
      <td>✅ Supported (Tricky Trials Early Anchor)</td>
    </tr>
    <tr>
      <td>MC 1.21.11</td>
      <td>✅ Supported (Winter Drop Transitional Anchor)</td>
    </tr>
    <tr>
      <td>MC 26.2, 26.3+</td>
      <td>✅ Supported (Modern Sovereign Anchors)</td>
    </tr>
  </tbody>
</table>
<hr>
<h2>📖 Official Wiki &amp; Documentation</h2>
<p>Detailed mechanics, vector calculation breakdowns, and multi-version architecture guides are available on the official documentation portal:</p>
<ul>
  <li><strong><a href="https://dasik-mc-studio.pages.dev/vo-speedometer/">Speedometer Official Wiki</a></strong></li>
</ul>
<hr>
<h2>❤ Support</h2>
<p>If you enjoy <strong>Speedometer</strong> and the <strong>Vanilla Outsider</strong> philosophy, consider fueling the next update with a coffee!</p>
<p><a href="https://ko-fi.com/dasikigaijin/tip"><img src="https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&amp;logo=ko-fi&amp;logoColor=white" alt="Ko-fi"></a> <a href="https://sociabuzz.com/dasikigaijin/tribe"><img src="https://img.shields.io/badge/SocioBuzz-Local_Support-7BB32E?style=for-the-badge" alt="SocioBuzz"></a> <a href="https://saweria.co/DasikIgaijinn"><img src="https://img.shields.io/badge/Saweria-Local_Support-FFA500?style=for-the-badge" alt="Saweria"></a></p>
<blockquote><p><strong>Indonesian Users:</strong> SocioBuzz and Saweria support local payment methods (GoPay, OVO, Dana, QRIS, etc.) if you want to support me without using PayPal/Ko-fi!</p></blockquote>
<hr>
<h2>👤 Credits</h2>
<table>
  <thead>
    <tr>
      <th>Role</th>
      <th>Author</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Creator</strong></td>
      <td>Dasik (Rifaditya)</td>
    </tr>
    <tr>
      <td><strong>Collection</strong></td>
      <td>Vanilla Outsider</td>
    </tr>
    <tr>
      <td><strong>License</strong></td>
      <td><a href="https://rifaditya.github.io/DSRL/">Dasik Source-on-Request License (DSRL v1.0)</a></td>
    </tr>
  </tbody>
</table>
<hr>
<blockquote><p>This mod is part of the <strong>Vanilla Outsider</strong> collection. You are free to use it in modpacks, videos, and servers. <strong>Modpack Permissions:</strong> You are free to include this mod in modpacks, <strong>provided the modpack is hosted on the same platform</strong> (e.g. Modrinth). <strong>Cross-platform distribution is not permitted.</strong> If you download this mod from Modrinth, your modpack must also be published on Modrinth.</p></blockquote>