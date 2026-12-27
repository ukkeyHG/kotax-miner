# KotaX Miner (`kotax-miner`)

Official **GhostRider CPU miner** for **KotaX Core (`KTXC`)** — **Dev Fee: 0.00%**.

Based on `cpuminer-opt-gr` by JayDDee, Ausminer & Delgon (forked from `WyvernTKC/cpuminer-gr-avx2`). All legacy obfuscated dev-fee wallet redirects have been completely removed.

---

## Official Links

- **Website**: https://kotaxd.ukkey3.space/
- **Releases (Windows Binaries & Checksums)**: https://github.com/ukkeyHG/kotax-miner/releases/latest
- **KotaX Core Wallet / Node**: https://github.com/ukkeyHG/kotax-core
- **Mining Pool (`ukkey3 Pool`)**: https://pool.ukkey3.space/ (`stratum+tcp://pool.ukkey3.space:4001`)
- **Block Explorer**: https://explorer.ukkey3.space/kotax

> **Antivirus Notice**: Miner programs are frequently flagged as malware by antivirus programs (Windows Defender, ESET, etc.). This is a false positive common to CPU mining software. Always verify downloads with `SHA256SUMS.txt` or inspect and build the source code yourself.

---

## Quick Start

### 1. Pool Mining (Recommended)

Replace `YOUR_KTXC_ADDRESS` with your `K...` address and `.rig1` with any worker name:

```bash
# Windows
kotax-miner.exe -a gr -o stratum+tcp://pool.ukkey3.space:4001 -u YOUR_KTXC_ADDRESS.rig1 -p x

# Linux
./kotax-miner -a gr -o stratum+tcp://pool.ukkey3.space:4001 -u YOUR_KTXC_ADDRESS.rig1 -p x
```

### 2. Solo Mining (Windows, No Python Required)

The `kotax-miner-v1.0.0-win64.zip` release includes `kotax-solo-bridge.exe` (source lives in [`ukkeyHG/kotax-core`](https://github.com/ukkeyHG/kotax-core)):

1. Add `server=1` to `%APPDATA%\KotaXCore\kotax.conf` and restart `kotax-qt.exe`.
   ```powershell
   New-Item -ItemType Directory -Force "$env:APPDATA\KotaXCore" | Out-Null; Set-Content "$env:APPDATA\KotaXCore\kotax.conf" "server=1"
   ```
2. Start the local Stratum bridge:
   ```powershell
   kotax-solo-bridge.exe --network main --host 127.0.0.1 --port 3333
   ```
3. Point `kotax-miner.exe` to the local bridge:
   ```powershell
   kotax-miner.exe -a gr -o stratum+tcp://127.0.0.1:3333 -u YOUR_KTXC_ADDRESS -p x
   ```

### 3. Build on Linux / Ubuntu VPS (Recommended for Best Performance)

Building natively lets `./build.sh` enable optimal instructions for your CPU (AVX2 / VAES):

```bash
sudo apt update && sudo apt install -y \
  build-essential automake autoconf pkg-config \
  libcurl4-openssl-dev libssl-dev libjansson-dev libgmp-dev zlib1g-dev git

git clone https://github.com/ukkeyHG/kotax-miner.git
cd kotax-miner
./build.sh
```

When the build completes, `./kotax-miner` is produced in the repository root.

---

## Requirements

1. A 64-bit x86-64 CPU with at least SSE2 support (AVX / AVX2 / SHA / AVX512 / VAES recommended for higher hashrate). ARM / AArch64 is not supported yet.
2. 64-bit Linux (Ubuntu / Debian / Fedora, etc.) or 64-bit Windows.
3. A Stratum pool supporting `stratum+tcp://` or `stratum+ssl://`, or `kotax-solo-bridge` for local solo mining.

---

## Supported Algorithms

```text
gr    GhostRider (KotaX Core / KTXC)
```

---

## JSON Config Example

You can also pass options via a JSON config file (`-c config.json`):

```json
{
  "algo": "gr",
  "url": "stratum+tcp://pool.ukkey3.space:4001",
  "user": "YOUR_KTXC_ADDRESS.rig1",
  "pass": "x",
  "tune-full": true,
  "tune-config": "tune_config"
}
```

For the full list of CLI flags, run `./kotax-miner --help`.

---

## Tuning

Tuning starts automatically on the first run. If a previous `tune_config` file exists (or `--tune-config=FILE` is specified), it is reused instead. You can override this with `--no-tune` or `--force-tune`.

- On non-AVX2 CPUs, default tuning takes ~69 minutes.
- On AVX2 CPUs, default tuning takes ~155 minutes.

Tuning benchmarks combinations of 1-way, 2-way, and 4-way parallel hashing across the 20 GhostRider Cryptonight variant rotations so the miner makes the most efficient use of your CPU's L3 cache.

---

## GhostRider (GR) Overview

GhostRider combines 15 core algorithms (similar to X16 without SHA) and 6 Cryptonight variants (3 selected per block). Each block runs:

`5 core -> 1 Cryptonight -> 5 core -> 1 Cryptonight -> 5 core -> 1 Cryptonight`

Because Cryptonight variants require between 128 KiB and 2 MiB of scratchpad memory, CPUs with larger L3 cache achieve substantially higher hashrates. Hashrate also fluctuates naturally depending on which 3 Cryptonight variants the current block selects.

---

## Upstream Credits & License

`cpuminer-gr` is a fork of `cpuminer-opt` by JayDDee (forked from `cpuminer-multi` with optimizations from lucas Jones, djm34, Wolf0, pooler, Jeff Garzik, ig0tik3d, elmad, palmd, Optiminer, and Ausminer / Delgon). See `COPYING` for license terms.
