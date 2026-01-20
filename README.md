# NetTrinity

NetTrinity is an **open-source, cross-platform** continuous Internet speed + quality test tool inspired by StarTrinity CST.

It provides:
- **CLI** (live table + JSON output)
- **GUI** (simple dashboard/table)
- **Client + server** design so you can run tests against **your own endpoint** (recommended for consistent, repeatable results)

Supported targets:
- Windows
- Linux
- macOS
- FreeBSD

## Metrics (matching your screenshot)
Each sample includes:
- **State** (OK/WARN/FAIL/ERROR)
- **Download (Rx)** throughput (Mbps)
- **Upload (Tx)** throughput (Mbps)
- **Rx packet loss** (%)
- **Tx packet loss** (%)
- **RTT (ping)** (ms)
- **Rx loss burst length** (max consecutive lost packets)
- **Tx loss burst length** (max consecutive lost packets)
- **Rx instant jitter** (ms)
- **Tx instant jitter** (ms)
- **Rx RFC3550 jitter** (ms)
- **Tx RFC3550 jitter** (ms)

### Notes about jitter math
- *Instant jitter* is computed from the deviation of packet inter-arrival time from the expected packet interval.
- *RFC3550 jitter* is computed using the classic RTP smoothing formula: `J = J + (|D| - J)/16`.

## Quickstart

### 1) Install

Python 3.11+

```bash
cd nettrinity
python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate
pip install -U pip
pip install -e .
```

GUI optional:

```bash
pip install -e .[gui]
```

### 2) Run the test server (on a VPS or LAN box)

```bash
python -m nettrinity_server --http 0.0.0.0:8080 --udp 0.0.0.0:9000
```

Open firewall:
- TCP 8080
- UDP 9000

### 3) Run the CLI client

```bash
nettrinity run --server http://YOUR_SERVER:8080 --udp-port 9000
```

JSON lines output (for logging / Grafana / ELK):

```bash
nettrinity run --server http://YOUR_SERVER:8080 --udp-port 9000 --json
```

### 4) Run the GUI

```bash
nettrinity gui --server http://YOUR_SERVER:8080 --udp-port 9000
```

## Configuration

You can pass flags or use a TOML config file.

Example `nettrinity.toml`:

```toml
[server]
base_url = "http://127.0.0.1:8080"
udp_port = 9000

[test]
interval_sec = 2.0
ping_count = 5
udp_packet_count = 100
udp_interval_ms = 20
http_download_bytes = 15000000
http_upload_bytes = 8000000

[thresholds.warn]
rtt_ms = 80
loss_pct = 1.0
jitter_ms = 20

[thresholds.fail]
rtt_ms = 200
loss_pct = 5.0
jitter_ms = 60
```

Run:

```bash
nettrinity run --config nettrinity.toml
```

## Packaging (optional)

You can package binaries with PyInstaller on each target OS.

Example:
```bash
pip install pyinstaller
pyinstaller -n nettrinity --onefile -m nettrinity.cli
```

GUI build:
```bash
pyinstaller -n nettrinity-gui --onefile -m nettrinity.gui
```

## Disclaimer
This is a starter project and a reference implementation.
For Internet-scale measurement, you typically want multiple test servers and good capacity planning.
