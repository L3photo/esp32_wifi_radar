# System Architecture (v2)

## Scope (v1)
- **Amplitude-based motion & energy detection:** v1 uses sanitized subcarrier **amplitude** features only (presence, breathing/micro-movement, walking energy, and magnitude-only amplitude spectrograms).
- **Phase deferred to v2:** Raw ESP32 CSI phase contains per-packet carrier/sampling frequency offsets; directional (signed) Doppler velocity requires phase sanitization and is out of scope for v1.

## Topology: Isolated Radar + UART Gateway (3-Node)
Portable design: no hardcoded site credentials or fixed radar channel.

1. **Node 1 (`ROLE_TX`)**
   - Radio: Wi-Fi packet injection on a **configurable primary channel** (NVS setting, default **Channel 1**, `HT20`), with a **locked MCS/PHY rate** to prevent rate-adaptation jumps.
   - Function: Broadcasts frames at a configurable rate (default **100 Hz**), embedding a monotonic `tx_seq_num` in the payload so receivers can measure exact packet loss.

2. **Node 2 (`ROLE_RX_LOGGER`)**
   - Radio: Wi-Fi CSI callback mode on the configured radar channel (`HT20`), MAC-filtered to Node 1. Validates `info->len` against the verified board-specific `expected_csi_len` before buffering.
   - Storage: **1–2 MB PSRAM ring buffer** (holds ~25–60 s even at 384-byte CSI / ~41 KB/s) flushed in sector/cluster-aligned batches (4–16 KB) to **MicroSD (SPI)**. Files include a fixed binary header, rotate every **5–10 minutes**, and flush every **5 seconds**. SD failure is non-fatal (`sd_ok: false`).
   - Edge DSP:
     - **AGC-safe feature:** L2-normalize each frame's subcarrier amplitude vector before computing temporal variance so receiver AGC jumps do not spoof motion.
     - **Boot calibration:** Upon link-up, captures a **30–60 s baseline** (`CALIBRATING`) using robust **median / MAD** statistics so transient walk-throughs do not poison thresholds.
     - **Output:** Computes a dimensionless motion score (relative to baseline MAD) and streams JSON lines over **UART1 (115200 bps, 8N1)** at **10 Hz** (~1.35 KB/s, >8x headroom).

3. **Node 3 (`ROLE_GATEWAY`)**
   - Radio: Wi-Fi STA connecting to **site Wi-Fi** (provisioned at setup in `secrets.h` or NVS).
   - Time sync: Runs **SNTP** to stamp UTC `epoch_ms` (flagged by `time_synced`).
   - Function: Strictly parses UART1 lines from Node 2 (drops malformed frames and increments `uart_err`), enriches with wall-clock time, and publishes to the cloud MQTT broker over TLS (`mqtts://`).

## Pin Assignment Reference
Master pinout and power/safety rules live in `hardware/pinout.md` (single source of truth). Summary:
- **Node 1 (`ROLE_TX`):** Radio-only; no external peripherals wired.
- **Node 2 (`ROLE_RX_LOGGER`):** MicroSD SPI on `GPIO10`–`GPIO13` (`CS`/`MOSI`/`SCK`/`MISO`); `UART1 TX/RX` on `GPIO17`/`GPIO18`; shared `GND`.
- **Node 3 (`ROLE_GATEWAY`):** `UART1 RX/TX` on `GPIO18`/`GPIO17`; shared `GND`.
- **Reserved:** `GPIO33`–`GPIO37` (Octal PSRAM), strapping pins (`GPIO0`, `GPIO3`, `GPIO45`, `GPIO46`), USB/console pins (`GPIO19`, `GPIO20`, `GPIO43`, `GPIO44`).

## Failure Modes & Handling
| Failure Mode | Symptom / Detection | System Behavior |
| :--- | :--- | :--- |
| Node 1 power loss / wrong channel | `rx_hz` drops below 50% of `tx_rate_hz` | Node 2 emits `LINK_DOWN` (never silently reports `IDLE`) |
| Site Wi-Fi overlaps radar channel | Elevated `drop_pct` / foreign frames | MAC filter drops foreign traffic; change radar channel in NVS |
| Unexpected CSI `info->len` | Length != `expected_csi_len` | Drop frame, increment `len_err` (prevents buffer overrun) |
| MicroSD missing, full, or stalled | Ring buffer fills or write error | Set `sd_ok: false`, count `sd_drop_cnt`; live UART/MQTT stays up |
| Loose UART jumper / noise | Truncated or invalid JSON (or bad CRC) | Node 3 discards line and increments `uart_err` |
| Site Wi-Fi / internet outage | MQTT disconnect | LWT marks `status` offline; Node 3 backs off/reconnects; local SD logs keep running |
| NTP not yet synced | Boot / restricted site network | Node 3 emits `epoch_ms: null, time_synced: false` with Node 2 `ts_ms` |
