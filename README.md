# How deep can your machine go? 🛗

A one-page field guide to running open-weight LLMs locally, on a Mac, a shared-memory mini PC, or a
gaming GPU.

**Live page:** https://niznik-dev.github.io/local-llm-elevator/

Models are drawn as floors in an elevator shaft: small models sit near the surface and the giants
are far below. Every machine's elevator only goes so deep, and its **stop** marks where it runs out of
memory. The shaft's built-in stops are reference machines (Macs and mini PCs in Unified mode, graphics cards in VRAM mode); add your own in two steps:

1. **Pick a memory type:** Unified or GPU VRAM (the **?** explains the difference).
2. **Pick a preset or type your own amount:** 🍎 Macs or a mini PC (Strix Halo, DGX Spark) for unified, 🎮 gaming cards for VRAM. Press
   Enter or ↓ to ride down to your stop; **Clear** removes it.

| Mode | Enter | Usable estimate |
|---|---|---|
| **Unified** | Total RAM on Apple Silicon or another shared-memory machine (AMD Strix Halo, NVIDIA DGX Spark) | ~67% (≤36GB) or ~75%, leaving room for the OS and a few apps |
| **GPU VRAM** | A dedicated GPU's VRAM, summed across cards (presets: RX 9060 XT 8GB, RTX 5070 12GB, RX 9070 XT 16GB, RTX 3090 24GB, RTX 5090 32GB, with a 1× / 2× / 4× card count; counts a card isn't usually combined at are greyed out) | ~90%, after driver and display overhead |

VRAM mode assumes the whole model fits on the GPU. Partial offload to system RAM (llama.cpp layer
splitting, MoE experts on CPU) is out of scope.

At ground level the elevator waits in the lobby of a cutaway RobCo-ish tower, with a pneumatic tube
up to the rider's second-floor office. Below the grass the shaft digs through soil, an aquifer,
stratified rock, and finally the mantle, where the car starts to shake.

Once you've set a stop, the elevator parks there and everything deeper dims, so you can see at a
glance what's out of reach. The rider's shirt and your stop take the vendor's color when you pick a
GPU preset (NVIDIA green, AMD red) and stay orange otherwise.

A money-green **hardware value** box floats above the floor tracker: the US price of the preset you
picked (times the card count), or, for a typed amount, an estimate from the cheapest preset's $/GB.
GPU picks add a small line estimating the rest of the machine (PC, workstation, or server, by card
count). Hover it for where the number comes from.

## What's on each floor

| Field | Meaning |
|---|---|
| **Q4 / Q8 memory** | Approximate weight footprint at 4-bit and 8-bit quantization |
| **Models** | Notable open-weight releases at that size (see "Adding and retiring models"), linked to Hugging Face |
| **Fit pills** | The smallest reference machine that holds the Q4 / Q8 weights. Unified mode names Macs and mini PCs; VRAM mode names card setups with their total VRAM. Setups with equal room take turns. Past a single Mac, clustered 512GB Studios (Thunderbolt 5 RDMA, macOS 26.2+) appear as dashed *theoretical* pills |
| **Cheapest option** | The least expensive setup that holds the Q4 weights at default limits, within the current memory mode (a card isn't compared to a whole computer). GPU setups rank by cards plus host machine and show both, e.g. `$2,400 + ~$2,000 for the PC`; Mac clusters are marked theoretical. Mac minis compete here too (they get no stops or pills); when one wins, the line also names the tracked MacBook that reaches the same floor, and its price |
| **🏢 Data center** | How many 80GB H100s or ~180GB B200s hold the 8-bit (FP8) weights, at 90% usable per card (minimums, not deployment-shaped counts) |
| **Comparable Claude model** | The Claude tier you'd reach for on the same kind of task (not a claim of equal performance) |
| **Comparable ChatGPT model** | The same idea for OpenAI's API tiers (GPT-6 Luna, GPT-6.1 Terra, GPT-6.2 Sol, GPT-6.3 Astra) |
| **💾 Lookup memory** | Some models (Qwen4, DeepSeek V4.1 Flash) pair a backbone with a large lookup table such as DeepSeek's Engram. Each token reads only a few of its rows, so it needn't sit in GPU memory: spare RAM or even the SSD will do. Floors place these models by **backbone only**, the minimum that must fit in GPU-like memory, and a 💾 note gives the table's size, which is mostly a disk-space cost |
| **Popularity** | A rough three-step signal from OpenRouter token usage and Hugging Face downloads (thresholds below). A model released in the past 30 days shows a glinting **NEW** gem instead, until it has a month of usage to judge |
| **📖 Open data** | The weights, training data, and training recipe are all public, so the model could in principle be rebuilt from scratch (`"openData": true`). Derivatives of an open model, like a compressed version, don't get it |
| **Alpha Site (rifts)** | Off the numbered floors, like Stargate's off-world bases. A model built to run at 2 or 3 bits (trained that way, not squeezed down after training) is a hologram of its original, placed by its own memory footprint. Its gate lights one chevron per bit and links back to the original floor. Shown by default; **Hide 2-bit sites** in *Reading the shaft* hides them (remembered per browser) |
| **Gem** | Decoration. It's a mine shaft, so gems get roughly pricier the deeper you go (quartz to red diamond, then antimatter). They say nothing about the model |

Reference stops are shown for 24, 48, and 64GB 16-inch MacBook Pros (💻; no Airs, which have no fan for long runs), and 128 / 256 / 512GB Mac Studios (🤍 🩶 🖤), plus 128GB Strix Halo (❤️) and DGX Spark (💚) mini PCs, which take turns with the 128GB Studio in the fit pills. In VRAM mode those stops swap out for one per GPU preset, plus a stop for every multi-card count the selector allows (2× RX 9070 XT; 2× and 4× RTX 3090 and 5090), and one 8× RTX 5090 🔥 stop that's deliberately left out of the picker. A
**solid** box is the last floor that fits; a **dashed** box is the recommended stop if you want to keep
other apps open.

### Popularity thresholds

Rough and open to change (last audited December 18, 2026). "Combined" means the official Hugging Face repo's
30-day downloads plus those of its quantized derivatives (`base_model:quantized:<repo>`).

| Signal | When |
|---|---|
| ▮▮▮ 3 | About 10M+ combined downloads a month, **or** a spot in OpenRouter's weekly top 10 by tokens |
| ▮▮ 2 | Anything between |
| ▮ 1 | Under about 100K combined, and not in OpenRouter's top 10 |

Judgment can override a borderline case; note why in the commit.

### Adding and retiring models

- **Add:** released in the past 6 months and Popularity 2 or higher (or too new to judge, in which case it glints NEW).
- **Retire:** a model older than 6 months goes only when its floor has newer alternatives, so no floor empties out.
  A model can also go earlier when something better replaces it or it underperforms in our own testing.

## Rules of thumb

- **Weights:** about 0.6GB per billion parameters at 4-bit, about 1.1GB at 8-bit. Leave room for
  context and the OS on top of that.
- **Mixture-of-experts:** an MoE model needs memory for *all* its parameters but runs at the speed of
  the few active per token.
- **Shared-memory caps:** on a Mac, the GPU can use roughly two-thirds to three-quarters of unified
  memory by default; raise it with `sudo sysctl iogpu.wired_limit_mb=<MB>` (resets on reboot). Strix
  Halo sets the GPU's share in the BIOS or AMD's Variable Graphics Memory; DGX Spark has no fixed split.
- **The VRAM wall:** a discrete card has no cap to raise. What's on the card is what you get, minus a
  little for the driver and display.

## Usage

No build step and no dependencies. Open `index.html` in a browser:

```sh
open index.html
```

The page loads fonts from Google Fonts and otherwise works offline.

## Updating the data

All model and device data lives in a JSON block inside `index.html`:

| Key | Holds |
|---|---|
| `"levels"` | Each floor: size, Q4/Q8 memory, models, comparable Claude and ChatGPT models, gem |
| `"devices"` | Reference Mac stops: usable / raised GPU memory, `price`, and an optional `cluster` list of theoretical Thunderbolt 5 cluster sizes (pills and cheapest line only, no stops) |
| `"minis"` | Unified mini PCs (Strix Halo, DGX Spark): usable memory, `icon`, `price` |
| `"macMinis"` | Mac minis for the cheapest-option line only: `chip`, `ram`, `usable` (copied from the same-size MacBook), `price` |
| `"gpus"` | VRAM presets: `vendor` (`nvidia` or `amd`) for the dot and shirt color, `price` per card, `max` cards (with a `why` tooltip for greyed-out counts), `rigStops`, and an optional `showoff` count |
| `"hosts"` | Rough cost of the machine around 1, 2, 4, or 8 GPUs (PC, workstation, server) |
| `"datacenter"` | Cards for the 🏢 line, with a `url` for each name's link |
| `"labs"` | Each lab's country as a two-letter code (`"Mistral": "FR"`), shown as a flag emoji with the country name as a tooltip. Use `"EU"` only for a multi-country EU project, not an EU-based company |
| `"labNotes"` | An optional warning about a lab, shown as a 🚩 chip beside the lab name on every model from it: a short `label` and a `note` for the hover text |
| `"licenses"` | Each license once: optional `url`, a one-line `note` of its restrictions (shown as the chip's tooltip), and a `level`: `"caution"` (yellow 💰: conditions for large companies or model-access sellers, or terms you can't read) or `"danger"` (red ⛔: restricts ordinary use, e.g. non-commercial). An optional `icon` overrides the default 💰 or ⛔. Each model names its license with `"license"` |
| `"rifts"` | Lower-bit editions of a model on a deeper floor (e.g. NVIDIA's 2-bit Bolt): `from` (the original model's `name`), `bits`, `mem` / `memLabel`, `use`, `slide`, `hf`. Each one appears as a hologram card at the depth its memory reaches, named Alpha Site, Beta Site, … in data order (append new ones; don't reorder) |

To add a model, append it to the matching level's `models` array with a `"released"` date (`YYYY-MM-DD`, the Hugging Face repo's creation date works); the card shows its release month (full date on hover), and the NEW glint and its expiry follow from it. For a model with a lookup table, place it
by its backbone and add `"lookup": {"kind": "Engram", "params": "~20B", "q4": 11}` (table size in parameters
and approximate GB at Q4); to change the memory budget
assumptions, edit `appsReserveGB` and `contextReserveGB`. Prices are US prices as of November 2026
(street prices for GPUs); add `"priceEst": true` to mark one as a rough estimate. Bump `"updated"`
when you do.

## Caveats

Memory figures are approximate and vary by quant format and runtime. The 64GB MacBook Pro stop uses a measured
value: Metal reports about 52GB (~81%) usable by the GPU by default on a 64GB M5 Max; other sizes use the ~67% / ~75%
estimate. Running a lookup table from disk was
checked on one model (Qwen4 on a 32GB Mac, short prompts); long prompts read more of the table, so very long
contexts may slow down when it isn't in RAM. Check each model card before you
download 400GB of weights.

## License

[MIT](LICENSE) © 2026 Mattie Niznik
