# Node hardware specs -- context for fleet design

Working note: kept out of the default branch, stripped before merge. Host names
and LAN addresses deliberately omitted.

Nodes are labelled by a **fingerprint: the last 4 hex digits of the onboard
Ethernet MAC**. The wired MAC is burned in; Wi-Fi MACs can be randomized, and
BIOS serials on self-built boards are often placeholders.

## Node A7B4 (Windows)

Source: `scripts/inventory.ps1`, collected 2026-12-10T02:33:58Z (schema 1). Raw
output lives in the gitignored `inventory/`.

| Part | Value |
|---|---|
| OS | Windows 11 Home, build 26300 |
| CPU | AMD Ryzen 7 7700, 8 cores / 16 threads, 3801 MHz reported max, virtualization on |
| RAM | 15.2 GB usable, **1 module populated**: one 16 GB DDR5 DIMM (slot `DIMM 1`), rated 4800 MT/s, configured 6000 MT/s |
| dGPU | NVIDIA GeForce RTX 3060 Ti, 8192 MiB VRAM, compute capability 8.6, driver 610.88 |
| iGPU | AMD Radeon (Raphael), 512 MiB reserved |
| C: | NTFS, 930.4 GB, 220.8 GB free |
| D: | ReFS Dev Drive `dev`, 63.9 GB, 62.3 GB free |
| Wired | Realtek 2.5GbE -- **disconnected** |
| Active link | Realtek 8852BE Wi-Fi 6, 1.2 Gbps |
| Runtimes on PATH | none of ollama / lms / llama-server / llama-cli / rpc-server; python3, uv present |

Design-relevant:

- **Single-channel memory.** One DIMM halves system-RAM bandwidth, the ceiling
  for any CPU/hybrid offload. A matched second DIMM is the highest-value upgrade:
  dual channel and 32 GB at once.
- **iGPU can drive the desktop**, freeing the full 8 GB of the 3060 Ti for weights.
- **2.5GbE is idle.** Irrelevant to single-node inference; matters for weight
  transfer and any clustering.
- **No LLM work has been done here.** The ollama recipe was developed and
  measured on a different Windows node (below).

## Node ???? (Windows) -- where the ollama work was done

Fingerprint not yet collected. Hardware not inventoried in this note.

Measured there (from 7b348d9):

- 8B model holds 4K, 8K and 16K context at 100% GPU with identical throughput;
  32K reaches 8.2 GB, spills to 22%/78% CPU/GPU and loses ~40% speed. So that
  node also has an 8 GB-class card.
- Bandwidth efficiency factor measured 0.91-1.05 across four 2.9-5.3 GB models.
- First generation after a cold load reported 12 tok/s against a true warm 49.
- Pulling the 17.1 GB default model set peaked at 29.5 GB on a ReFS Dev Drive.

## Open question: the profile b0a855c removed

b0a855c removed a profile (Ryzen 7 7700, 3060 Ti 8 GB at 8.6, 15.2 GB in one
DDR5-6000 DIMM) and said it was wrong about CPU, GPU and memory. That profile
matches node A7B4 exactly, so it was probably taken from this box -- which would
make the "wrong" claim mistaken. Unresolved until the other node is inventoried;
settle it before rewriting that commit message.
