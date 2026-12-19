# System Architecture

## Topology: Isolated Radar + UART Gateway (3-Node)

1. **Node 1 (`ROLE_TX`)**
   - Radio: Wi-Fi promiscuous/injection mode on **Channel 1 (HT20)**.
   - Function: Broadcasts fixed-rate 802.11n frames at **100 Hz**.

2. **Node 2 (`ROLE_RX_LOGGER`)**
   - Radio: Wi-Fi CSI callback mode on **Channel 1 (HT20)**, filtered by Node 1 MAC address.
   - Storage: Buffers `csi_record_t` frames in 8 MB PSRAM ring buffer and flushes to **MicroSD (SPI)** at 100 Hz (~14.6 KB/s).
   - Edge DSP: Computes sliding-window subcarrier amplitude variance (1.0 s window) and outputs JSON lines over **UART1 (921600 baud)** at **10 Hz**.

3. **Node 3 (`ROLE_GATEWAY`)**
   - Radio: Wi-Fi STA connected to private home router (internet uplink).
   - Function: Parses UART1 JSON frames from Node 2 and publishes to cloud MQTT broker over TLS (`mqtts://`).
