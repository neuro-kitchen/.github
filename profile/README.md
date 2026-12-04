## 🧠🍳 neuro-kitchen

**Research software you can read, run and trust.**

neuro-kitchen is a growing open-source toolkit for research: signal processing and spike sorting,
image analysis for histology, statistics and figures, and data conversion. The apps share one frame
and work with the agents you already use. Everything is free and open source: MIT or Apache-2.0.

🌐 **[neuro-kitchen.github.io](https://neuro-kitchen.github.io)**

### 🥘 What's on the menu

**Released: install them today**

| Project | What it does | Install |
|---|---|---|
| [**dsp-kitchen**](https://github.com/neuro-kitchen/dsp-kitchen) ![dsp-kitchen’s latest release](https://img.shields.io/github/v/release/neuro-kitchen/dsp-kitchen?label=) | Signal processing and spike sorting on any GPU or the CPU: desktop app, Python, Rust, command line and lab server. [Docs](https://neuro-kitchen.github.io/dsp-kitchen/) · [Try it](https://neuro-kitchen.github.io/dsp-kitchen/viewer/) | `pip install dspk` |
| [**lucem**](https://github.com/neuro-kitchen/lucem) ![lucem’s latest release](https://img.shields.io/github/v/release/neuro-kitchen/lucem?label=) | Histology and microscopy on any GPU or the CPU: look at slides and volumes, find and classify cells, measure. [Docs](https://neuro-kitchen.github.io/lucem/) · [Try it](https://neuro-kitchen.github.io/lucem/viewer/) | `pip install lucem` |

**In development: no release yet**

| Project | What it does |
|---|---|
| [**garnish**](https://github.com/neuro-kitchen/garnish) *(coming soon)* | Statistics checked against SciPy and statsmodels, and figures you can reopen and change |
| [**neuro-convert**](https://github.com/neuro-kitchen/neuro-convert) *(coming soon)* | Convert recordings (TDT, SpikeGLX, Intan, Open Ephys, Blackrock, Neuralynx) to NWB, and check the copy against the source |
| [**kitchen-orchestrate**](https://github.com/neuro-kitchen/kitchen-orchestrate) *(coming soon)* | Keep a lab's projects and data in order, and run chains of the tools over them |

**What the apps are built on**

| Project | What it does | Install |
|---|---|---|
| [**kitchen**](https://github.com/neuro-kitchen/kitchen) ![kitchen’s latest release](https://img.shields.io/github/v/release/neuro-kitchen/kitchen?label=) | One look, one frame and one list of actions for every app | `cargo add kitchen-ui` |
| [**kitchen-compute**](https://github.com/neuro-kitchen/kitchen-compute) ![kitchen-compute’s latest release](https://img.shields.io/github/v/release/neuro-kitchen/kitchen-compute?label=) | Chooses the GPU or the CPU while a program runs, and manages its memory | `cargo add kitchen-compute` |
| [**kitchen-math**](https://github.com/neuro-kitchen/kitchen-math) ![kitchen-math’s latest release](https://img.shields.io/github/v/release/neuro-kitchen/kitchen-math?label=) | Shared math on the GPU: statistics, linear algebra, clustering, FFT | `cargo add kitchen-math` |
| [**neuro-io**](https://github.com/neuro-kitchen/neuro-io) ![neuro-io’s latest release](https://img.shields.io/github/v/release/neuro-kitchen/neuro-io?label=) | Reads and writes electrophysiology recordings, including NWB and Zarr | `cargo add neuro-io` |
| [**kitchen-template**](https://github.com/neuro-kitchen/kitchen-template) ![kitchen-template’s latest release](https://img.shields.io/github/v/release/neuro-kitchen/kitchen-template?label=) | The starting point for a new app | |

<!-- Keep this list in sync with src/data/tools.ts in neuro-kitchen.github.io. -->

### 🧩 One frame, many tools

- **Any GPU, or the CPU:** the heavy work is written once in CubeCL and runs on Vulkan, Metal,
  CUDA or ROCm, or on the CPU, from the app, Python or the command line.
- **One list of actions:** menus, keys, search and agents use the same commands, so none drifts.
- **Agents you already use:** the apps serve their actions to agents over MCP and run your own
  agent in their chat. No API keys in the apps; every action an agent takes is shown and recorded.
- **An episodic memory of the work:** a timeline of what you and the agent did, and where each
  result came from.

Some of these are still in progress; the [website](https://neuro-kitchen.github.io/#platform)
says which.

### 💖 Support the work

If these tools help your research:

- ⭐ **Star** the repos you use, so other researchers can find them
- 💖 **[Sponsor on GitHub](https://github.com/sponsors/neuro-kitchen)**, one-time or monthly
- 📄 **Cite** the software in your papers (each repo has a "Cite this repository" button)
- 🏛️ **Labs and institutions:** need an invoice? Open an issue or get in touch

### 🤝 Get involved

Bug reports, feature ideas, and pull requests are welcome. See the
[contributing guide](https://github.com/neuro-kitchen/.github/blob/main/CONTRIBUTING.md) to get started,
join the [discussions](https://github.com/orgs/neuro-kitchen/discussions), or chat on
[Discord](https://discord.gg/BSNxQrhVJ8).
