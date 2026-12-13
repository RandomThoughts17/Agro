# Open / Abliterated Models — Storage: What to Buy & What to Download

Date: 2026-12-12. Prices checked live that evening (Best Buy / B&H / Newegg; no Amazon/Walmart). SSD prices are currently high — re-check before buying. Nothing purchased yet.

## Setup this is for

- Mac: main everyday machine, relatively low RAM.
- Linux (partition on the Windows machine): 64GB RAM + GPU — the heavy-lifting machine for running models. Windows itself not preferred.
- Goal: download open models, keep them backed up, plug the drive in and run/load models from it.
- Preference: **two separate 2TB devices over one 4TB device**, so one device failing does not lose everything. 4TB options kept below for comparison only.

## What "abliterated" means

Abliteration is a weight-editing technique (directional ablation) that removes a model's refusal behaviour — the safety tuning that makes it say "I can't help with that." An abliterated model is the same base model with that refusal direction edited out, so it answers more requests without refusing. It is not a different/better model, and quality can dip slightly versus the original. Community publishers (e.g. huihui-ai on Hugging Face) release abliterated builds of open-weight models, usually as GGUF files for llama.cpp / LM Studio / Ollama.

## What to buy — all options

### Option A (recommended, simplest): two identical 2TB portable SSDs — $818 total

- **SanDisk Extreme Portable SSD V3 2TB** (SDSSDE70-2T00-G25) — **$409.00 each at B&H**, in stock. Two = **$818.00**.
  - https://www.bhphotovideo.com/c/product/1958705-REG/sandisk_sdssde70_2t00_g25_extreme_portable_ssd_v3.html
  - USB-C, USB 3.2 Gen 2x2, rated 2000MB/s. Note: macOS does not support Gen 2x2 20Gbps, so expect ~1000MB/s on the Mac; full speed possible on Linux with a 20Gbps port.
  - Preformatted exFAT (good for Mac + Linux), IP65.
  - One drive = working library, second = mirror/backup copy. Keep the backup unplugged except when syncing.

### Option B (faster working drive, DIY): NVMe + USB4 enclosure + one SanDisk — $863.14 total

- **Samsung 990 2TB internal NVMe** (MZ-V9V2T0B/AM) — **$369.99** sale (list $529.99) at Newegg.
  - https://www.newegg.com/samsung-2tb-990-nvme-2-0/p/N82E16820147923
- **ACASIS 40Gbps M.2 NVMe USB4/Thunderbolt enclosure with cooling fan** — **$84.15** sale (list $99.00), Newegg marketplace, ships from China.
  - https://www.newegg.com/acasis-m-2-ssd-enclosure-hard-drive-enclosure-for-m-2-drive/p/0VN-006R-00086
- DIY drive combined: **$454.14**. In the enclosure expect roughly up to ~2800–3800MB/s on a USB4/Thunderbolt Mac (enclosure-capped, not the drive's internal rating) — much faster than Option A on Mac for ~$45 more.
- Pair with one SanDisk Extreme V3 2TB ($409) as the second copy: **$863.14 total**.
- Downsides: assembly, fan noise, marketplace/China shipping for the enclosure, no single-vendor warranty.

### Option C (prebuilt fast USB4/Thunderbolt 2TB) — only for the working drive

- **Samsung Portable SSD P7 2TB USB4 40Gbps** (MU-PF2T0G/AM) — **$549.99** at Newegg, rated 4000/3800MB/s.
  - https://www.newegg.com/samsung-p7-2tb-usb4-gen-3x2-40-gbps/p/N82E16820147931
- **SanDisk Professional PRO-G40 2TB Thunderbolt 3** — **$539.99** at B&H, rated 3000/2500MB/s, rugged, fanless. Preformatted APFS — reformat to exFAT for Linux sharing.
  - https://www.bhphotovideo.com/c/product/1727972-REG/sandisk_professional_sdps31h_002t_gbcnd_2tb_pro_g40_ssd_thunderbolt.html
- Worth it only for the drive models are loaded from often; not needed for a pure backup copy.

### Option D (cheapest resilient combo): one SSD + 4TB hard drive backup — $663.99 total

- One SanDisk Extreme V3 2TB ($409) as the working drive, plus:
- **WD My Passport 4TB Portable Hard Drive** — **$254.99** at B&H, preformatted exFAT.
  - https://www.bhphotovideo.com/c/product/1802803-REG/wd_wdbrmd0040bgy_wesn_my_passport_with_type.html
- HDD-slow and Micro-USB with adapter, so backup/offline copy only — do not run models from it.

### Option E (4TB single SSD, comparison only — not recommended)

- **Crucial X6 4TB Portable SSD** (CT4000X6SSD9) — **$599.99**, Newegg marketplace, only up to 800MB/s.
  - https://www.newegg.com/crucial-x6-4tb/p/N82E16820156278
- Cheaper than two 2TB SSDs, but slower and a single point of failure — against the two-device preference.

### Excluded

- A $329.99 SanDisk Extreme 2TB on Newegg was excluded: China version, ships from Hong Kong, US warranty does not apply.
- LaCie Rugged Mini SSD 4TB at $349.99 in catalog results was out of stock at Seagate — stale listing, not a real deal.

## How to set the drives up

1. Format both drives **exFAT** so macOS and Linux read/write the same files. Skip proprietary encryption/backup software.
2. Drive 1 = working library (plug in, load/run models). Drive 2 = mirror; keep it unplugged except when syncing, ideally stored separately.
3. Sync after each download batch, e.g. `rsync -avh --progress /Volumes/Models/ /Volumes/Models-Backup/` (adjust mount names per OS).
4. Remember: two copies on two devices protects against device failure, not against deletion/theft/fire — an occasional third copy elsewhere is the full 3-2-1 rule.

## What to download (abliterated models, sized for this setup)

The headline models are server-sized — store them as archive pieces if wanted, but they will not run at home:

| Model | Size | Runs at home? |
|---|---|---|
| Kimi K3.1 Pro abliterated | ~1.56 TB of weight shards | No — nearly fills one 2TB drive; ~2.8T params, API/server only |
| DeepSeek V4.1 Flash 1017 abliterated GGUF | 225 GB (compressed) / 346.5 GB (good build) | Only with ~128–256GB RAM; archive on the 2TB drives for now |
| GLM 5.3 Flash abliterated (FP8) | ~328 GB | No, server-class; GGUF builds exist |

Practical downloads that actually run on the 64GB Linux box (and smaller ones on the Mac):

1. **Huihui Qwen3.8 27B abliterated GGUF** — best practical pick; most-downloaded abliterated build. Files ~9.4GB (IQ3_XXS) to 27.1GB (Q8_0); Q4_K_M is the sweet spot.
   - Repo: `huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF` on Hugging Face.
2. **Gemma 4 26B A4B abliterated** — fast/efficient MoE, ~14–17GB at 4-bit GGUF.
3. **Qwen3.5 9B abliterated** — small model for the low-RAM Mac / 16GB-class machines.
4. Bigger Linux-only builds (70B-class at low quantization) fit in 64GB RAM if GPU VRAM is limited, using CPU+GPU offload in llama.cpp — confirm GPU model/VRAM before choosing exact quantizations.

Example download (Hugging Face CLI):

```bash
hf download huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF --include "*Q4_K_M*"
hf download orcarouter/DeepSeek-V4.1-Flash-1017-abliterated-GGUF   # archive piece, 225–346GB
```

Useful index: https://github.com/Offgrid-Research/awesome-abliterated-models — community list of abliterated checkpoints with GGUF/MLX/FP8 downloads and sizes.

## Open questions

- GPU model and VRAM on the Linux box (decides 27B vs 70B-class quantizations).
- Buy now at these high SSD prices, or watch for a drop?
- Option A (simple pair) vs Option B (faster DIY working drive)?
