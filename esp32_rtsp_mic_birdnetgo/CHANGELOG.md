# Changelog

## 1.4.6 — 2026-12-25
- Fixed auto-recovery restarting healthy streams. The packet rate was averaged from the start of the stream, and the math overflowed after about 25 h at 48 kHz / 1024 (11 days at 16 kHz / 4096): the rate then read as 0 and the stream was closed. The long average also meant that a stream that died after 8 good hours took about 4 h to be noticed. Each check interval is now measured on its own, so a dead stream is caught by the next full check. The Web UI shows the rate of the last 10 s.
- Fixed client disconnects going unnoticed. `rtspClient && !rtspClient.connected()` is never true on this core, so after a client went away the UI kept showing Streaming YES, **Buffer drops** climbed, and the next client was sent leftover audio before it asked for any. Disconnects are now logged (`RTSP client disconnected`).
- Larger flash layout that keeps OTA: `partitions.csv` gives two 1.9 MB app slots (they were 1.25 MB, and v1.4.5 filled 99.7 % of one). It takes effect with the next **USB** flash; settings and Wi-Fi are kept. The boot log shows `OTA slot: 1920 KB` once it is active. Core 4.x no longer needs a "No OTA" scheme.
- `build_opt.h` leaves out WiFiManager's serial debug text (−21 KB), so this version still fits the old slots and can be installed over OTA.
- **Defaults** asks for confirmation before it wipes the settings and reboots.
- Gain and I2S shift apply live. Every change used to restart I2S and disconnect the client.
- Roaming: stalls that close the stream now count toward a roam check; only the ones that recovered did before. A client that hangs up in the middle of a packet is not counted as a send stall.
- Roaming checks back off while no better node is in range: after 2, 4, 8 and 16 min, then every 30 min (they ran every 2 min, 720 scans a day). A new connection, or a signal more than 8 dB weaker, starts over. A stronger node that comes back is found within 30 min.

## 1.4.5 — 2026-12-09
- Web UI works on phones: below 600 px wide each setting's label sits above its controls, control rows wrap, and cards fit the screen (controls and buttons were cut off on an iPhone).
- Fixed a missing `</div>` (present since the original UI) that nested every card inside the Status card. The desktop layout is now the intended grid of cards, and controls no longer run past the card edge.
- Long values (WiFi Node, node list) wrap inside their card; selects and inputs stay within it.
- The Logs card spans the full width on desktop.

## 1.4.4 — 2026-12-06
- Every Wi-Fi join is logged with the node name, channel and RSSI (`WiFi joined Front yard (BC:07:…) ch 6, RSSI -52 dBm`), and every loss with its reason code (`WiFi lost (reason N)`). Brief drops that the auto-reconnect fixed within seconds were silent before.
- After a roam, `roam_last` names the node the mic actually joined. The reconnect picks the strongest node at that moment, which can differ from the node the scan saw if the mic is moving.
- New `wifi_reconnects` counter (joins after the first) in `/api/status` and the **WiFi Node** row.

## 1.4.3 — 2026-12-06
- **Wi-Fi roaming.** The ESP32 never changes access point once connected (802.11k/v/r are not built into the Arduino core), so on a mesh it stayed on whatever node it joined at boot even after being moved. The firmware now runs a short scan filtered to your network name (asynchronous, ~1–2 s; the ring buffer covers it) and reconnects to the strongest node when another one is at least 8 dB stronger.
  - Checks every 2 min while the signal is below the threshold (default −65 dBm), every 10 min within 5 dB of it or after 3+ stalls.
  - At most one switch per 10 min, or per 2 min while the signal is below the threshold, so it does not bounce between similar nodes.
  - A switch drops the RTSP connection for a few seconds and the client reconnects; with a DHCP reservation the IP stays the same.
  - Setting: Web UI → WiFi → **Wi-Fi Roaming** (on/off + threshold), API `roam=on|off`, `roam_dbm=-90..-20`.
- If Wi-Fi stays disconnected for 5 min the device reboots to rescan (it previously could sit unreachable for hours).
- Mesh nodes can be named: **Name a Node** (Scan lists every node of your network with its signal; pick one, type a name). Names are saved and shown in the **WiFi Node** row, the boot log and roam log. API `roam_scan`, `ap_name=<BSSID>=<name>`.
- `/api/status` adds `wifi_node`, `nodes` (last scan), `roam_enabled`, `roam_dbm`, `roam_count`, `roam_last`.

## 1.4.2 — 2026-12-05
- Wi-Fi now joins the **strongest** access point with your network name instead of the first one heard. On a mesh (e.g. several TP-Link Decos sharing one name) the ESP32's default fast scan could pick a far node at −60 dBm when a near one was at −25 dBm, and it stays there until reboot. Applies to saved credentials as well as ones entered in the portal; the scan at boot takes a little longer.
- Fixed auto-recovery restarting healthy streams every check interval (15 min by default). The automatic restart threshold had a fixed floor of 5 pkt/s, but 16 kHz with buffer 4096 only produces 3.9 pkt/s, which was also truncated to 3. The threshold now follows the settings (70 % of the expected rate, minimum 1) and the measured rate is rounded. The manual threshold accepts 1–200.
- Fixed the **Mic overruns** counter, which never counted: its I2S callback was not in IRAM, so the driver rejected it (`on_recv_q_ovf callback not in IRAM` at boot). A failed registration is now logged.
- Audio ring buffer 64 → 128 KB (≈4.1 s at 16 kHz, ≈1.4 s at 48 kHz), so longer Wi-Fi stalls no longer drop audio. Falls back to 96/64 KB if memory is short; free heap drops by ~64 KB. New `ring_kb` in `/api/audio_status`.
- DHCP hostname `BirdNET-Mic` (`WIFI_HOSTNAME`), so the device is easy to find in the router's client list.
- `/api/status` adds `wifi_bssid` and `wifi_channel` (which access point the mic joined); the boot log prints them with the RSSI.

## 1.4.1 — 2026-11-25
- RTSP/RTP sending is now non-blocking (port of the upstream esp32-birdnet-mic 1.22/1.26 approach). One frame is in flight at a time and is pushed across loop passes, so a Wi-Fi stall no longer freezes the Web UI/OTA. RTSP replies wait until the frame is complete, so they can never corrupt the interleaved stream.
- Stall tolerance raised from 2 s to 10 s without progress before the connection is closed. Upstream found that short limits turn brief Wi-Fi hiccups into much longer client reconnects.
- After a stall the backlog normally drains by itself. Audio is only skipped (oldest first, to resume live) when the ring is ≥ 90 % full and about to overflow anyway. Samples dropped by a full ring or skipped now advance the RTP timestamp, so clients see a correctly timed gap instead of shifted audio.
- New diagnostics: `stall_recoveries`, `stale_skipped_samples` (API + "Recovered stalls" row in Stream Diagnostics). Buffer peak fill is now also measured while a send is blocked.
- XIAO ESP32-C6 antenna is now a saved setting (`antenna=internal|external`, Web UI → WiFi → Antenna) and defaults to the **onboard** antenna. v1.4.0 forced the external U.FL antenna, which stalls and drops audio when no (or a bad) external antenna is attached.
- Default Wi-Fi TX power 19.5 → 15 dBm (upstream measured 19.5 dBm running the C6 8–11 °C hotter without fixing stalls). Existing saved TX settings are kept.

## 1.4.0 — 2026-11-25
- Audio pipeline: the microphone is now read by a dedicated FreeRTOS task into a ~680 ms ring buffer. Slow Wi-Fi writes or Web UI requests can no longer stall I2S and silently drop audio (heard as clicks, skips or "time jumps").
- RTSP/RTP: each packet is sent as one contiguous write (was 3 small TCP writes). Short Wi-Fi stalls are retried for up to 2 s; if a write still cannot finish, the connection is closed cleanly so the client reconnects at once instead of hanging on a half-sent packet.
- Settings changes / auto-recovery that restart I2S now close the active stream so the client reconnects right away with the new parameters (previously the stream went silent until the client timed out).
- New Web UI card "Stream Diagnostics" + API fields: mic overruns, buffer drops, buffer peak fill, send stalls.
- New test-tone mode (`test_tone`, `test_tone_hz`): streams a clean −12 dBFS sine instead of the mic to tell firmware/network problems apart from mic/wiring problems. Not persisted; OFF after reboot.
- HPF coefficient updates are now thread-safe with the capture task.
- Ported I2S capture to the new ESP-IDF driver (`driver/i2s_std.h`); builds on Arduino-ESP32 3.3.x and 4.x (the legacy `driver/i2s.h` no longer exists in 4.x). Same on-wire format: Philips I2S, 32-bit, mono left.
- Note: on core 4.x the binary exceeds the default 1.25 MB app slot; use the "No OTA (2MB APP)" partition scheme or stay on core 3.3.x.

## 1.3.0 — 2025-09-09
- Thermal protection: added configurable shutdown limit (30–95 °C, default 80 °C) with protection enabled by default.
- Thermal latch now persists across reboots and must be acknowledged in the Web UI before RTSP can be re-enabled; UI includes clear button and richer status strings.
- Firmware: on overheat the RTSP server is stopped, the reason/temperature/timestamp are persisted, and a manual restart is required.
- Web UI: Thermal card now exposes the protection toggle, limit selector, status badge, last shutdown log, and detailed EN/CZ tooltips.
- Docs: refreshed defaults and added guidance for the new thermal workflow.

## 1.2.0 — 2025-09-08
- Added configurable High‑pass filter (HPF) to reduce low‑frequency rumble
- Web UI: Signal level meter with clip warning and beginner guidance (EN/CZ)
- RTSP: respond to `GET_PARAMETER` (keep‑alive) for better client compatibility
- API: `/api/status` now includes `fw_version`
- Docs: README updated (defaults, HPF notes, RTSP keep‑alive)
- Cleanup: removed unused arpa/inet dependency from source
- Defaults: Gain 1.2, HPF ON at 500 Hz

## 1.1.0 — 2025-09-05
- Web UI redesign: responsive grid, dark theme, cleaner cards
- Simplified controls: removed client Start/Stop/Disconnect; Server ON/OFF only
- Inline editing: change Sample Rate, Gain, Buffer, TX Power directly in fields
- Reliability: Auto/Manual threshold mode with auto‑computed min packet‑rate
- New settings: Scheduled reset (ON/OFF + hours), CPU frequency (MHz)
- Logs: larger panel; every UI action and setting change is logged
- Performance: faster initial load; immediate apply on Enter/blur
- Thermal: removed periodic temperature logging (kept high‑temp warning)

## 1.0.0 (Initial public release)
- Web UI on port 80 (English/Czech)
- JSON API endpoints (status, audio, performance, thermal, logs, actions, settings)
- In-memory log buffer, performance diagnostics, auto-recovery
- OTA and WiFiManager included
