# Data Schemas & Protocol Contracts (v2)

## 1. MicroSD Raw CSI Binary Format (`.csi` files)

- **Endianness:** Little-endian (`<` in Python `struct`).
- **Structure:** One fixed **28-byte file header** at offset `0`, followed by back-to-back records consisting of a **30-byte record header** plus `data_len` bytes of raw CSI payload.
- **Verify `csi_len` at bring-up:** Depending on `esp_wifi_set_csi_config` flags (L-LTF only vs. HT-LTF / STBC-LTF), ESP32-S3 CSI `info->len` can be 128, 256, or 384 bytes. Record the verified constant in `csi_file_header_t.csi_len` and enforce `info->len == expected_csi_len` in firmware.

### File Header (`csi_file_header_t`, 28 bytes)
- **Python Unpack Format:** `<IHBBHH16s`

```c
#include <stdint.h>

typedef struct __attribute__((packed)) {
    uint32_t magic;           // 0x31495343 ("CSI1" in little-endian)
    uint16_t schema_version;  // 2
    uint8_t  channel;         // Primary Wi-Fi channel (default 1)
    uint8_t  bandwidth;       // 20 (HT20)
    uint16_t tx_rate_hz;      // Configured TX packet rate (default 100)
    uint16_t csi_len;         // Verified CSI byte length (e.g., 128; confirm on HW)
    char     node_id[16];     // Null-terminated ASCII label (e.g., "rx1")
} csi_file_header_t;
```

### Per-Packet Record Header (`csi_record_header_t`, 30 bytes)
- **Python Unpack Format:** `<HIIIqbbBBBBH` followed by `data_len` signed bytes (`<128b` if L-LTF only; confirm on HW).
- **Timestamp wraparound:** `rx_ts_us` comes from hardware `rx_ctrl.timestamp` (`uint32_t`, wraps every ~71.6 min / 4294.967 s). Use `rx_uptime_us` (`esp_timer_get_time()`) in offline DSP to unwrap cleanly across rollovers.
- **IQ byte order:** ESP-IDF `wifi_csi_info_t.buf` stores each subcarrier as `[imag, real]` signed 8-bit integers (`int8_t`).

```c
typedef struct __attribute__((packed)) {
    uint16_t magic;           // 0x55AA frame sync marker
    uint32_t tx_seq_num;      // Sequence counter embedded by Node 1 TX
    uint32_t rx_seq_num;      // Monotonic RX counter on Node 2
    uint32_t rx_ts_us;        // Hardware MAC arrival timestamp (rx_ctrl.timestamp)
    int64_t  rx_uptime_us;    // 64-bit monotonic uptime (wraparound reference)
    int8_t   rssi;            // rx_ctrl.rssi in dBm
    int8_t   noise_floor;     // rx_ctrl.noise_floor in dBm
    uint8_t  channel;         // Primary channel
    uint8_t  sig_mode;        // 0=11b/g, 1=HT (11n), 3=VHT
    uint8_t  mcs;             // Modulation and coding scheme index
    uint8_t  flags;           // bit0: cwb, bit1: stbc, bits2-7: reserved
    uint16_t data_len;        // Exact byte length of trailing csi_buf[]
    // Followed immediately by: int8_t csi_buf[data_len];
} csi_record_header_t;
```

- **Storage Policy:** Batch writes in 4–16 KB chunks, rotate to a new file every 5–10 minutes, and call `fsync()` every 5 seconds.

---

## 2. Inter-Node UART Frame (Node 2 -> Node 3)

- **Physical Link:** `115200 bps`, `8N1`, newline-delimited JSON (`\n`) at `10 Hz`.
- **Integrity:** Optional trailing `*XX` hex CRC-8 checksum before `\n` (recommended once bring-up passes); Node 3 discards any malformed line and increments `uart_err`.

```json
{
  "ts_ms": 184200,
  "node": "rx1",
  "ch": 1,
  "rx_hz": 99.4,
  "drop_pct": 0.6,
  "len_err": 0,
  "rssi": -46,
  "score": 8.42,
  "state": "MOTION",
  "sd_ok": true
}
```

---

## 3. Cloud MQTT Topics & Payload (Node 3 -> Broker)

- **Motion Topic:** `radar/{device_id}/motion` (QoS 0, published at `5–10 Hz` or immediately on state change)
- **Status Topic:** `radar/{device_id}/status` (QoS 1, retained LWT `{"online": false}`, birth `{"online": true, "fw": "0.1.0", "radar_ch": 1}`)

Node 3 forwards the UART fields and adds NTP wall-clock time plus gateway counters:

```json
{
  "epoch_ms": 1797680520123,
  "time_synced": true,
  "node_uptime_ms": 184200,
  "node": "rx1",
  "ch": 1,
  "rx_hz": 99.4,
  "drop_pct": 0.6,
  "len_err": 0,
  "uart_err": 0,
  "rssi": -46,
  "score": 8.42,
  "state": "MOTION",
  "sd_ok": true
}
```

*(If SNTP has not synced yet, publish `"epoch_ms": null, "time_synced": false`.)*

---

## 4. State Machine & Normalized Motion Score

Each CSI frame's subcarrier amplitude vector is **L2-normalized** before computing temporal variance so receiver AGC steps cancel out. During the first **30–60 s** after link-up, Node 2 measures the baseline **median** and **MAD** (Median Absolute Deviation) and expresses `score` as a dimensionless robust z-score above baseline.

States are evaluated in strict priority order:
1. `LINK_DOWN`: `rx_hz < 0.5 * tx_rate_hz` over a 1 s window (or no frames for > 500 ms).
2. `CALIBRATING`: Baseline capture window in progress (`0` to `30–60 s` after link-up).
3. `IDLE`: `score < T_presence` *(initial tunable default: `3.0`)*
4. `PRESENCE`: `T_presence <= score < T_motion` *(breathing / micro-movement)*
5. `MOTION`: `score >= T_motion` *(initial tunable default: `8.0`; walking / active motion)*

Thresholds `T_presence` and `T_motion` are provisional defaults to be tuned against logged `.csi` baseline captures at each site.
