# Data Schemas & Protocol Contracts

## 1. MicroSD Raw CSI Binary Format (`csi_record_t`)

- **Endianness:** Little-endian (`<` in Python `struct`)
- **Record Size:** 146 bytes (for 64-subcarrier HT20 frames)
- **Python Unpack Format:** `<HIqBbH128b`

```c
#include <stdint.h>

typedef struct __attribute__((packed)) {
    uint16_t magic;         // 0x55AA frame sync marker
    uint32_t seq_num;       // Monotonic sequence counter
    int64_t  timestamp_us;  // esp_timer_get_time() in microseconds
    int8_t   rssi;          // RSSI in dBm
    uint8_t  channel;       // Wi-Fi primary channel (1)
    uint16_t data_len;      // Payload length in bytes (128)
    int8_t   csi_buf[128];  // 64 subcarriers: [imag_0, real_0, imag_1, real_1, ...]
} csi_record_t;
```

## 2. Inter-Node UART & Cloud MQTT Payload

- **UART Link (Node 2 -> Node 3):** `921600 bps`, `8N1`, newline-delimited JSON (`\n`) at `10 Hz`.
- **MQTT Motion Topic:** `radar/{device_id}/motion` (QoS 0, published at `5-10 Hz` or on state change)
- **MQTT Status Topic:** `radar/{device_id}/status` (QoS 1, retained LWT `{"online": false}`)

```json
{
  "ts_ms": 184200,
  "node": "rx1",
  "rssi": -46,
  "motion_score": 0.74,
  "state": "MOTION"
}
```

### State Thresholds
- `IDLE`: `motion_score < 0.25`
- `PRESENCE`: `0.25 <= motion_score < 0.60` (breathing / micro-movement)
- `MOTION`: `motion_score >= 0.60` (walking / active movement)
