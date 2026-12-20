<div align="center">

# Awesome Microduck & DuckBuddy 🦆

**A curated guide to the open-source bipedal robot duck ecosystem — projects, RL training stack, community policy hub, hardware replication and onboard tooling.**

<p>
  <a href="README.zh-CN.md">简体中文</a> | <b>English</b>
</p>

<p>
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-CC_BY_4.0-lightgrey.svg" alt="License: CC BY 4.0"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome"></a>
  <a href="https://github.com/vicfei/awesome-microduck/stargazers"><img src="https://img.shields.io/github/stars/vicfei/awesome-microduck.svg?style=social" alt="Stars"></a>
</p>

<img src="https://github.com/Animan-AI/DuckBuddy/raw/main/docs/media/demo.gif" width="420" alt="Microduck walking demo (from the DuckBuddy repo)">

* gifs and assets above are from the [DuckBuddy](https://github.com/Animan-AI/DuckBuddy) repository

</div>

> Maintained by the owner of a real HD-1910 unit 🦤 — the selection tips and safety notes below come from hands-on verification, not copy-paste.
>
> Microduck is an open-source bipedal robot duck by [Pollen Robotics](https://github.com/pollen-robotics) (Apache-2.0); [DuckBuddy](https://github.com/Animan-AI/DuckBuddy) is a community derivative with Feetech servos and an Orange Pi brain, supporting two servo models. This list is a personal curation and is not affiliated with either project.

## Contents

- [Quick navigation](#-quick-navigation)
- [Project family](#%EF%B8%8F-project-family)
- [Policy hub](#-policy-hub)
- [Train your own moves](#-train-your-own-moves)
- [Hardware & replication notes](#-hardware--replication-notes)
- [Onboard tools](#%EF%B8%8F-onboard-tools)
- [Safety & etiquette](#-safety--etiquette)
- [Contributing](#-contributing)
- [License & credits](#-license--credits)

## 🧭 Quick navigation

| I want to… | Go to |
|---|---|
| Build one | [DuckBuddy README](https://github.com/Animan-AI/DuckBuddy) — BOM, r16 OS image, assembly guide, project site |
| Teach it new moves | [microduck_rl](https://github.com/pollen-robotics/microduck_rl) training stack + DuckBuddy `training/` dual-model pack |
| Use existing moves | Community policy hub — [microduck.20231114.xyz](https://microduck.20231114.xyz/) |
| Understand how it works | DuckBuddy sources: robotd 50 Hz control loop + ONNX policy inference (Rust), lifed behavior layer (Python) |

## 🏗️ Project family

| Project | What it is | Notes |
|---|---|---|
| [Animan-AI/DuckBuddy](https://github.com/Animan-AI/DuckBuddy) | Complete open-source system for two servo variants (Feetech HL-2915 3S / HD-1910 2S): Rust daemons + Python behavior layer + web console + dual-model training pack | Orange Pi Zero 3W (Allwinner A733, 3 TOPS NPU); flashable r16 image |
| [pollen-robotics/microduck](https://github.com/pollen-robotics/microduck) | The original: Radxa Zero 3W (RK3566) + Dynamixel XL330 | The software base DuckBuddy builds on |
| [pollen-robotics/microduck_rl](https://github.com/pollen-robotics/microduck_rl) | Official training stack: mjlab (MuJoCo Warp GPU-parallel sim) + rsl_rl PPO + BAM actuator identification | Linux + NVIDIA GPU |
| [Rhoban/bam](https://github.com/Rhoban/bam) | Actuator dynamics identification framework (voltage–torque–friction models) — the key to sim-to-real | DuckBuddy used it to identify real HL-2915 servos |
| [LuwuDynamics/xgoduck_rl](https://github.com/LuwuDynamics/xgoduck_rl) | Luwu Dynamics' duck RL repo | DuckBuddy adopts its HD-1910 BAM M6 parameters (Apache-2.0, credited) |

## 🎮 Policy hub · [microduck.20231114.xyz](https://microduck.20231114.xyz/)

Community policy catalog (unofficial; files live on Hugging Face, the site indexes and classifies them — **it does not vet content**):

- **Catalog** — 1,500+ ready RL policies (one-shot tricks / gaits / in-place loops / sit-stand)
- **Task board `/tasks`** — 460 ready-to-train tasks, each with a one-line training command
- **Motion library `/motions`** — human mocap retargeted to duck motion
- **Machine-readable API** — `/api/catalogue`, `/api/policy/<slug>/install.json`

**Three checks before installing a policy on an HD-1910 duck** (from real-unit experience):

1. The `servos` field is `hd1910` (`xl330` policies don't match the 2S hardware)
2. The `problems` field is empty and the observation width is 61
3. The license is acceptable (mostly apache-2.0, some carry NC terms)

**Safety**: an installed ONNX runs directly inside the 50 Hz control loop — read the manifest first, strap the duck to a stand, and never leave it unattended on the first run. Read `i.sh` before piping it to a shell.

## 🎓 Train your own moves

- Environment per the [microduck_rl](https://github.com/pollen-robotics/microduck_rl) README: Linux + NVIDIA GPU + CUDA venv
- DuckBuddy repo `training/`: dual-model BAM parameters, MJCF models, and the task IDs + final ONNX for all ten r16 skills (full mapping table in `training/README.md`)
- **Zero-experience entry**: the HD-1910 classroom pack bundled in the DuckBuddy repo (~10 MB, CPU-only, ships a teaching PPO implementation, pretrained weights and an illustrated tutorial — see `site/downloads/`)
- Deploy in four steps: verify in sim with `sim_walk.py` → copy the ONNX to `~/robot/policies/` on the robot → point the slot in `duck.toml` at it → **with the duck held/relaxed**, `systemctl --user restart robotd-dev`, then test on flat ground with a spotter

## 🔩 Hardware & replication notes

- 3D-print projects (Bambu `.3mf`, PETG+TPU) and the BOM live in the DuckBuddy repo (`hardware/print/`) and on the project site
- **The HAT and PDB/IMU PCB design files are not published** — get the boards from the maintainer (see the upstream README/Issues for contact) — this is the only external dependency for a self-sourced build
- Feetech servos ship at 1 Mbaud, but the Orange Pi UART7 tops out at 500 kbaud in practice: changing IDs/baud on new servos needs the Feetech USB debug board (CH343)
- Batteries: HD-1910 uses 2S (8.40 V full), HL-2915 uses 3S; robotd auto-detects cell count at boot and refuses to power on mismatched packs
- Never hot-plug the servo bus; disconnect the battery before touching wiring

## 🛠️ Onboard tools (DuckBuddy repo, `tools/`)

| Tool | Purpose |
|---|---|
| `bringup` workbench | Web four-pack: servo provisioning wizard / joint mapping / zero calibration / six-item machine health check |
| `joint_align` | Joint mapping and zero calibration against the MuJoCo model with live servo feedback |
| `duck-mcp` | MCP server: wire the duck into your AI toolchain — 8 tools with thermal/battery gates (look, nod, shake, sound, rest…) |
| `robotctl` / `duckctl` | On-robot CLI / laptop-side CLI (Bluetooth) |

## 🤝 Safety & etiquette

- The web console (`:8088`) has **no authentication**: use it only on a trusted LAN, never expose it to the internet or guest networks
- Read a project's `CONTRIBUTING.md` before contributing; English docs translation is an officially listed to-do for DuckBuddy
- Community chat is primarily WeChat-based (QR in the upstream README; ping via Issues if expired)

## ✍️ Contributing

PRs and Issues welcome — link + one-line note + license (if applicable). See [CONTRIBUTING.md](CONTRIBUTING.md). A machine-readable mirror lives in [`data/resources.json`](data/resources.json).

## 📄 License & credits

- List text under [CC-BY-4.0](LICENSE.md)
- All linked content remains the property of its authors/organizations
- Thanks to Pollen Robotics, DuckBuddy (Animan-AI), Rhoban, Luwu Dynamics and the community policy hub maintainers for their open work
