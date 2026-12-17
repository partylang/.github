<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/partylang/party/main/docs/assets/org-banner-dark.svg">
    <img src="https://raw.githubusercontent.com/partylang/party/main/docs/assets/org-banner-light.svg" alt="Party: we compile Python straight to ARM64 assembly. 9.4 times the speed of Python on average, 5.0 times PyTorch on the CPU, 2.3 times NumPy, 266 times PyYAML. NumPy, PyTorch and YAML programs run on it unchanged." width="100%">
  </picture>
</div>

<p align="center">
  <a href="https://github.com/partylang/party"><img src="https://img.shields.io/badge/Party-the%20compiler-7000a3?style=for-the-badge&logo=github&logoColor=white" alt="Party, the compiler"></a>
  <a href="https://github.com/partylang/mode"><img src="https://img.shields.io/badge/Mode-the%20editor-e81ca2?style=for-the-badge&logo=github&logoColor=white" alt="Mode, the editor"></a>
  <a href="https://discord.gg/vk8fCCYk2M"><img src="https://img.shields.io/badge/Discord-join%20the%20party-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join the Discord server"></a>
  <a href="https://github.com/partylang/party/blob/main/docs/performance.md"><img src="https://img.shields.io/badge/speed-9.4%C3%97%20CPython-111111?style=for-the-badge" alt="9.4 times the speed of CPython"></a>
  <a href="https://github.com/partylang/party/blob/main/docs/README.md"><img src="https://img.shields.io/badge/docs-read-0ea5e9?style=for-the-badge" alt="Documentation"></a>
  <a href="https://github.com/partylang/party/blob/main/docs/conversion.md"><img src="https://img.shields.io/badge/status-tracked%20in%20the%20open-2ea44f?style=for-the-badge" alt="Conversion status"></a>
</p>

---

## Who we are

We are building **Party**, a compiler that turns Python into native ARM64
binaries. No interpreter in the output, no bytecode, no annotations required.
The runtime library is written in Python and compiled by Party itself.

Most "fast Python" comes with an asterisk. Ours comes with a script: every
number we publish is printed by a file in the repository, next to a check that
the compiled program printed exactly what CPython printed.

Party is a [Camouflage Networks](https://camouflagenetworks.com/party) project,
open source under the MIT licence; Mode is under the GPL 3.

## Repositories

| Repository | Stars | What it does |
|---|---:|---|
| [**party**](https://github.com/partylang/party) | [![stars](https://img.shields.io/github/stars/partylang/party?style=flat-square&color=facc15)](https://github.com/partylang/party/stargazers) | The compiler, and the cups. `party app.py` gives you a binary of any Python program; `python3 -m party.cups app.py` runs a NumPy, PyTorch or YAML program on Party's own versions of them. [Download](https://github.com/partylang/party-downloads) |
| [**mode**](https://github.com/partylang/mode) | [![stars](https://img.shields.io/github/stars/partylang/mode?style=flat-square&color=facc15)](https://github.com/partylang/mode/stargazers) | The editor. It shows what became machine code and races your program against CPython, with a notebook that compiles your loops. [Download](https://github.com/partylang/mode-downloads) |

## NumPy, PyTorch and YAML, without changing your program

A **cup** is Party's own version of a library: the same interface, on our own
engine and hand-written ARM64 assembly. Your program still says `import torch`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/partylang/party/main/docs/assets/cups-dark.svg">
  <img src="https://raw.githubusercontent.com/partylang/party/main/docs/assets/cups-light.svg" alt="Bar chart of 15 programs: party.torch is 2.8 to 7.1 times as fast as PyTorch, party.numpy 1.1 to 4.5 times as fast as NumPy" width="100%">
</picture>

- **5.0×** PyTorch on the CPU, over five whole programs. Hugging Face's `transformers` runs the real GPT-2 on it and writes the same text.
- **2.3×** NumPy, over ten whole programs.
- **266×** PyYAML loading 100 KB, and **32×** its C library.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/partylang/party/main/docs/assets/yaml-dark.svg">
  <img src="https://raw.githubusercontent.com/partylang/party/main/docs/assets/yaml-light.svg" alt="Loading 100 KB of YAML takes PyYAML 75 ms, its C library 8.9 ms and party.yaml 0.28 ms" width="100%">
</picture>

## Race it yourself, in Mode

[![A race in Mode, in real time: 17 times faster than CPython, and confetti](https://raw.githubusercontent.com/partylang/mode/main/media/readme/race.gif)](https://github.com/partylang/mode)

## Compiled programs

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/partylang/party/main/docs/assets/speed-dark.svg">
  <img src="https://raw.githubusercontent.com/partylang/party/main/docs/assets/speed-light.svg" alt="Bar chart of 13 benchmarks: Party binaries run 2.0 to 34.1 times faster than CPython" width="100%">
</picture>

- **34.1×** on float arithmetic, **28.4×** on a tight integer loop, **17.3×** on recursion.
- **9.4×** geometric mean over 13 benchmarks, against CPython 3.15.2.
- **403×** on training a transformer written in plain Python: 400 s becomes 991 ms, where the same model in PyTorch takes 1.11 s.
- **1.5 MB** of memory where CPython needs about 14 MB.
- **322 ms to 16 ms** for an endpoint of a FastAPI service, with its analytics compiled.
- **2.0×** on sorting. We print the weak ones too.

## The pipeline

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/partylang/party/main/docs/assets/pipeline-dark.svg">
  <img src="https://raw.githubusercontent.com/partylang/party/main/docs/assets/pipeline-light.svg" alt="app.py is parsed, lowered to a typed IR, given registers, emitted as ARM64 assembly and linked into a binary" width="100%">
</picture>

## How we work

- **Measured, not claimed.** `bench/run.py` runs every benchmark under CPython and as a Party binary and compares the output.
- **Checked against CPython.** Every test program must print what CPython prints, exit the way CPython exits, and free its memory.
- **No silent differences.** What Party cannot compile is a compile error with a line number, never a program that quietly does something else. The known differences are [written down](https://github.com/partylang/party/blob/main/docs/differences.md).
- **Progress in the open.** [Conversion status](https://github.com/partylang/party/blob/main/docs/conversion.md) counts how much of Python is converted and what comes next.

---

<p align="center">
  <img src="https://raw.githubusercontent.com/partylang/.github/main/profile/icon.svg" alt="The Party icon: a party popper" width="64">
</p>

<p align="center">
  <sub>If a number is on this page, a script in the repository printed it.</sub>
</p>

<p align="center">
  <sub>© 2026 <a href="https://camouflagenetworks.com">Camouflage Networks, Inc.</a> · Party is released under the <a href="https://github.com/partylang/party/blob/main/LICENSE">MIT licence</a></sub>
</p>
