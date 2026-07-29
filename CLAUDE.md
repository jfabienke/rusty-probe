# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is a **KiCad hardware project**, not a software codebase. It contains the PCB design for the Rusty Probe — an open-hardware SWD/JTAG debug probe based on the RP2040, speaking CMSIS-DAP. The firmware lives in a separate repo: https://github.com/probe-rs/rusty-probe-firmware. Licensed under CERN-OHL-P (see `cern_ohl_p_v2.txt`).

The design files are:
- `rs-probe.kicad_sch` / `rs-probe.kicad_pcb` / `rs-probe.kicad_pro` — the schematic, board, and project
- `rs-probe.kicad_sym` — project-local symbol library
- `kicad_libs/` — shared symbol/footprint libraries, pulled in as a **git submodule** (clone with `--recurse-submodules` or run `git submodule update --init`)

KiCad files are large s-expression text files; edits are normally made in the KiCad GUI, not by hand. Treat manual edits to `.kicad_pcb`/`.kicad_sch` with extreme care.

## Building outputs (fabrication files)

All manufacturing outputs are generated with **KiBot** using `config.kibot.yaml` (CI uses the `INTI-CMNB/KiBot@v2_k8` action, i.e. KiCad 8):

```sh
kibot -c config.kibot.yaml -d output
```

This runs ERC and DRC as preflight checks (the build fails if they fail) and produces: BOM CSV, JLC-style pick-and-place CSV, top/bottom board PNGs, `Schematic.pdf`, an interactive HTML BoM, and zipped gerbers + drill files.

### The `{GITHASH}` placeholder

The board silkscreen contains a literal `{GITHASH}` token. Before generating outputs, CI (and `panelize.sh`) substitutes it with the short git hash:

```sh
for i in *.kicad_pcb; do git rev-parse --short HEAD | xargs -I % sed -i 's/{GITHASH}/%/g' $i; done
```

Never commit a board file with a real hash substituted in — `{GITHASH}` must stay in the committed source.

### Panelization

`./panelize.sh` produces `panel.kicad_pcb` via **KiKit**: a 3×2 grid with mouse-bite tabs, top/bottom rails, and fiducials. `kikit.pretty/` and `kikit.kicad_sym` hold the panel-support footprints (rails, fiducials, tabs). Note the script performs the `{GITHASH}` substitution in-place first, so run it on a clean checkout and don't commit the mutated board file.

## CI / release flow

- `outputs.yml` — on PRs: builds outputs and uploads `rusty-probe-pcb.zip` as a review artifact
- `prerelease.yml` — on push to `master`: publishes a `preview-<hash>` prerelease with the outputs
- `release.yml` — on `v*` tags: publishes a full release

So every merged change automatically produces fabrication files; reviewers check the artifacts on the PR.

## Directory notes

- `order/` and `production/` — frozen manufacturing snapshots (e.g. rev-d gerbers, JLC order files). Historical records; do not regenerate or edit them as part of design changes.
- `math/` — design calculations: `find_resistors.m` (Octave/MATLAB, solves the resistor network for the PWM-DAC that sets the 1.8–3.3 V target IO voltage) and `pwm_dac.asc` (LTspice simulation of the same circuit).
- `fp-lib-table` / `sym-lib-table` — project library tables wiring up `kicad_libs` and the local libraries; keep paths repo-relative.
