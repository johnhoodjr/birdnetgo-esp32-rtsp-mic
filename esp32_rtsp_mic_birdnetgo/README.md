# ESP32 RTSP Mic for BirdNET-Go 

An ESP32‑C6 + I²S digital microphone (ICS‑43434) streamer that exposes a **mono 16‑bit PCM** audio stream over **RTSP** for **BirdNET‑Go**. It includes a Web UI (EN/CZ), a compact JSON API, OTA hooks, and auto‑recovery.

---

## TL;DR

- **Web UI:** `http://<device-ip>/` (port **80**)  
- **RTSP audio:** `rtsp://<device-ip>:8554/audio` (**L16/PCM**, mono, **RTP over TCP**)  
- **Board:** Seeed Studio **XIAO ESP32‑C6** (tested)  
- **Mic:** **ICS‑43434** (I²S, mono)  
- **Defaults:** 48 kHz sample‑rate, gain 1.2, buffer 1024, Wi‑Fi TX 15 dBm, onboard antenna, shiftBits 12, HPF ON (500 Hz), CPU 160 MHz, thermal cutoff 80 °C (protection ON)
- **Onboarding:** WiFiManager AP **ESP32‑RTSP‑Mic‑AP** on first boot  
- **Clients:** One RTSP client at a time (single connection handled)

---

## Architecture (quick map)

- **MCU:** ESP32‑C6 (Seeed XIAO ESP32‑C6 reference)
- **Input:** I²S MEMS mic (ICS‑43434 reference)
- **Output:** RTSP server on **8554** → `audio` track, **L16/mono/16‑bit PCM**  
  RTP dynamic PT **96**, `rtpmap:96 L16/<sample-rate>/1`, transport **RTP/AVP/TCP;interleaved=0-1`
  Keep‑alive: RTSP `GET_PARAMETER` supported
- **Control:** Web UI (EN/CZ) + JSON API (status, audio, perf/thermal, logs, actions, settings)
- **Reliability:** watchdogs + auto‑recovery when packet‑rate drops below threshold
- **OTA:** optional; protect with a password if enabled
- **Timeouts:** RTSP inactivity timeout ~30 s; Wi‑Fi health checks and reconnection

---

## Pinout & Wiring (from source)

### I²S (ICS‑43434 ↔ ESP32‑C6)
| ICS‑43434 Signal | ESP32‑C6 GPIO | Notes |
|---:|:--:|---|
| **BCLK / SCK** | **21** | `#define I2S_BCLK_PIN 21` |
| **LRCLK / WS** | **1**  | `#define I2S_LRCLK_PIN 1`  |
| **SD (DOUT)**  | **2**  | `#define I2S_DOUT_PIN 2`   |
| **VDD**        | 3V3    | Power |
| **GND**        | GND    | Ground |

- I²S mode: **Master / RX**, **32‑bit** samples read, **ONLY_LEFT** channel; software shifts & scales to 16‑bit PCM.
- **L/R (SEL) pin of the ICS‑43434 must be tied to GND** (left channel). Floating = silence, garbage or audio that cuts in and out.
- DMA: 8 buffers × 256 samples. A dedicated capture task drains it every ~5 ms into a 128 KB ring buffer (≈4.1 s at 16 kHz, ≈1.4 s at 48 kHz; 64 KB before v1.4.2); the RTSP sender packetizes from that ring using the configured *Buffer Size*.

### Wiring checklist (signal integrity)
At 48 kHz the I²S bit clock runs at ~3 MHz, which is fast enough for loose or long jumper wires to corrupt bits. A flipped high‑order bit becomes a loud pop, so bad wiring sounds like **random crackle / pops**.
- Keep BCLK/WS/SD **under ~10 cm**, or twist each signal wire with a ground wire; use shielded cable for longer runs.
- Avoid breadboard/Dupont connectors for permanent installs; solder if possible.
- Share a solid ground between mic and ESP32; power the mic from the ESP32 3V3 pin.
- Keep the mic leads away from the antenna and the power supply.

### Antenna control (XIAO ESP32‑C6)
- **GPIO3 → LOW** (RF switch control enabled)  
- **GPIO14** selects the antenna: **LOW = onboard** ceramic antenna (default since v1.4.1), **HIGH = external** U.FL antenna.
- Choose it in the Web UI (*WiFi → Antenna*) or via `GET /api/set?key=antenna&value=internal|external`. It applies immediately and is saved.
- Only select *External* with a 2.4 GHz antenna firmly clicked onto the U.FL connector. With no antenna (or a bad pigtail) the RSSI can still look fine while the link stalls and drops audio.
- If you use a different ESP32 board, remove the `applyAntenna(true);` call in `setup()` so the firmware does not drive GPIO3/GPIO14.

> Keep I²S lines short; use shielded cable for longer runs to reduce EMI.

---

## Build & Flash

### Arduino IDE (quick start)
1. Open **`esp32_rtsp_mic_birdnetgo/esp32_rtsp_mic_birdnetgo.ino`**.
2. Install **ESP32 Arduino core** with **ESP32‑C6** support (tested: **3.3.13** and **4.0.0**) and the **WiFiManager** library (tzapu).
3. Board: *ESP32C6 Dev Module*, with *Partition Scheme → Minimal SPIFFS (1.9MB APP with OTA/128KB SPIFFS)* and *USB CDC On Boot → Enabled*. This keeps OTA on both cores (v1.4.6 uses 66 % of the app slot on 3.3.13 and 69 % on 4.0.0).
   - *XIAO_ESP32C6* also works on core 3.3.x, but it has no 1.9 MB option with OTA in its menu, so the build is refused above 1.25 MB (v1.4.6: 98 %). On core 4.x it is already too large for that limit.
4. Compile & upload over USB‑UART.

**Flash layout (v1.4.6).** `partitions.csv` in the sketch folder gives two 1.9 MB app slots instead of the default two of 1.25 MB, so OTA keeps working as the firmware grows. It is used for every USB flash, whichever partition scheme is selected.
- An OTA update cannot change the layout: a board flashed before v1.4.6 keeps its small slots until it is flashed **over USB once**. v1.4.6 still fits the small slots, so it can be installed over OTA first.
- Settings, node names and Wi‑Fi are kept, as long as *Erase All Flash Before Sketch Upload* is disabled.
- The boot log shows which layout is active: `OTA slot: 1920 KB` (new) or `1280 KB` (old).
- `build_opt.h` sets `WM_NODEBUG`, which leaves out WiFiManager's serial debug text (−21 KB).

> Since v1.4.0 the firmware uses the new ESP‑IDF I²S driver (`driver/i2s_std.h`); the legacy `driver/i2s.h` was removed in Arduino‑ESP32 4.x.

### PlatformIO (VS Code)
- Framework **Arduino**, Platform **espressif32**, target **ESP32‑C6** (consider `env:xiao_esp32c6`).  
- Typical: `pio run -t upload`.  
- If you hit toolchain/core issues, update to a core with full C6 support.

---

## Configuration

### Compile‑time defaults
```c
#define DEFAULT_SAMPLE_RATE 48000
#define DEFAULT_GAIN_FACTOR 1.2f
#define DEFAULT_BUFFER_SIZE 1024
#define DEFAULT_WIFI_TX_DBM 15.0f
#define DEFAULT_EXTERNAL_ANTENNA false   // XIAO ESP32-C6: onboard antenna
// I²S pins:
#define I2S_BCLK_PIN 21
#define I2S_LRCLK_PIN 1
#define I2S_DOUT_PIN 2
// High-pass defaults
#define DEFAULT_HPF_ENABLED true
#define DEFAULT_HPF_CUTOFF_HZ 500
// Thermal protection
#define DEFAULT_OVERHEAT_PROTECTION true
#define DEFAULT_OVERHEAT_LIMIT_C 80
```
- **Shift bits (runtime):** `uint8_t i2sShiftBits = 12;` (global init)

### Runtime (persisted in NVS via Preferences)
Keys (namespace `"audio"`):  
- `sampleRate` (Hz) — default **48000**  
- `gainFactor` — default **1.2**  
- `bufferSize` (samples) — default **1024**  
- `shiftBits` — **12** on first boot (your new fallback)  
- `autoRecovery` — default **true**  
- `schedReset` — default **false**; `resetHours` default **24**  
- `minRate` — default **50** (pkt/s threshold)  
- `checkInterval` — default **15** (minutes)  
- `cpuFreq` — default **160** (MHz)  
- `wifiTxDbm` — default **15** (dBm; was 19.5 before v1.4.1 — existing saved values are kept)  
- `extAnt` — default **false** (XIAO ESP32‑C6 onboard antenna)  
- `ohEnable` — default **true** (thermal protection ON)  
- `ohThresh` — default **80** (°C shutdown limit, steps of 5)  
- `ohReason`, `ohStamp`, `ohTripC` — persisted info about the latest thermal shutdown

> Apply changes via Web UI/API. Gain, shift and high‑pass apply live (v1.4.6). Sample rate and buffer size restart I²S (`restartI2S()`) and close the stream, so the client reconnects with the new format.

### High‑pass filter (HPF)
- Built‑in 2nd‑order high‑pass filter to reduce low‑frequency noise (rumble).  
- UI: Audio → `High-pass` ON/OFF, `HPF Cutoff` (Hz).  
- API:
  - Enable/disable: `GET /api/set?key=hp_enable&value=on|off`
  - Set cutoff: `GET /api/set?key=hp_cutoff&value=<Hz>`

---

## First Boot & Network

- Wi‑Fi power save **disabled** (`WiFi.setSleep(false)`) for stable streaming.  
- Joins the **strongest** access point with your network name (full channel scan, sorted by signal; v1.4.2). Since v1.4.3 it also **roams**: when the signal falls below the roaming threshold (default −65 dBm) or the stream keeps stalling, it scans and moves to a node that is at least 8 dB stronger (Web UI → WiFi → *Wi-Fi Roaming*). While no better node is in range the checks back off from every 2 min to every 30 min; a new connection or a clearly weaker signal starts over (v1.4.6). If Wi-Fi stays down for 5 min it reboots to rescan. Give the mic a DHCP reservation so its IP survives reconnects.  
- Name your mesh nodes under *Name a Node* (press *Scan*, pick a node, type a name) so the Web UI and log show which one the mic is on.  
- DHCP hostname **`BirdNET-Mic`** (`WIFI_HOSTNAME`).  
- WiFiManager: AP **`ESP32-RTSP-Mic-AP`**, connect timeout **60 s**, portal timeout **180 s**.  
- After joining LAN, open **`http://<device-ip>/`**.  
- Verify RTSP in VLC/ffplay: **`rtsp://<device-ip>:8554/audio`** (TCP).

---

## Web UI & JSON API

- Status: IP, Wi‑Fi RSSI, TX power, uptime, client, streaming, packet‑rate.
- Audio: edit values inline (Sample rate, Gain, Buffer). Latency and Profile are computed.
- Reliability: Auto‑recovery (Auto/Manual threshold). Check interval configurable.
- Thermal: enable/disable overheat protection, pick shutdown limit (30–95 °C, step 5), view status and last shutdown reason/time (`/api/thermal`). The latch survives reboots and must be acknowledged in the UI before the RTSP server can be re-enabled. If the MCU stops reporting temperature, the UI flags it and the protection pauses automatically.
- Wi‑Fi: TX Power (dBm) editable inline; Antenna (onboard/external, XIAO ESP32‑C6).
- Stream Diagnostics: test tone ON/OFF + frequency, and per-stream counters (mic overruns, buffer drops, buffer peak fill) plus send stalls since boot.
- Auto restart threshold = 70 % of the expected packet rate (sample rate ÷ buffer), minimum 1 pkt/s (v1.4.2; before it never went below 5, which restarted 16 kHz / 4096 streams every check interval). The rate is measured over each check interval on its own (v1.4.6).
- Actions: Server ON/OFF, Reset I2S, Reboot, Defaults (asks first, then restores app settings and reboots).
- The API mirrors the UI — open **DevTools → Network** to inspect endpoints and JSON.

### Diagnostics API (v1.4.0+)
- `GET /api/audio_status` additionally returns `test_tone`, `test_tone_hz`, `i2s_overflows`, `ring_dropped_samples`, `ring_peak_fill_pct`, `send_failures`, and (v1.4.1) `stall_recoveries`, `stale_skipped_samples`.
- `GET /api/status` returns `antenna` (`internal`/`external`) since v1.4.1, and `wifi_bssid`, `wifi_channel` since v1.4.2. Since v1.4.3: `wifi_node` (your name for the node), `nodes` (nodes seen in the last scan: `b` BSSID, `r` RSSI, `c` channel, `n` name), `roam_enabled`, `roam_dbm`, `roam_count`, `roam_last`. Since v1.4.4: `wifi_reconnects`.
- Roaming settings via `/api/set`: `roam=on|off`, `roam_dbm=-90..-20`, `roam_scan=1` (scan now), `ap_name=<BSSID>=<name>` (empty name removes it).
- `GET /api/audio_status` returns `ring_kb` (allocated ring buffer) since v1.4.2. `i2s_overflows` (Mic overruns) only counts since v1.4.2.
- Test tone: `GET /api/set?key=test_tone&value=on|off`, `GET /api/set?key=test_tone_hz&value=1000` (50 Hz … sample‑rate/2). Not persisted.

---

## Troubleshooting audio quality

1. Record a short clip from the stream:
   `ffmpeg -rtsp_transport tcp -i rtsp://<device-ip>:8554/audio -t 60 test.wav`
   and look at it in Audacity / Sonic Visualiser (spectrogram view).
2. Turn on **Test Tone** (Web UI → Stream Diagnostics) and record again.
   - **Tone is clean** → firmware + Wi‑Fi path is fine; the problem is the **mic or wiring** (see the wiring checklist).
   - **Tone also skips / crackles** → check the counters and Wi‑Fi RSSI.
3. Read the counters (they reset on each new stream):

| Symptom | Counter / hint | Likely cause |
|---|---|---|
| Random pops / crackle, tone is clean | all counters 0 | Wiring (jumper wires, L/R pin, ground) |
| Gaps / skips | **Buffer drops** > 0, high **peak fill** | Weak or busy Wi‑Fi: check RSSI and the **WiFi Node** row (is it on the nearest mesh node? roaming should move it within minutes), move the mic or a node closer, try another 2.4 GHz channel |
| Short skips, no reconnect | **Recovered stalls** > 0 | Wi‑Fi paused > 1 s but recovered; audio is only skipped if the backlog nearly fills the buffer |
| Stream restarts | **Send stalls** > 0 | Wi‑Fi accepted no data for 10 s; on a XIAO ESP32‑C6 also check the *Antenna* setting |
| Gaps even with good Wi‑Fi | **Mic overruns** > 0 | CPU starvation — please open an issue with your settings |
| Steady hiss, low level | — | Gain staging: raise Gain / lower Shift; check the level meter |
| Thin / tinny sound | — | HPF cutoff too high; try 200–300 Hz or OFF |
| Distortion on loud sounds | Signal level shows CLIPPING | Increase I2S Shift or lower Gain |

Remember to turn the test tone **OFF** afterwards (it is also OFF after any reboot).

---

## RTSP details (from code)

- **DESCRIBE** returns SDP with `a=rtpmap:96 L16/<sample-rate>/1` and `a=control:track1`.
- **SETUP**: `RTP/AVP/TCP;unicast;interleaved=0-1` (server keeps a single client).  
- **PLAY** starts streaming; **TEARDOWN** stops it.  
- 30 s inactivity timeout when not streaming.  
- RTP timestamp increases by the number of audio samples per packet.

---

## Diagnostics & Stability

- **Wi‑Fi:** Aim for RSSI **> −75 dBm**; consider IoT VLAN and fixed channel if possible.
- **Buffers:** Increase above **512** in RF‑noisy environments for smoother stream (adds latency).  
- **Auto‑recovery:** pipeline restarts if `packet‑rate < minRate`.  
- **Thermal protection:** When die temp ≥ limit (default 80 °C) streaming stops, the RTSP server is disabled, and the latch stays active across reboots until you acknowledge it in the UI (the button also restarts the server). If the internal sensor returns bogus values, the protection pauses automatically and the UI shows a warning.
- **Logs:** check the ring buffer in the Web UI for drops/reconnects.
- **Stream Diagnostics card:** mic overruns / buffer drops / send stalls tell you where audio is being lost (see *Troubleshooting audio quality*).
- **CPU:** default **160 MHz** for thermal/perf balance (adjustable in Advanced settings).

---

## Recommended hardware (quick list)

| Part | Qty | Notes |
|---|---:|---|
| Seeed Studio XIAO ESP32‑C6 | 1 | Target board (tested) |
| MEMS I²S microphone **ICS‑43434** | 1 | Digital I²S mic used by this project |
| Shielded cable (6 core) | optional | Reduces EMI on longer mic runs |
| 220 V → 5 V PSU (≥1 A) | 1 | Headroom for stability |
| 2.4 GHz antenna (IPEX/U.FL) | optional | For external‑antenna revisions |

> Verify the exact mic model (**ICS‑43434**) when sourcing.

---

## Security

- Keep the device on a **trusted LAN**; do **not** expose HTTP/RTSP to the internet.  
- Protect OTA with a password if you enable it.

---

## Limitations

- Single **RTSP client** at a time.  
- No global authentication on Web UI/API by default.

## Credits

- Author: **@Sukecz**
