# Node hardware specs -- context for fleet design

Working note: kept out of the default branch, stripped before merge. Host names
and LAN addresses deliberately omitted.

Nodes are labelled by a **fingerprint: the last 4 hex digits of the onboard
Ethernet MAC**. The wired MAC is burned in; Wi-Fi MACs can be randomized, and
BIOS serials on self-built boards are often placeholders. Both collectors now emit
it as `id`, in lower case, and `scripts/fleet-inventory.sh` names each collected
file by it (`inventory/3e81.json`), so the labels here are lower case too.

Two Windows nodes are profiled, `a7b4` and `3e81`. Three Apple Silicon machines and
a Pi are reported and not yet collected.

## Side by side

| | a7b4 | 3e81 |
|---|---|---|
| Collected | 2026-12-10T02:33:58Z | 2026-12-10T02:51:42Z |
| OS | Windows 11 Home, build 26300 | Windows 11 Home, build 26300 |
| CPU | Ryzen 7 7700, 8c/16t | Ryzen 5 7600, 6c/12t, AVX-512 |
| RAM | 15.2 GB: 1 x 16 GB DDR5, single channel, 6000 MT/s | 15.1 GB: 2 x 8 GB DDR5, dual channel, 6000 MT/s |
| RAM bandwidth | ~48 GB/s | ~96 GB/s |
| dGPU | RTX 3060 Ti, 8192 MiB, compute 8.6 | RTX 4060, 8188 MiB, compute 8.9 |
| VRAM bandwidth | 448 GB/s | 272 GB/s |
| GPU driver | 610.88 | 610.88 |
| iGPU | AMD Radeon (Raphael) | AMD Radeon (Raphael) |
| C: | NTFS, 930.4 GB, 220.8 GB free | NTFS, 464.7 GB, 125.6 GB free |
| D: | ReFS Dev Drive, 63.9 GB, 62.3 GB free | ReFS Dev Drive, 63.9 GB, 44.9 GB free |
| Wired | Realtek 2.5GbE, disconnected | Realtek 1GbE, disconnected |
| Active link | Realtek 8852BE Wi-Fi 6, 1.2 Gbps | Intel AC 3168 Wi-Fi, 433.3 Mbps |
| Board | not recorded | ASRock B650M-C, 4 DIMM slots, 128 GB max |
| PSU | MSI MPG A850GS PCIE5 (850 W), all cables kept | unknown |
| Case clearance | room for a full-length card (owner) | unknown |
| LLM runtimes | none | ollama 0.40.16, six models |

What the comparison says:

- **a7b4 has the faster card for inference.** Same 8 GB, 1.6x the bandwidth. Nothing
  has been measured there yet, so that is on paper.
- **3e81 has the faster system memory**, which matters whenever a model spills.
- **Both route over Wi-Fi beside an idle wired port.**
- **a7b4 is the box to build up.** Its power supply takes anything up to a 350 W
  card. 3e81's is unknown, and it can be read only off the unit.

## Node a7b4 (Windows)

Source: `scripts/inventory.ps1`. Raw output lives in the gitignored `inventory/` on
that node. It predates the `id` field, so re-collect there (see *Next on a7b4*).

- **Single-channel memory.** One DIMM halves system-RAM bandwidth, the ceiling for
  any CPU/hybrid offload.
- **iGPU can drive the desktop**, freeing the full 8 GB of the 3060 Ti for weights.
- **No LLM work has been done here.**

## Node 3e81 (Windows) -- where the ollama work was done

Source: `inventory/3e81.json` on that node. Zotac RTX 4060, PCIe Gen4 x8, 115 W
default / 130 W max power limit.

Re-measured 2026-12-09 on ollama 0.40.16, warm (second of two generations), q8_0 KV
cache, flash attention on:

| Model | Window | `ollama ps` size | Placement | tok/s |
|---|---|---|---|---|
| `qwen3:8b` | 16384 | 6.3 GB | 100% GPU | 48.5 |
| `qwen3-agent:4b` | 32768 | 5.3 GB | 100% GPU | 84.0 |
| `qwen3-agent64:4b` | 65536 | 8.6 GB | 74% GPU | 47.2 |
| `qwen2.5vl:7b` | 16384 | 6.2 GB | 86% GPU | 44.2 |
| `qwen2.5-coder:7b` | 16384 | 5.0 GB | 100% GPU | 54.6 |

These match the figures recorded in November (49, 84.7, 46.9) within 2%. Findings
from that review that the committed docs do not yet reflect:

- **The vision model is not fully resident at the pinned 16384.** The 54.8 tok/s and
  "100% GPU" recorded for `qwen2.5vl:7b` were taken at 4096. At 16384 it spills 14%
  and loses about a fifth of its speed.
- **The SSH fallback does not start the server after a reboot with nobody logged in
  at the console.** `Start-ScheduledTask` on `\dotfiles\Serve ollama` is a no-op
  then: the task's principal is `Interactive`, and there is no interactive session
  to run it in. The profile hook in `source/windows/profile.ps1` makes the same
  call. Workaround in an SSH session: run `ollama serve` directly.
- **The "0.91-1.05 of ceiling" calibration divides by loaded size**, where the
  estimate formula divides by pull size. On pull size the four models span 0.73 to
  1.12, so "use 0.9" is looser than `docs/llm-cluster.md` states.
- **Model sizes written as GB in the notes are GiB.** `qwen3:8b` is 5.23 GB on
  disk, 4.87 GiB.
- **The display had moved to the 4060** between 2026-11-27 and 2026-12-09, costing
  VRAM. Moved back to the board output on 2026-12-09; the card idles at 27 MiB.

## Resolved: the profile b0a855c removed

b0a855c removed a profile (Ryzen 7 7700, 3060 Ti 8 GB at 8.6, 15.2 GB in one
DDR5-6000 DIMM) and said it was wrong about CPU, GPU and memory. **It was not
wrong. It describes a7b4.** The session that removed it was running on 3e81 and
took the profile to be a description of that machine. So the commit message, and
the "none of that was right" passage in 3e81's local sizing note, are the mistaken
part. Reword the commit message before this branch merges.

## Next on a7b4

The branch carries everything needed: the recipes, `bin\llm-verify.ps1`,
`bin\llm-probe.ps1` and `docs/verify-local-llm.md`.

1. **Display on the iGPU first.** `nvidia-smi` should show `memory.used` in the tens
   of MiB with the desktop up.
2. **Re-collect**, from Git Bash so the file is UTF-8 and named by id:
   `scripts/fleet-inventory.sh a7b4:local`. Done when `inventory/a7b4.json` exists.
3. **Install:** `bin\install.ps1 ollama`. It needs the Dev Drive at `D:`, which is
   already there, and 54 GB free now that the set includes `gpt-oss:20b` (25.6 GB of
   weights, about twice that while pulling). It registers a logon task; an agent harness
   may refuse to create one, in which case run that step by hand.
4. **Measure the same five rows as the table above**, the same way: prompt
   `Write a 200 word explanation of how a hash map works.`, `num_predict` 300,
   `think` false, two generations per model, keep the second, then read
   `/api/ps` for size and placement. `qwen2.5-coder:7b` is not in the recipe's
   default set; pull it only if the fifth row is wanted.
5. **Run `bin\llm-verify.ps1`** and keep its output.
6. **Record** the numbers in `inventory/a7b4-llm-sizing.md` on that node and the
   five-row table here.

Expect about 1.6x the 3e81 figures on the rows that sit fully on the card, and less
than 3e81 on the `qwen3-agent64:4b` row, where a quarter of the model runs from
single-channel system RAM. If either expectation fails, that is the finding.

## Upgrade analysis (2026-12-09)

The goal as stated: both boxes able to run a large model at once, one agent each.
Splitting one model across the two stays closed, as in `docs/llm-cluster.md`.

Target models beyond what fits today: `gpt-oss:20b` (12.85 GiB) and
`qwen3:30b-a3b` (about 18.6 GiB), both mixture-of-experts. Neither has been run.

Two numbers on a card buy different things. **VRAM decides what fits**: 8 GB holds
the small models with a one-file agent window, 16 GB holds them with a multi-file
window and holds `gpt-oss:20b`, 24 GB holds `qwen3:30b-a3b` whole. **Bandwidth
decides tokens per second**: 272 GB/s is the 4060, 448 the 3060 Ti and 5060 Ti,
about 900 the 5070 Ti and 3090.

US prices checked 2026-12-09, from trackers and listings on different days:

| Item | Price | Note |
|---|---|---|
| RTX 5060 Ti 16 GB | ~$800 new | 448 GB/s, 180 W |
| RTX 5070 Ti 16 GB | ~$1,400-1,500 new | 896 GB/s, 300 W |
| RTX 3090 24 GB | ~$1,600 used, eBay median | 936 GB/s, 350 W, no warranty |
| DDR5-6000 2 x 32 GB | ~$1,000-1,300 | the November note's $55-90 for 2 x 16 GB is long gone |

Attributed to a memory shortage, and rising for months rather than for the season.

Where the discussion landed:

- **Buy nothing yet.** a7b4 is unmeasured, nothing above 8B has been run on either
  box, and the two are not yet working together.
- **A card before memory.** At these prices one 64 GB kit costs more than a 16 GB
  card, and only the card raises speed.
- **If a card, the 5070 Ti over a used 3090** for a7b4: the same speed class, new,
  for less. The 3090's one advantage is holding the 30B model whole.
- **If memory, one 2 x 32 GB kit for a7b4 first**, with its freed 16 GB stick tried
  in 3e81 beside the 2 x 8 GB (8+8 on one channel, 16 on the other). Three mixed
  sticks will probably not hold 6000 MT/s and need a memory test.
- **A hand-me-down exists.** If a7b4 gets a new card, its 3060 Ti would raise 3e81
  from 272 to 448 GB/s, power supply permitting.

The rule for buying: a task that is actually done keeps failing or is too slow, and
a measurement says which of the two numbers is the cause.

## `gpt-oss:20b` on 3e81 (2026-12-09)

Run in hybrid mode on the hardware as it is: 8 GB card, 16 GB RAM. `think: "low"`,
warm figures.

| Window | Loaded | On GPU | tok/s | Free RAM |
|---|---|---|---|---|
| 16384 | 13.10 GiB | 43% | 34.8 | 3.4 GB |
| 32768 | 13.13 GiB | 41% | 33.9 | 3.3 GB |
| 65536 | 13.19 GiB | 38% | 33.1 | 3.0 GB |

- A 13,567-token prompt was read in 14.9 s (912 tok/s); an identical repeat was served
  from cache.
- `bin\llm-probe.ps1` got a structured tool call.
- The pull took 26.9 GiB of `D:` for 12.85 GiB of weights and left 19.8 GiB free.
  ReFS had not returned the difference when next checked.
- ollama used about 6.1 GiB of the card, not the full 8.

What it changed: the notes' "needs 32 GB RAM" for this model was wrong, and so was
the expectation that a hybrid model reads an agent-sized prompt slowly. The case for
more RAM now rests on `qwen3:30b-a3b` alone. Now in the recipe's default set, so
a7b4 gets it; measure the same three rows there, where the RAM-side share runs on a
single memory module.

Not tested: output quality, and a real task through a harness. The recipe now
derives `gpt-oss-agent:20b` at 65536 for harness use.
`qwen2.5-coder:7b` was removed from 3e81 the same day.

## `qwen3.5:4b` on 3e81 (2026-12-10)

| Model | Window | Loaded | On GPU | tok/s |
|---|---|---|---|---|
| `qwen3:4b` | 32768 | 4.91 GiB | 100% | 83.9 |
| `qwen3:4b` | 65536 | 7.96 GiB | 74% | 47.1 |
| `qwen3.5:4b` | 32768 | 3.47 GiB | 100% | 74.2 |
| `qwen3.5:4b` | 65536 | 4.16 GiB | 100% | 74.2 |
| `qwen3.5:4b` | 131072 | 6.23 GiB | 88% | 68.6 |
| `qwen3.5:4b` | 262144 | 9.87 GiB | 52% | 21.7 |

A 26K-token prompt: 8.5 s on `qwen3.5:4b`, 13.0 s on `qwen3:4b`. Both return
structured tool calls. `qwen3.5:4b` also takes image input, untested.

So the recipe's 4B is now `qwen3.5:4b`, and its agent models are
`qwen3.5-agent:4b` (65536) and `qwen3.5-agent128:4b` (131072), replacing
`qwen3-agent:4b` and `qwen3-agent64:4b`. `bin\claude-local.ps1`, `bin\llm-verify.ps1`
and the Pi recipe default to the new names. On a7b4, the measurement rows to take
are therefore `qwen3:8b`, `qwen3.5-agent:4b`, `qwen3.5-agent128:4b`, `qwen2.5vl:7b`
and `gpt-oss-agent:20b`; the five-row table for 3e81 earlier in this note is the
older set.

Also seen: Qwen3.5 has a 9B (6.6 GB, likely to spill at 16384 on 8 GB) and a
35B-A3B, and a Qwen4-35B-A3B was released in early December 2026. The 35B models are
22-24 GB by third-party reports, so they are what a RAM or GPU upgrade would be for.
None of those were measured.
