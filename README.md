# Veil Mining Hub

A web hub to make Veil mining as **copy/paste** as possible.

Live: <https://mining.veil-info.org>

Includes:

- **Command Builder** (pool + algo + OS → ready-to-run command)
- **Mining Difficulty Charts** (reads `./data/difficulty.json`, linked from the header and the hero stats)
- **Mining Software** downloads + build notes for all three algos
- **Solo Mining** support via stratum proxy

Pages:

- `index.html` — Mining Hub (command builder + software + downloads)
- `difficulty.html` — Difficulty charts
- `data/difficulty.json` — Chart data (populated by GitHub Actions)

---

## Features

### Command Builder

Supports Veil mining across all three PoW algorithms:

- **RandomX** (CPU) — yadaminers + pool-pay + OreForge
- **ProgPoW** (GPU) — yadaminers + The Miners Haven
- **SHA256D** (GPU + CPU) — yadaminers

Generates a full command line with correct endpoint/ports, algo flags, OS-specific binary name, and pool specific username formats. Veil-Miner uses its single `-P` URL format, the rest use `-o -u -p`.

### Difficulty Charts

Loads `./data/difficulty.json` and plots historical difficulty for RandomX, ProgPoW, and SHA256D. The front page shows current values plus 30-day sparklines that link straight to the full charts.

---

## Block Reward Split

Veil uses a triple PoW model — 50% of the daily block reward is split across:

| Algorithm | Share |
|-----------|-------|
| ProgPoW   | 35%   |
| RandomX   | 10%   |
| SHA256D   | 5%    |

---

## Pools

### yadaminers.pl (Multi-algo)

Pool: <https://veil.yadaminers.pl/>

- Accepts sv (stealth) and bv (basecoin) addresses · Password: `x`

| Algorithm | Endpoint |
|-----------|----------|
| SHA256D   | `stratum+tcp://veil.yadaminers.pl:3333` |
| ProgPoW   | `stratum+tcp://veil.yadaminers.pl:3334` |
| RandomX   | `stratum+tcp://veil.yadaminers.pl:3335` |

### pool-pay (RandomX only)

Pool: <https://veil.pool-pay.com/>

- Algorithm: `rx/veil` · Password: `x`
- Basecoin (bv1q) address only, sv addresses will not work
- Worker names: `wallet_address+worker_name`

| Port    | Connection |
|---------|------------|
| `4334` | TLS |
| `4333` | Plain TCP |

### OreForge (RandomX)

Pool: <https://veilrx.oreforge.org/>

- Endpoint: `stratum+tcp://mine.oreforge.org:3334`
- Algorithm: `rx/veil` · Password: `x`
- Basecoin (bv1q) address only, sv addresses will not work
- Worker names: `wallet_address.worker_name`. Never use `+`, the pool answers it with a 10 minute ban

### The Miners Haven (ProgPoW only)

Pool: <https://theminershaven.org/coins/veil/>

- Password: `x` · 2% fee · 10 VEIL minimum payout
- Use a basecoin (bv1q) address
- Worker names: `wallet_address.worker_name`

| Mode | Endpoint |
|------|----------|
| PPLNS | `stratum+tcp://theminershaven.org:3851` |
| Solo  | `stratum+tcp://theminershaven.org:3861` |

---

## Mining Software

### ProgPoW — GPU

- **Veil-Miner v1.1.3**: <https://github.com/ohcee/Veil-Miner/releases/tag/v1.1.3>
  Prebuilt for Windows, Linux, HiveOS, and macOS (Apple Silicon CPU mining).
  NVIDIA GTX 900 series through RTX 5090 in one binary, AMD/Intel via OpenCL.
  Ships a HiveOS custom miner package (miner name `veilminer`, algo `progpow-veil`).
- **T-Rex** (NVIDIA): <https://github.com/trexminer/t-rex/releases>
- **WildRig Multi 0.40.6** (AMD): <https://github.com/andru-kun/wildrig-multi/releases/tag/0.40.6>
  Use 0.40.6 specifically — later versions may not work with ProgPoW-Veil.

### RandomX — CPU

- **Veil-Miner-CPU rc2** (testing): <https://github.com/ohcee/Veil-Miner-CPU/releases/tag/v6.25.0-veil-rc2>
  Prebuilt binaries for Windows, Linux, and macOS (x64 + arm64). XMRig stripped down to
  mine Veil only — rx/veil, no dev fee. macOS arm64 confirmed mining live; Windows and
  Linux testers wanted.
- **xmrig-veil**: <https://github.com/ohcee/xmrig-veil>
  Source build. Standard XMRig does **not** support the VEIL RandomX variant.

### SHA256D — GPU + CPU

- **Veil-Miner-SHA v0.1.9**: <https://github.com/ohcee/Veil-Miner-SHA/releases/tag/v0.1.9>
  Prebuilt GPU miner, NVIDIA (Windows, Linux) and AMD (Linux). No dev fee.
- **cpuminer-opt-veil**: <https://github.com/Rakni1988/cpuminer-opt-veil>
  CPU, source build required. Run it with `-a sha256dv`.

### Solo Mining — Stratum Proxy

- **veil-node-stratum-proxy v3.0.2**: <https://github.com/ohcee/veil-node-stratum-proxy/releases/tag/v3.0.2>
  Prebuilt for Linux, macOS (Apple Silicon), and Windows. Serves all three algorithms.
  For SHA256D start it with `--algos sha256d --subscribe-algo sha256d --sha256d-wire cpuminer`.

Goal: strong public pools **and** encourage solo mining for decentralization.

---

## Difficulty Data Format

`data/difficulty.json` is populated automatically by GitHub Actions from the Veil explorer API.

Expected format:

```json
{
  "updated": "2025-12-16T22:18:57Z",
  "source": "https://explorer-api.veil-project.com/api/BlockchainInfo",
  "randomx": [{"t":"...","d":0.0123}],
  "progpow":  [{"t":"...","d":33.1}],
  "sha256d":  [{"t":"...","d":420.0}]
}
```

---

## Contributing

PRs welcome for:

- Adding more pools (with verified ports / endpoints)
- Improving miner compatibility notes
- Adding known-good mining software (with tested versions)
- Improving visuals / UX
