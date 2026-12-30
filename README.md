# Apex Miner — PearlHash V3 GPU Miner (NVIDIA RTX 40-Series, Linux x86_64)

**Apex Miner** is a closed-source, zero-dependency Linux GPU miner built specifically for **NVIDIA Ada Lovelace (RTX 40-series)** graphics cards mining **PearlHash V3**.

## Key Features

- **Higher Real Pool-Side Payouts**: Engineered for maximum pool-side effective hashrate with sub-second block switching (`< 0.6s` vs `~10s` cold startup on competing miners), minimizing stale/dead time on every new block.
- **Zero CUDA Toolkit Dependency**: Ships as a single self-contained Linux x86_64 binary (`libcuda.so.1` from your standard NVIDIA driver is all you need — no CUDA Toolkit installation required).
- **Full RTX 40-Series Support**: Native support for RTX 4060, 4060 Ti, 4070, 4070 Super, 4070 Ti, 4070 Ti Super, 4080, 4080 Super, and 4090 across stock and power-limited rigs.
- **Automatic Power-Profile Tuning**: `--mode auto` automatically adapts to stock TDP (`high`) or power-capped (`low-power`) rigs.
- **Zero-Friction 30-Second Onboarding**: Run `./apex-miner` with no arguments to launch the built-in guided setup wizard—choose from the **Top 5 verified PearlHash V3 pools** (default: **Peryn.ai** with PPS+ 2% or PPLNS 1%, plus **Kryptex**, **2Miners**, **HeroMiners**, **K1Pool**) or any **Custom Pool**, select your payout/fee scheme, enter your wallet, and start mining immediately. Settings auto-save to `apex-miner.conf` for instant 1-click relaunch.
- **Native TLS Stratum & Failover**: Built-in `stratum+ssl://` and `stratum+tcp://` with automatic lowest-latency relay discovery and `--backup-pool` failover.
- **HiveOS / RaveOS / mmpos Ready**: Built-in local HTTP JSON stats API (`http://127.0.0.1:4068/stats`) and ready-to-install HiveOS Custom Miner package (supports all built-in pool presets directly in the HiveOS Pool URL field).

## Performance vs SRBMiner-Multi 3.9.9 (Pool-Side Effective TH/s)

Measured head-to-head on Linux x86_64 across standard 60-second PearlHash V3 blocks (difficulty $2^{45}$, stock TDP). **Net Payout Gain** is calculated **after** dev fees (`Apex Miner v1.0.0`: `3.0%` launch promo vs `SRBMiner-Multi 3.9.9`: `2.0%`). Real-world pools with faster job refreshes (`30–45s`) see even larger gains due to sub-second block switching.

| GPU (Stock TDP) | SRBMiner 3.9.9 Pool-Eff TH/s (`2%` fee) | Apex Miner v1.0.0 Pool-Eff TH/s (`3%` promo) | Raw Pool Gain | Net Payout Gain (After Fees) |
| :--- | :---: | :---: | :---: | :---: |
| **RTX 4090 (450W)** | 296.6 | **314.5** | +6.1% | **+5.0%** |
| **RTX 4080 Super (320W)** | 191.2 | **206.2** | +7.8% | **+6.7%** |
| **RTX 4080 (320W)** | 174.5 | **203.4** | +16.5% | **+15.3%** |
| **RTX 4070 Ti Super (285W)** | 160.9 | **180.1** | +11.9% | **+10.7%** |
| **RTX 4070 Ti (285W)** | 142.7 | **163.2** | +14.3% | **+13.2%** |
| **RTX 4070 Super (220W)** | 126.9 | **143.4** | +13.0% | **+11.9%** |
| **RTX 4070 (200W)** | 111.9 | **119.8** | +7.0% | **+6.0%** |
| **RTX 4060 Ti (165W)** | 78.1 | **89.6** | +14.8% | **+13.6%** |
| **RTX 4060 (115W)** | 55.1 | **61.7** | +12.1% | **+10.9%** |

*Power-limited rig highlights (after fees): RTX 4070 Ti Super (200W PL) **+11.0%**, RTX 4070 Ti (200W PL) **+8.7%**, RTX 4060 Ti (130W PL) **+6.9%**, RTX 4090 (350W PL) **+6.2%**, RTX 4070 (140W PL) **+4.7%**.*

## Requirements

- Linux x86_64 (Ubuntu 20.04+, Debian 11+, HiveOS, RaveOS, mmpos)
- NVIDIA Linux Driver `>= 535.xx` (CUDA Toolkit **not** required)
- NVIDIA GeForce RTX 40-series GPU (Ada Lovelace / SM 8.9)

## Quick Start (Linux)

### Option 1: Interactive 30-Second Guided Setup (Easiest)

```bash
curl -fsSLO https://github.com/EH-a0/apex-miner/releases/download/v1.0.0/apex-miner-v1.0.0-linux-x86_64.tar.gz
tar -xzf apex-miner-v1.0.0-linux-x86_64.tar.gz
cd apex-miner-v1.0.0
./apex-miner
```

On first run, Apex Miner launches a clean 4-step wizard to select your pool, payout/fee option, wallet, worker, and power profile, saves `apex-miner.conf`, and starts mining right away. Next time, simply run `./apex-miner` to launch immediately (or `./apex-miner --setup` to change settings).

### Option 2: Direct Command-Line Launch

```bash
# Default: Peryn.ai (Auto Lowest-Latency SSL, PPS+ 2.0% fee)
./apex-miner --pool peryn --wallet <YOUR_PEARL_WALLET> --worker rig01

# Peryn.ai PPLNS (1.0% pool fee — automatically configures mode=pplns)
./apex-miner --pool peryn-pplns --wallet <YOUR_PEARL_WALLET> --worker rig01

# Kryptex Pool (PPS+ 3.0% or SOLO 1.0% — auto-applies solo: prefix in SOLO mode)
./apex-miner --pool kryptex --wallet <YOUR_PEARL_WALLET> --worker rig01
./apex-miner --pool kryptex-solo --wallet <YOUR_PEARL_WALLET> --worker rig01

# Any Custom Pool
./apex-miner --pool stratum+ssl://pool.example.com:3443 --wallet <YOUR_PEARL_WALLET> --worker rig01
```

### Built-In Verified Top 5 Mining Pools (+ Custom Pool)

Run `./apex-miner --list-pools` at any time to view all presets and regional endpoints (all fees & schemes verified against each pool's official documentation):

| # | Mining Pool | Official Payout / Fee Options | Preset Shorthands (`--pool`) | Protocol & Regions |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Peryn.ai** *(Default)* | **PPS+** (`2.0%` fee, default, 2h payouts from 1 PEARL; `$PEARL` or BEP-20 USDT) · **PPLNS** (`1.0%` fee, `mode=pplns`; Founding Miners `0%` PPLNS / `0.5%` PPS+) | `peryn`, `peryn-pplns`, `peryn-tcp`, `peryn-pplns-tcp` | SSL `:3443` / TCP `:3333` (17 global relays) |
| **2** | **Kryptex Pool** | **PPS+** (`3.0%` fee, zero tx fee, PRL or BTC/USDT auto-convert) · **SOLO** (`1.0%` fee, auto `solo:`) | `kryptex`, `kryptex-solo`, `kryptex-eu`, `kryptex-us`, `kryptex-sg`, `kryptex-hk`, `kryptex-br`, `kryptex-ae`, `kryptex-ru` | SSL `:8048` / TCP `:7048` (8 regions) |
| **3** | **2Miners** | **PPLNS** (`1.0%` fee, 2h payouts from 1 PRL; PRL, BTC `bc1`, or TON `UQ`) · **SOLO** (`1.5%` fee) | `2miners`, `2miners-pplns`, `2miners-solo`, `2miners-eu`, `2miners-us`, `2miners-asia` | SSL `:11818`/`:11919` / TCP `:1818`/`:1919` (EU / US / Asia) |
| **4** | **HeroMiners** | **PPS+** (`1.0%` fee, hourly payouts, fee-free BTC/XMR conversion) · **SOLO** (`1.0%` fee, auto `solo:`) | `herominers`, `herominers-solo`, `herominers-de`, `herominers-fr`, `herominers-fi`, `herominers-ru`, `herominers-us`, `herominers-us2`, `herominers-us3`, `herominers-br`, `herominers-sg`, `herominers-hk`, `herominers-jp` | SSL & TCP `:1200` (11 global regions) |
| **5** | **K1Pool** | **FPPS** (`1.0%` fee) · **SOLO** (`1.0%` fee) *(requires K1Pool `Kr...` account wallet)* | `k1pool`, `k1pool-fpps`, `k1pool-solo`, `k1pool-eu`, `k1pool-us`, `k1pool-cn` | FPPS SSL/TCP `:3360`; SOLO TCP `:3362` (EU / US / CN) |
| **6** | **Custom Pool** | Any pool scheme (`--pass` / `--payout`) | `stratum+ssl://host:port` or `stratum+tcp://host:port` | SSL or TCP |

### Command-Line Options

| Option | Description | Default |
| :--- | :--- | :--- |
| `--setup` | Launch interactive 4-step setup wizard and save `apex-miner.conf` | — |
| `--list-pools` | Display all built-in verified pools, payout modes, and regional presets | — |
| `-c, --config <file>` | Load settings from a config file | `./apex-miner.conf` |
| `-o, --pool <preset\|url>` | Built-in pool preset (`peryn`, `peryn-pplns`, `kryptex`, `2miners`, `herominers`, `k1pool`, `k1pool-solo`, etc.) or custom URL | `peryn` |
| `--payout <scheme>` | Payout mode override (`pps+`, `pplns`, `fpps`, `solo`) | pool default |
| `-b, --backup-pool <url>` | Failover pool URL (may be repeated) | — |
| `-u, --wallet <addr>` | Pearl wallet address | — |
| `-w, --worker <name>` | Worker name | `rig01` |
| `-p, --pass <pass>` | Pool password or mode flag (e.g. `mode=pplns`) | `x` |
| `-d, --devices <ids>` | Comma-separated GPU indices or `all` | `all` |
| `-m, --mode <mode>` | `auto`, `high`, or `low-power` | `auto` |
| `--api-port <port>` | Local HTTP JSON API port (`0` disables) | `4068` |
| `--api-bind <ip>` | Local HTTP JSON API bind IP | `127.0.0.1` |
| `--no-telemetry` | Disable anonymous aggregate version/GPU-model stats | enabled |
| `--version` | Print version and exit | — |
| `-h, --help` | Show help message | — |

## HiveOS Custom Miner Setup

1. Create or edit a Flight Sheet → Coin: `PEARL` → Miner: `Custom`.
2. Set **Installation URL** to:
   ```text
   https://github.com/EH-a0/apex-miner/releases/download/v1.0.0/apex-miner-v1.0.0-hiveos.tar.gz
   ```
3. Set **Hash algorithm** to `pearlhash`, **Wallet and worker template** to `%WAL%.%WORKER_NAME%`, and **Pool URL** to any built-in preset (`peryn`, `peryn-pplns`, `kryptex`, `kryptex-solo`, `2miners`, `2miners-solo`, `herominers`, `herominers-solo`, `k1pool`, `k1pool-solo`) or any custom `stratum+ssl://` / `stratum+tcp://` endpoint.
4. Optional **Extra config arguments**: `--mode auto` (or `--mode low-power` for power-capped rigs).

## Dev Fee & Privacy

- **Launch Promotional Period**: **3.0%** dev fee.
- **Standard Rate**: **5.0%** dev fee (after the promotional period ends).
- The active dev fee rate is displayed transparently at startup and via the local `/stats` HTTP API.
- **Update Checks & Privacy**: Apex Miner performs lightweight update checks to verify version compatibility and ensure continued mining stability—helping protect rigs from unexpected downtime, stalled hashing, or rejected shares after network or pool changes. By default, this check includes only anonymous aggregate telemetry (miner version, GPU model count, and OS type such as HiveOS or Linux) to guide hardware support and reliability improvements. **No wallet addresses, worker names, pool URLs, IP addresses, or persistent machine IDs are ever collected or stored.** Pass `--no-telemetry` at any time to disable telemetry while keeping standard version checks active.

## Verification

Verify every release archive against `SHA256SUMS.txt` included in the release assets:

```bash
sha256sum -c SHA256SUMS.txt
```
