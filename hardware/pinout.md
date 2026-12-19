# Hardware Pinout & Bench Notes (Option B)

## Reserved / Do-Not-Use Pins (`ESP32-S3-N16R8`)
- `GPIO33`–`GPIO37`: Internal Octal PSRAM/Flash lines (do not connect externally)
- `GPIO0`, `GPIO3`, `GPIO45`, `GPIO46`: Boot strapping pins
- `GPIO43` (`U0TXD`), `GPIO44` (`U0RXD`), `GPIO19`/`GPIO20` (USB): Keep clear for flashing & logs

## Node 1 — `ROLE_TX`
- Radio-only transmitter (no external peripherals wired).

## Node 2 — `ROLE_RX_LOGGER`
| Signal | ESP32-S3 Pin | Target |
| :--- | :--- | :--- |
| MicroSD `CS` | `GPIO10` | `MICRO-SD-PTL` `CS` |
| MicroSD `MOSI` | `GPIO11` | `MICRO-SD-PTL` `MOSI` |
| MicroSD `SCK` | `GPIO12` | `MICRO-SD-PTL` `SCK` |
| MicroSD `MISO` | `GPIO13` | `MICRO-SD-PTL` `MISO` |
| MicroSD `VCC` | `5V` (USB bench) | `MICRO-SD-PTL` `VCC` (verify regulator chip) |
| `UART1 TX` | `GPIO17` | Node 3 `GPIO18` (`RX`) |
| `UART1 RX` | `GPIO18` | Node 3 `GPIO17` (`TX`) |
| `GND` | `GND` | MicroSD `GND` + Node 3 `GND` |

## Node 3 — `ROLE_GATEWAY`
| Signal | ESP32-S3 Pin | Target |
| :--- | :--- | :--- |
| `UART1 RX` | `GPIO18` | Node 2 `GPIO17` (`TX`) |
| `UART1 TX` | `GPIO17` | Node 2 `GPIO18` (`RX`) |
| `GND` | `GND` | Node 2 `GND` |

## Power & Bench Safety Notes
- Bring up firmware over **USB 5 V** first before introducing LiPo batteries.
- Basic `PK4056` lacks load-sharing: disconnect the ESP32 load while charging via USB-C.
- Never wire a raw 3.7 V–4.2 V LiPo cell to the `3V3` pin.
- Check whether `ESP32-S3` uses an `AMS1117-3.3` regulator; if so, use a low-dropout 3.3 V regulator (`MCP1700-3302E` / `HT7333`) for battery-powered runs.
