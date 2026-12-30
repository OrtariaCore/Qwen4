<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/lockup-dark.svg"><img src="assets/lockup-light.svg" alt="OrtariaCore" width="340"></picture>

# Qwen4 35B-A3B

**343 tokens per second on an RTX 5090, 209 on an RTX 3090, and it runs on 8 GB cards.**

[Files](https://huggingface.co/OrtariaCore/Qwen4-35B-A3B-GGUF) · [Engine](https://github.com/OrtariaCore/OrtariaCore) · [Speed](#speed) · [Against other engines](#against-other-engines) · [Install](#install) · [Limits](#limits)

</div>

The fastest of the three OrtariaCore models on most cards, and the one for small ones: 8 GB of GPU memory and 16 GB of RAM are enough.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/speed-dark.svg"><img src="assets/speed-light.svg" alt="Writing speed of Qwen4 on eight cards" width="820"></picture>

## Speed

| Card | Prose, tok/s | Code, tok/s | Reading 7K, tok/s | First token |
|---|---:|---:|---:|---:|
| RTX 5090 | **343** (296–372) | **597** (487–673) | 14,010 | 29 ms |
| RTX 4090 | **263** (245–267) | **464** (415–534) | 9,912 | 32 ms |
| RTX 3090 | **209** (200–217) | **343** (317–369) | 5,246 | 52 ms |
| RTX 5070 Ti | **238** (208–260) | **438** (385–581) | 7,749 | 33 ms |
| RTX 5070 | **177** (164–193) | **354** (301–426) | 5,599 | 94 ms |
| RTX 3060 | **92** (86–98) | **154** (147–191) | 1,738 | 287 ms |
| RTX 3070 | **99** (95–107) | **145** (137–154) | 2,688 | 336 ms |
| RTX 4060 Ti 8 GB | **81** (77–84) | **109** (100–119) | 2,090 | 536 ms |

### Longer documents

Reading speed, and the time before the first token of the answer.

| Card | about 15K tokens | about 30K tokens |
|---|---:|---:|
| RTX 5090 | 13,628 (1.1 s) | 13,465 (2.4 s) |
| RTX 4090 | 9,663 (1.6 s) | 9,570 (3.3 s) |
| RTX 3090 | 5,183 (3.0 s) | – |
| RTX 5070 Ti | 7,595 (2.1 s) | 7,461 (4.3 s) |
| RTX 5070 | 5,501 (2.9 s) | 5,442 (5.9 s) |
| RTX 3060 | 1,927 (8.2 s) | 1,925 (16.6 s) |
| RTX 3070 | 2,697 (5.8 s) | – |
| RTX 4060 Ti 8 GB | 2,924 (5.4 s) | – |

## Memory, power and answers

| Card | GPU memory, peak | RAM of the server, peak | Power, highest seen | Right answers, of 20 |
|---|---:|---:|---:|---:|
| RTX 5090 | 18,493 MiB | 13,439 MiB | 505 W | 17 (French 4/6, maths 8/8, code 5/6) |
| RTX 4090 | 18,421 MiB | 13,479 MiB | 373 W | 17 (French 4/6, maths 8/8, code 5/6) |
| RTX 3090 | 18,233 MiB | 13,536 MiB | 348 W | not run |
| RTX 5070 Ti | 15,637 MiB | 13,450 MiB | 283 W | 17 (French 4/6, maths 8/8, code 5/6) |
| RTX 5070 | 11,551 MiB | 25,173 MiB | 219 W | 18 (French 5/6, maths 8/8, code 5/6) |
| RTX 3060 | 11,662 MiB | 13,950 MiB | 169 W | 19 (French 6/6, maths 8/8, code 5/6) |
| RTX 3070 | 7,564 MiB | 21,222 MiB | 160 W | 19 (French 6/6, maths 8/8, code 5/6) |
| RTX 4060 Ti 8 GB | 7,642 MiB | 14,071 MiB | 157 W | 17 (French 4/6, maths 8/8, code 5/6) |

The context is 262,144 tokens on 24 GB and more, 32,768 on 12 and 16 GB, 16,384 on 8 GB. All the experts are on the card from 16 GB on. The server uses the RAM it finds: with 16 GB in the computer, part of the model is read from the disk.

On an RTX 3090, a document of 240,763 tokens was read in 55 seconds, and the fact hidden in it was found.

## Against other engines

Measured on one RTX 3090 with part of its memory taken, to stand for smaller cards. **A real small card is slower.** Same weights, same texts, same seeds, 24 GiB of RAM, temperature 1, six answers a kind.

| Memory left | Engine | Prose, tok/s | Code, tok/s | OrtariaCore, prose / code |
|---|---|---:|---:|---:|
| 24 GB | llama.cpp, MTP | 130 | 198 | **215 / 347** |
| 16 GB | Strata 0.2.44, DFlash2 | 174 | 303 | **215 / 347** |
| 12 GB | Strata 0.2.44, DFlash2 | 120 | 187 | **164 / 302** |
| 8 GB | Strata 0.2.44, DFlash2 | 81 | 116 | **148 / 226** |

Reading, in a later run:

| Memory left | Document | OrtariaCore, tok/s | Strata 0.2.44, tok/s |
|---|---|---:|---:|
| 16 GB | new, about 7,300 tokens | **5,172** | 3,986 |
| 16 GB | 32K tokens, already used | 5,003 | **5,645** |
| 8 GB | new, about 7,300 tokens | **4,908** | 3,369 |
| 8 GB | 16K tokens, already used | 4,958 | **5,378** |

Strata reads the longer document faster. At 12 GB, and in a second run at 8 GB, some of its answers were abnormally slow on our machine: we do not count those reading runs. This is one computer, not a ranking.

### With little RAM

Same simulated cards, new documents of about 7,300 tokens. With 11 GiB of RAM, a table of the model stays on the disk, and the disk sets the reading speed.

| Memory left | Reading, 24 GiB of RAM | Reading, 11 GiB of RAM | Prose / code, 24 GiB | Prose / code, 11 GiB |
|---|---:|---:|---:|---:|
| 24 GB | 5,271 | 3,395 | 213 / 344 | 208 / 349 |
| 16 GB | 5,172 | 3,568 | 211 / 341 | 199 / 329 |
| 12 GB | 5,059 | 3,086 | 172 / 311 | 168 / 305 |
| 8 GB | 4,996 | 3,010 | 154 / 220 | 151 / 219 |

## Install

**The easy way.** The application looks at your card, advises a model, downloads it and starts it.

[![Download for Windows](https://img.shields.io/badge/Download_for_Windows-002FA7?style=for-the-badge)](https://github.com/OrtariaCore/OrtariaCore/releases/latest/download/OrtariaCore-Windows.exe) [![Terminal version for Windows](https://img.shields.io/badge/Terminal_version_for_Windows-060608?style=for-the-badge)](https://github.com/OrtariaCore/OrtariaCore/releases/latest/download/OrtariaCore-Terminal-Windows.exe)

Open the file, and OrtariaCore installs itself for your account, without administrator rights. The files are not signed yet, so Windows may show a warning. **Windows is a test version: its engine has never run on a graphics card there.**

Or with one command:

```bash
# Linux
curl -fsSL https://github.com/OrtariaCore/OrtariaCore/releases/latest/download/install.sh | sh
```

```powershell
# Windows, PowerShell
irm https://github.com/OrtariaCore/OrtariaCore/releases/latest/download/install.ps1 | iex
```

`install-app.sh` and `install-app.ps1` install the version with a window. All the figures of this page come from Linux.

**By hand**, on Linux, with the CUDA toolkit 13 and an NVIDIA driver 580 or newer:

```bash
git clone https://github.com/OrtariaCore/OrtariaCore
cd OrtariaCore
make cuda-rtx

hf download OrtariaCore/Qwen4-35B-A3B-GGUF --local-dir models/qwen4      # 27.8 GB
./scripts/serve-qwen4-auto.sh models/qwen4/Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-00001-of-00002.gguf 8080
```

The OpenAI-compatible API is then at `http://127.0.0.1:8080/v1`.


## Limits

- **Compressed to about 3 bits.** It is not the full-precision model.
- **Not bit-identical to llama.cpp.** On 192 positions, the first choice was the same 95.8 % of the time with 24 GB and 94.8 % with 8 GB (mean KL divergence 0.018 and 0.020). Rounding may explain a good part of it; we have not proved it.
- On the 20 questions it made mistakes in French on most cards (4 to 6 right of 6).
- One request at a time, on one card.
- Text only in these measurements.
- Radeon: the code is written, and has never run on a real card.

## How it was measured

- 28 and 29 December 2026, Linux, one request at a time, through the HTTP API. Temperature 1, top_p 0.95, thinking off, with the DFlash2 draft model.
- Tables give the median, with the slowest and the fastest answer in brackets. Six answers for each kind of text, two on the RTX 3090. Nothing was discarded.
- Each document was read once. The 7K figure is the median of three documents, one on the RTX 3090.
- The cards other than the RTX 3090 were rented, each in a different computer: the differences between two cards also come from the processor, the RAM and the bus.
- The 20 questions are ours, checked by a program, at temperature 0. They are too few to rank models: they show that a card gives sound answers.
- The published engine has small fixes made after most of these runs.

All the figures, in one file: [`results.json`](results.json).

### The computers

| Card | Processor | RAM seen by the system | Bus to the card, measured | Power limit | Driver |
|---|---|---:|---:|---:|---|
| RTX 5090 | AMD Ryzen 7 7800X3D 8-Core Processor | 31 GB | 47.5 GB/s | 500 W | 580.178.04 |
| RTX 4090 | Xeon® E5-2695 v4 | 129 GB | 10.5 GB/s | 370 W | 610.57.04 |
| RTX 3090 | our own computer | – | PCIe 4.0 x16 | 350 W | – |
| RTX 5070 Ti | AMD Ryzen 5 9600X 6-Core Processor | 31 GB | 55.1 GB/s | 300 W | 595.91.07 |
| RTX 5070 | AMD Ryzen 5 9600X 6-Core Processor | 31 GB | 27.5 GB/s | 250 W | 615.71.09 |
| RTX 3060 | AMD Ryzen Threadripper 1950X 16-Core Processor | 16 GB | 6.3 GB/s | 170 W | 595.99.02 |
| RTX 3070 | Core™ i7-6700 | 32 GB | 11.5 GB/s | 160 W | 595.99.02 |
| RTX 4060 Ti 8 GB | Core™ i3-10100 | 16 GB | 6.1 GB/s | 160 W | 615.71.09 |

## Credits

[Qwen](https://huggingface.co/Qwen/Qwen4-35B-A3B) (model), [ISTA-DASLab](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) (GSQ-RCO weights), [Unsloth](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) (second file), [RadixArk](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2) (draft model), [Strata](https://github.com/Niko1221/Strata) (MIT, one idea of ours comes from it), and [ds4](https://github.com/antirez/ds4) by Salvatore Sanfilippo and contributors, the project our engine is built on.

Model files: Apache 2.0. Engine: MIT.
