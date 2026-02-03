Welcome to the hra_miku_robot wiki!
<h2 data-start="187" data-end="229">ROBOT_OS v5.0 — Human Robot Artem (HRA)</h2>
<p data-start="231" data-end="491"><strong data-start="231" data-end="258">Human Robot Artem (HRA)</strong> is an advanced operating system for a humanoid robot powered by <strong data-start="323" data-end="345">NVIDIA Jetson Nano</strong>.<br data-start="346" data-end="349">
It unifies real-time balance control, computer vision, local AI cognition, and multilingual voice interaction into a single robotic framework.</p>
<hr data-start="493" data-end="496">
<h2 data-start="498" data-end="516">🌟 Key Features</h2>
<h3 data-start="518" data-end="539">🧠 Neural Brain</h3>
<ul data-start="540" data-end="653">
<li data-start="540" data-end="583">
<p data-start="542" data-end="583">Local LLM powered by <strong data-start="563" data-end="581">Ollama (Phi-3)</strong></p>
</li>
<li data-start="584" data-end="622">
<p data-start="586" data-end="622">Context-aware intelligent dialogue</p>
</li>
<li data-start="623" data-end="653">
<p data-start="625" data-end="653">Fully offline AI reasoning</p>
</li>
</ul>
<h3 data-start="655" data-end="680">⚖️ Active Stability</h3>
<ul data-start="681" data-end="794">
<li data-start="681" data-end="715">
<p data-start="683" data-end="715">Real-time <strong data-start="693" data-end="713">PID control loop</strong></p>
</li>
<li data-start="716" data-end="757">
<p data-start="718" data-end="757">IMU-based balancing using <strong data-start="744" data-end="755">MPU6050</strong></p>
</li>
<li data-start="758" data-end="794">
<p data-start="760" data-end="794">Control of 4 servos (hips &amp; knees)</p>
</li>
</ul>
<h3 data-start="796" data-end="822">👁️ RealSense Vision</h3>
<ul data-start="823" data-end="928">
<li data-start="823" data-end="851">
<p data-start="825" data-end="851"><strong data-start="825" data-end="849">Intel RealSense D435</strong></p>
</li>
<li data-start="852" data-end="889">
<p data-start="854" data-end="889">High-speed RGB + depth processing</p>
</li>
<li data-start="890" data-end="928">
<p data-start="892" data-end="928">Vision pipeline optimized for Jetson</p>
</li>
</ul>
<h3 data-start="930" data-end="959">🗣️ Polyglot Miku Voice</h3>
<ul data-start="960" data-end="1089">
<li data-start="960" data-end="1011">
<p data-start="962" data-end="1011">Automatic language detection (<strong data-start="992" data-end="1008">RU / EN / JA</strong>)</p>
</li>
<li data-start="1012" data-end="1060">
<p data-start="1014" data-end="1060">Voice synthesis via <strong data-start="1034" data-end="1058">Hatsune Miku TTS API</strong></p>
</li>
<li data-start="1061" data-end="1089">
<p data-start="1063" data-end="1089">Dynamic language switching</p>
</li>
</ul>
<h3 data-start="1091" data-end="1117">👂 Coqui STT Hearing</h3>
<ul data-start="1118" data-end="1195">
<li data-start="1118" data-end="1153">
<p data-start="1120" data-end="1153">Local speech-to-text processing</p>
</li>
<li data-start="1154" data-end="1195">
<p data-start="1156" data-end="1195">Low-latency voice command recognition</p>
</li>
</ul>
<h3 data-start="1197" data-end="1220">🔒 Secure Control</h3>
<ul data-start="1221" data-end="1315">
<li data-start="1221" data-end="1253">
<p data-start="1223" data-end="1253">Encrypted TCP control server</p>
</li>
<li data-start="1254" data-end="1289">
<p data-start="1256" data-end="1289"><strong data-start="1256" data-end="1276">Fernet (AES-128)</strong> encryption</p>
</li>
<li data-start="1290" data-end="1315">
<p data-start="1292" data-end="1315">Secure remote operation</p>
</li>
</ul>
<h3 data-start="1317" data-end="1340">🛡️ Reflex System</h3>
<ul data-start="1341" data-end="1435">
<li data-start="1341" data-end="1369">
<p data-start="1343" data-end="1369">GPIO-based touch sensors</p>
</li>
<li data-start="1370" data-end="1406">
<p data-start="1372" data-end="1406">Immediate “pain” / impact reflex</p>
</li>
<li data-start="1407" data-end="1435">
<p data-start="1409" data-end="1435">Highest execution priority</p>
</li>
</ul>
<hr data-start="1437" data-end="1440">
<h2 data-start="1442" data-end="1467">🏗 System Architecture</h2>
<p data-start="1469" data-end="1601">ROBOT_OS uses a <strong data-start="1485" data-end="1516">multi-threaded architecture</strong> to ensure critical processes (like balance) are never blocked by heavy AI workloads.</p>
<h3 data-start="1603" data-end="1626">🔄 Threads Overview</h3>
<ul data-start="1628" data-end="1920">
<li data-start="1628" data-end="1725">
<p data-start="1630" data-end="1658"><strong data-start="1630" data-end="1656">Physics Thread (50 Hz)</strong></p>
<ul data-start="1661" data-end="1725">
<li data-start="1661" data-end="1676">
<p data-start="1663" data-end="1676">IMU polling</p>
</li>
<li data-start="1679" data-end="1705">
<p data-start="1681" data-end="1705">PID balance correction</p>
</li>
<li data-start="1708" data-end="1725">
<p data-start="1710" data-end="1725">Servo control</p>
</li>
</ul>
</li>
<li data-start="1727" data-end="1809">
<p data-start="1729" data-end="1745"><strong data-start="1729" data-end="1743">TCP Thread</strong></p>
<ul data-start="1748" data-end="1809">
<li data-start="1748" data-end="1778">
<p data-start="1750" data-end="1778">Encrypted command listener</p>
</li>
<li data-start="1781" data-end="1809">
<p data-start="1783" data-end="1809">Remote control interface</p>
</li>
</ul>
</li>
<li data-start="1811" data-end="1920">
<p data-start="1813" data-end="1828"><strong data-start="1813" data-end="1826">Main Loop</strong></p>
<ul data-start="1831" data-end="1920">
<li data-start="1831" data-end="1850">
<p data-start="1833" data-end="1850">Vision pipeline</p>
</li>
<li data-start="1853" data-end="1875">
<p data-start="1855" data-end="1875">Speech recognition</p>
</li>
<li data-start="1878" data-end="1898">
<p data-start="1880" data-end="1898">Ollama reasoning</p>
</li>
<li data-start="1901" data-end="1920">
<p data-start="1903" data-end="1920">Voice synthesis</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1922" data-end="1925">
<h2 data-start="1927" data-end="1945">🔌 Hardware Map</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Component | Interface | Description
-- | -- | --
MPU6050 | I2C (SDA1 / SCL1) | Gyro + accelerometer (balance)
Left Hip Servo | Pin 24 | Hip joint
Right Hip Servo | Pin 32 | Hip joint
Left Knee Servo | Pin 26 | Knee joint
Right Knee Servo | Pin 33 | Knee joint
Touch Sensor | Pin 7 | Pain / impact reflex
Camera | USB 3.0 | Intel RealSense D435

</div></div>
<hr data-start="3097" data-end="3100">
<h2 data-start="3102" data-end="3115">📜 License</h2>
<p data-start="3117" data-end="3202">This project is licensed under the <strong data-start="3152" data-end="3167">MIT License</strong> — free to use, modify, and expand.</p>
<hr data-start="3204" data-end="3207">
<h3 data-start="3209" data-end="3230">👨‍💻 Developer</h3>
<p data-start="3231" data-end="3254"><strong data-start="3231" data-end="3254">Artem — HRA Project</strong></p>
<h3 data-start="3256" data-end="3279">🚧 Project Status</h3>
<p data-start="3280" data-end="3309"><strong data-start="3280" data-end="3309">Active Development — v5.0</strong></p>
<hr data-start="3311" data-end="3314">
<h3 data-start="3316" data-end="3345">💡 Possible Next Upgrades</h3>
<ul data-start="3346" data-end="3501">
<li data-start="3346" data-end="3382">
<p data-start="3348" data-end="3382">📊 Architecture diagrams (Mermaid)</p>
</li>
<li data-start="3383" data-end="3415">
<p data-start="3385" data-end="3415">🎥 Balance &amp; walking demo GIFs</p>
</li>
<li data-start="3416" data-end="3442">
<p data-start="3418" data-end="3442">🧩 Modular plugin system</p>
</li>
<li data-start="3443" data-end="3472">
<p data-start="3445" data-end="3472">🧠 Long-term memory for LLM</p>
</li>
<li data-start="3473" data-end="3501">
<p data-start="3475" data-end="3501">🤖 ROS2 integration bridge</p></li></ul>