Welcome to the Shelly_Gen2-Gen3_MQTT_Discovery wiki!
<html>
<body>
<!--StartFragment--><h3 data-start="117" data-end="178" class="">📄 <code data-start="124" data-end="162">Home Assistant Shelly Auto-Discovery</code> — <strong data-start="165" data-end="178">Wiki Page</strong></h3>
<hr data-start="180" data-end="183" class="">
<h2 data-start="185" data-end="199" class="">🧠 Overview</h2>
<p data-start="201" data-end="495" class="">This project enables <strong data-start="222" data-end="261">automatic discovery and integration</strong> of <strong data-start="265" data-end="293">Shelly Gen2/Gen3 devices</strong> in Home Assistant via MQTT. It combines an MQTT automation and a Python script to listen for Shelly's discovery broadcasts and convert them into MQTT discovery messages that Home Assistant understands.</p>
<hr data-start="497" data-end="500" class="">
<h2 data-start="502" data-end="516" class="">📦 Features</h2>
<ul data-start="518" data-end="777">
<li data-start="518" data-end="598" class="">
<p data-start="520" data-end="598" class="">Automatically registers Shelly Gen2/Gen3 devices (e.g., 1PM, Plus, Pro series)</p>
</li>
<li data-start="599" data-end="642" class="">
<p data-start="601" data-end="642" class="">Uses native Home Assistant MQTT Discovery</p>
</li>
<li data-start="643" data-end="692" class="">
<p data-start="645" data-end="692" class="">Fully local — no cloud or Shelly cloud required</p>
</li>
<li data-start="693" data-end="727" class="">
<p data-start="695" data-end="727" class="">No YAML config needed per device</p>
</li>
<li data-start="728" data-end="777" class="">
<p data-start="730" data-end="777" class="">Fault-tolerant: ignores bad/missing data safely</p>
</li>
</ul>
<hr data-start="779" data-end="782" class="">
<h2 data-start="784" data-end="806" class="">📁 Folder Structure</h2>
<pre class="!overflow-visible" data-start="808" data-end="956"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">arduino</div><div class="sticky top-9"><div class="absolute bottom-0 right-0 flex h-9 items-center pr-2"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex select-none items-center gap-1 px-4 py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre"><span><span>📁 config/
 ├── python_scripts/
 │    └── shellies_discovery_gen2.py
 ├── automations/
 │    └── automation.yaml
 └── mqtt_test_payload.json
</span></span></code></div></div></pre>
<hr data-start="958" data-end="961" class="">
<h2 data-start="963" data-end="981" class="">⚙️ Requirements</h2>
<ul data-start="983" data-end="1147">
<li data-start="983" data-end="1019" class="">
<p data-start="985" data-end="1019" class="">Home Assistant (tested with 2024+)</p>
</li>
<li data-start="1020" data-end="1058" class="">
<p data-start="1022" data-end="1058" class=""><code data-start="1022" data-end="1038">python_script:</code> integration enabled</p>
</li>
<li data-start="1059" data-end="1089" class="">
<p data-start="1061" data-end="1089" class="">Mosquitto or any MQTT broker</p>
</li>
<li data-start="1090" data-end="1147" class="">
<p data-start="1092" data-end="1147" class="">Shelly Gen2/Gen3 devices configured for MQTT (RPC mode)</p>
</li>
</ul>
<hr data-start="1149" data-end="1152" class="">
<h2 data-start="1154" data-end="1171" class="">🚀 Setup Guide</h2>
<h3 data-start="1173" data-end="1209" class="">1. <strong data-start="1180" data-end="1209">Install the Python Script</strong></h3>
<p data-start="1211" data-end="1374" class="">Download <a data-start="1220" data-end="1359" rel="noopener" target="_new" href="https://github.com/bieniu/ha-shellies-discovery-gen2/blob/main/python_scripts/ha_shellies_discovery_gen2.py"><code data-start="1221" data-end="1249">shellies_discovery_gen2.py</code></a><br data-start="1359" data-end="1362">
Place it in:</p>
<pre class="!overflow-visible" data-start="1375" data-end="1406"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">arduino</div><div class="sticky top-9"><div class="absolute bottom-0 right-0 flex h-9 items-center pr-2"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex select-none items-center gap-1 px-4 py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre"><span><span>/config/python_scripts/
</span></span></code></div></div></pre>
<p data-start="1408" data-end="1456" class="">Enable <code data-start="1415" data-end="1431">python_script:</code> in <code data-start="1435" data-end="1455">configuration.yaml</code>:</p>
<pre class="!overflow-visible" data-start="1457" data-end="1483"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">yaml</div><div class="sticky top-9"><div class="absolute bottom-0 right-0 flex h-9 items-center pr-2"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex select-none items-center gap-1 px-4 py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre language-yaml"><span><span><span class="hljs-attr">python_script:</span></span><span>
</span></span></code></div></div></pre>
<p data-start="1485" data-end="1508" class="">Restart Home Assistant.</p>
<hr data-start="1510" data-end="1513" class="">
<h3 data-start="1515" data-end="1544" class="">2. <strong data-start="1522" data-end="1544">Add the Automation</strong></h3>
<p data-start="1546" data-end="1623" class="">Use the provided <code data-start="1563" data-end="1580">automation.yaml</code> to create an automation in Home Assistant:</p>
<ul data-start="1624" data-end="1735">
<li data-start="1624" data-end="1662" class="">
<p data-start="1626" data-end="1662" class="">Listens to: <code data-start="1638" data-end="1662">shellies_discovery/rpc</code></p>
</li>
<li data-start="1663" data-end="1696" class="">
<p data-start="1665" data-end="1696" class="">Parses and verifies the payload</p>
</li>
<li data-start="1697" data-end="1735" class="">
<p data-start="1699" data-end="1735" class="">Calls the script with extracted data</p>
</li>
</ul>
<hr data-start="1737" data-end="1740" class="">
<h3 data-start="1742" data-end="1780" class="">3. <strong data-start="1749" data-end="1780">Verify Shelly Device Config</strong></h3>
<p data-start="1782" data-end="1811" class="">In each Shelly Gen2/3 Web UI:</p>
<ul data-start="1812" data-end="1929">
<li data-start="1812" data-end="1828" class="">
<p data-start="1814" data-end="1828" class="">Go to <strong data-start="1820" data-end="1828">MQTT</strong></p>
</li>
<li data-start="1829" data-end="1907" class="">
<p data-start="1831" data-end="1837" class="">Enter:</p>
<ul data-start="1840" data-end="1907">
<li data-start="1840" data-end="1866" class="">
<p data-start="1842" data-end="1866" class="">Server: <code data-start="1850" data-end="1866">core_mosquitto</code></p>
</li>
<li data-start="1869" data-end="1907" class="">
<p data-start="1871" data-end="1907" class="">User/Pass: your HA-created MQTT user</p>
</li>
</ul>
</li>
<li data-start="1908" data-end="1929" class="">
<p data-start="1910" data-end="1929" class="">Enable <strong data-start="1917" data-end="1929">RPC MQTT</strong></p>
</li>
</ul>
<hr data-start="1931" data-end="1934" class="">
<h3 data-start="1936" data-end="1954" class="">4. <strong data-start="1943" data-end="1954">Test It</strong></h3>
<p data-start="1956" data-end="2046" class="">Use the included <code data-start="1973" data-end="1997">mqtt_test_payload.json</code> in <strong data-start="2001" data-end="2046">Developer Tools → MQTT → Publish a Packet</strong></p>
<ul data-start="2048" data-end="2196">
<li data-start="2048" data-end="2085" class="">
<p data-start="2050" data-end="2085" class=""><strong data-start="2050" data-end="2059">Topic</strong>: <code data-start="2061" data-end="2085">shellies_discovery/rpc</code></p>
</li>
<li data-start="2086" data-end="2119" class="">
<p data-start="2088" data-end="2119" class=""><strong data-start="2088" data-end="2099">Payload</strong>: Copy from the file</p>
</li>
<li data-start="2120" data-end="2196" class="">
<p data-start="2122" data-end="2196" class="">Confirm device appears under:<br data-start="2151" data-end="2154">
<strong data-start="2156" data-end="2196">Settings → Devices &amp; Services → MQTT</strong></p>
</li>
</ul>
<hr data-start="2198" data-end="2201" class="">
<h2 data-start="2203" data-end="2224" class="">🔍 Troubleshooting</h2>
<div class="overflow-x-auto contain-inline-size">
Problem | Fix
-- | --
Device not showing | Ensure discovery is enabled: mqtt.discovery: true
Errors in automation | Use defensive templates for missing fields
Automation not triggered | Ensure payload is valid JSON and published to correct topic
Nothing appears in MQTT | Use homeassistant/# topic in MQTT listener to watch discovery topics

</div>
<hr data-start="2601" data-end="2604" class="">
<h2 data-start="2606" data-end="2617" class="">💡 Notes</h2>
<ul data-start="2619" data-end="2763">
<li data-start="2619" data-end="2694" class="">
<p data-start="2621" data-end="2694" class="">You can remove <code data-start="2636" data-end="2649">device_ids:</code> to allow discovery of <strong data-start="2672" data-end="2679">any</strong> Shelly device.</p>
</li>
<li data-start="2695" data-end="2763" class="">
<p data-start="2697" data-end="2763" class="">Extend this with <code data-start="2714" data-end="2724">lovelace</code> dashboards or energy monitoring cards.</p>
</li>
</ul>
<hr data-start="2765" data-end="2768" class="">
<h2 data-start="2770" data-end="2782" class="">✨ Credits</h2>
<ul data-start="2784" data-end="2883">
<li data-start="2784" data-end="2831" class="">
<p data-start="2786" data-end="2831" class="">Script by <a data-start="2796" data-end="2831" rel="noopener" target="_new" href="https://github.com/bieniu">bieniu</a></p>
</li>
<li data-start="2832" data-end="2883" class="">
<p data-start="2834" data-end="2883" class="">Enhanced automation by ChatGPT (OpenAI) &amp; user 🎉</p></li></ul><!--EndFragment-->
</body>
</html>📄 Home Assistant Shelly Auto-Discovery — Wiki Page
🧠 Overview
This project enables automatic discovery and integration of Shelly Gen2/Gen3 devices in Home Assistant via MQTT. It combines an MQTT automation and a Python script to listen for Shelly's discovery broadcasts and convert them into MQTT discovery messages that Home Assistant understands.

📦 Features
Automatically registers Shelly Gen2/Gen3 devices (e.g., 1PM, Plus, Pro series)

Uses native Home Assistant MQTT Discovery

Fully local — no cloud or Shelly cloud required

No YAML config needed per device

Fault-tolerant: ignores bad/missing data safely

📁 Folder Structure
arduino
Copy
Edit
📁 config/
 ├── python_scripts/
 │    └── shellies_discovery_gen2.py
 ├── automations/
 │    └── automation.yaml
 └── mqtt_test_payload.json
⚙️ Requirements
Home Assistant (tested with 2024+)

python_script: integration enabled

Mosquitto or any MQTT broker

Shelly Gen2/Gen3 devices configured for MQTT (RPC mode)

🚀 Setup Guide
1. Install the Python Script
Download [shellies_discovery_gen2.py](https://github.com/bieniu/ha-shellies-discovery-gen2/blob/main/python_scripts/ha_shellies_discovery_gen2.py)
Place it in:

arduino
Copy
Edit
/config/python_scripts/
Enable python_script: in configuration.yaml:

yaml
Copy
Edit
python_script:
Restart Home Assistant.

2. Add the Automation
Use the provided automation.yaml to create an automation in Home Assistant:

Listens to: shellies_discovery/rpc

Parses and verifies the payload

Calls the script with extracted data

3. Verify Shelly Device Config
In each Shelly Gen2/3 Web UI:

Go to MQTT

Enter:

Server: core_mosquitto

User/Pass: your HA-created MQTT user

Enable RPC MQTT

4. Test It
Use the included mqtt_test_payload.json in Developer Tools → MQTT → Publish a Packet

Topic: shellies_discovery/rpc

Payload: Copy from the file

Confirm device appears under:
Settings → Devices & Services → MQTT

🔍 Troubleshooting
Problem	Fix
Device not showing	Ensure discovery is enabled: mqtt.discovery: true
Errors in automation	Use defensive templates for missing fields
Automation not triggered	Ensure payload is valid JSON and published to correct topic
Nothing appears in MQTT	Use homeassistant/# topic in MQTT listener to watch discovery topics
💡 Notes
You can remove device_ids: to allow discovery of any Shelly device.

Extend this with lovelace dashboards or energy monitoring cards.

✨ Credits
Script by [bieniu](https://github.com/bieniu)

Enhanced automation by ChatGPT (OpenAI) & user 🎉