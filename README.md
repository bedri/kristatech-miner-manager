# KristaTech Miner Manager

Standalone C++17 / Qt6 desktop fleet manager for external `cpuminer` (CPU) and `ccminer` (CUDA GPU) workers on the KristaTech (`KRISTA` `v2.3.1.0`, Protocol `71009`) ADAM consensus network.

## Features

- **Multi-Engine Support:** Manages both `cpuminer` (`-a adam`, `-t`, `taskset -c`, `--max-temp`) and `ccminer` (`-a adam`, `-d`, `-i`) without shell wrappers.
- **4 Hardened Target Node Types:**
  - **Local Wallet** (reads `~/.kristatech/kristatech.conf` / `%APPDATA%\KristaTech\kristatech.conf` dynamically)
  - **Podman Containers** (`krista-cold-*` auto-discovery with automatic wallet ownership validation/refresh, async `podman start` for stopped containers, `podman unshare nsenter -t <pid> -n`, and automatic stale `netns` detection & reattach on container restart)
  - **Custom / Remote RPC** (normalized `http://` / `https://` JSON-RPC with strict process adoption isolation)
  - **Remote SSH Host** (key-based SSH with `BatchMode=yes`, `--` argument separator, `nohup`/`setsid` + `~/.kristatech-mm/<id>.{pid,log,json}`, buffered `tail -F`, and periodic health/restart monitoring)
- **KRISTA `v2.3.1.0` (KTIP-0015 & KTIP-0016) Protocol Alignment:**
  - Queries `getmininginfo`, `getadamminers`, `getadammininginfo`, `getwalletinfo` (including KTIP-0015 `accrued_rewards` from `rewarddb`), and `getblockchaininfo` asynchronously
  - Supports consolidated `Consensus::UpgradeIndex` (`ModelD`, `ADAM Quorum Enforcement`, `Treasury Governance`, plus backward compatibility with legacy upgrades) and KTIP-0016 v2.3.1 3-tier role separation (`10`-seat ADAM committee = `5` 250-KRISTA `coin_lock` + `5` 0-KRISTA Free Entry `zerocoin_pow` with `150`-entry pool cap; Model D net split `45/35/20` with `M < 25` early-MN LLMQ ramp-in `M/25` into ADAM at `0%` extra inflation; Masternodes up to 35% LLMQ / 10% Passive / 3% PoBLS Coordinator)
  - Surfaces live `getadammininginfo` adaptive Free Entry PoW bit target/window/lease and per-track reward estimates, plus aggregated KTIP-0015 accrued KRISTA balance on the dashboard KPI cards
  - Detects encrypted **Locked Wallets** (`unlocked_until == 0` and log warnings) across target nodes so ADAM puzzle signing or seat registrations are never silently skipped
  - Tracks **Early Seat Renewal Windows** (`<= 240` blocks for 250-KRISTA `coin_lock`, `<= 24` blocks for 0-KRISTA `zerocoin_pow`; short Testnet/Regtest thresholds) and provides confirmed one-click `registerminer` renewal from the Inspector banner
  - Flags unregistered or `ADAM Auto-Register deferred` workers (with optional **Auto-Stop Deferred** toggle) to prevent wasted hashpower
  - Bidirectional **Disable / Enable Internal Gen** (`setgenerate false/true`) to avoid internal + external double-mining
  - Live `nvidia-smi` GPU temperature, power, utilization, and VRAM telemetry
- **Process Lifecycle & Auto-Adopt:**
  - Automatically detects and adopts live `cpuminer`/`ccminer` processes via `/proc` (Linux) or Toolhelp/CIM (Windows)
  - Exponential-backoff auto-restart on unexpected crash
  - Minimizes to System Tray; Quit dialog asks whether to stop managed miners or detach them
- **Bilingual & Themed UI:** Live **English / Türkçe** switching and **Dark / Light** KristaTech palette (`#5576B2` Slate-Blue & `#F5897C` Salmon), with native/Qt file-dialog contrast styling and responsive Wayland table column fitting.

## Security

- `~/.config/KristaTechMinerManager` is created with `0700` permissions; `profiles.json`, temporary `-c` runtime configs, and worker logs use `0600`.
- Local wallet and Podman RPC passwords are read on demand from `.conf` files and are **never** serialized into `profiles.json` (or exported bundles).
- Credentials are passed to `cpuminer`/`ccminer` via `0600` JSON `-c` config files (never on CLI `--userpass`) and redacted in logs.
- All process execution uses direct argument arrays (`QProcess`) with strict worker ID (`^[a-zA-Z0-9_-]{1,64}$`) and SSH target validation, avoiding `sh -c` locally.

## Build, Test & Package

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build -j8
ctest --test-dir build --output-on-failure
```

Run headless smoke test:

```bash
QT_QPA_PLATFORM=offscreen ./build/kristatech-miner-manager --smoke-test
```

Portable container builds using cached local Podman builder images (Linux Qt 6.2.4 `.tar.gz`/`.run` & Windows MinGW Qt 6.8.3 `.zip`):

```bash
./scripts/build_portable_linux.sh
./scripts/build_portable_windows.sh
```

On the first run, each wrapper builds and caches its builder image (`localhost/kmm-linux-builder:ubuntu22.04` or `localhost/kmm-win64-builder:fedora41`) from `scripts/Containerfile.*` so `apt-get`/`dnf` packages are only downloaded once. Subsequent builds reuse the cached image directly (pass `--image-only` to prebuild or `--rebuild-image` to refresh packages). Run the two scripts sequentially on SELinux hosts because both mount the workspace with `:Z`.
