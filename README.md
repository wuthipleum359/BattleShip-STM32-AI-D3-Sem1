# Wallship (Battle Ship) — STM32 Embedded System & Heuristic Search AI

An embedded **8×7** Battleship-style tabletop game built for the **STM32 Nucleo-144 (STM32F767ZI)** microcontroller. The repository brings together a HAL-independent **C99** game engine and Heuristic Search AI (`core/`), Windows terminal simulators (`desktop/`), modular STM32 firmware (`firmware/`), interactive documentation (`docs/`), and host-side tests.

> **Demo Video:** [Watch the hardware demo on YouTube](https://youtu.be/AHsW8KSpp-o)  
> **Interactive Docs:** [AI Heuristic Score Map](docs/heuristic_explained.html) · [Wiring Diagram](docs/wiring.html) · [Desktop Play Guide (TH)](docs/PLAY.md) · [Firmware Architecture](firmware/README.md)

## Architecture & Key Features
- **HAL-Independent Core (`core/`):** Header-only C99 modules (`wallship_types.h`, `wallship_heuristic.h`, `wallship_ai.h`, `wallship_game_rules.h`) with no dynamic allocation, floating point, recursion, or `rand()`. Defines an `8×7` board with six ships per side (two each of lengths `3`, `2`, and `1`; ships may touch but cannot overlap), shot resolution (`MISS`, `HIT`, `SUNK`, `INVALID`), and 2-player turn/winner state.
- **Heuristic Search AI (`core/wallship_heuristic.h`, `core/wallship_ai.h`):** Supports `AI_RANDOM`, `AI_BALANCED`, and `AI_AGGRESSIVE` profiles using probability density scoring (**Hunt**), adjacent-hit and aligned-line bonuses (**Target**), and jitter from an `Xorshift32` PRNG.
  - `balanced` weights: hunt `10`, adjacent `400`, line `1200`, jitter `5`
  - `aggressive` weights: hunt `6`, adjacent `800`, line `2000`, jitter `3`
- **Desktop CLI Simulators (`desktop/`):** Interactive **PvE** and **2-Player Hotseat (PvP)** terminal simulators with manual ship placement and undo (`wallship_placement.h`), plus PowerShell build-and-run scripts for rapid verification before flashing.
- **Modular STM32F767ZI Firmware (`firmware/`):** Separates HAL-free logic (game FSM `S1–S6`, placement, debounce queue, WS2812B frame encoding, TFT/LCD UI) from STM32 HAL drivers (`app.c` orchestrates `App_Init()` and `App_Loop()`).
  - **224-Button Switch Matrix (`1_switch/`):** 4 panels (`8×7` each), scanned via `TIM6` interrupts every `200 µs` with software debouncing.
  - **224 WS2812B RGB LEDs (`2_led/`):** 4 strips driven by `TIM1` CH1–CH4 PWM + `DMA2` (216 MHz timer, ARR `269`, brightness capped at `102/255` ≈ 40% to keep total current under 10 A).
  - **Displays & Touch (`4_tft/`, `5_lcd/`):** Dual `ILI9341` TFT screens over `SPI1` + `DMA2` Stream 5 with bit-banged `XPT2046` touch (`EXTI` interrupts), plus dual `LCD1602` displays via `I2C1` (PCF8574 addresses `0x27` and `0x26`).
  - **Audio & Controls (`sound/`, `app/`):** Dual PWM buzzers on `TIM3` CH1/CH2 (1 MHz counter, 50% duty cycle) with `EXTI` slide-switch mute (`MUTE1`/`MUTE2`) and surrender buttons (`SURR1`/`SURR2`). Match seed is initialized from `HAL_GetTick()` and `SysTick->VAL`.

## My Role & Contributions
- Extended the team's C core with **manual ship placement** (boundary/overlap validation and undo support in `desktop/wallship_placement.h`).
- Implemented the **2-player PvP hotseat mode** (`desktop/wallship_pvp.c`) and integrated the combined PvE/PvP flow (`desktop/wallship_play.c`).
- Contributed to physical **hardware assembly, soldering, and wiring** of the button matrix, LED panels, and displays on the STM32F767ZI board.

## Repository Structure
```text
BattleShip-STM32-AI-D3-Sem1/
├── core/                      # Header-only C99 AI & game rules (HAL-independent)
├── desktop/                   # PvE/PvP CLI simulators, manual placement & .ps1 scripts
├── firmware/                  # STM32F767ZI modules (app, switch, led, game, tft, lcd, ai, sound)
│   ├── host/                  # PC stubs, unit tests & screen renderer (exclude in CubeIDE)
│   ├── hwtests/               # Per-peripheral hardware bring-up tests
│   └── tools/                 # pinmap.py generator for docs/wiring.html
├── docs/                      # heuristic_explained.html, wiring.html, PLAY.md, GAME_PRINCIPLES.md
├── tests/                     # Rules/scoring unit tests & run_tests.ps1
├── Wallship_STM32_Report.pdf  # Full course report (optional: upload from Google Drive)
├── .gitignore
└── README.md
```

## Tech Stack
- **Languages:** C99 (compiled with `-std=c99 -O2 -Wall -Wextra -Wpedantic -Wconversion -Wshadow -Wstrict-prototypes -Werror`), PowerShell, Python (pinmap tool), HTML/JS (interactive docs)
- **Target Hardware:** STM32 Nucleo-144 (`STM32F767ZI`) — `TIM1`, `TIM3`, `TIM6`, `DMA2`, `EXTI`, `SPI1`, `I2C1`
- **Tools:** GCC / MinGW-w64, STM32CubeIDE, STM32CubeMX

## Running Desktop Simulators & Host Tests
Requires **GCC** (e.g., MinGW-w64) on `PATH` and **Windows PowerShell**.

- **Play the combined PvE / PvP terminal simulator:**
  ```powershell
  powershell -NoProfile -ExecutionPolicy Bypass -File .\desktop\play_wallship.ps1 balanced 123
  ```
  *(Standalone launchers are also available: `.\desktop\play_pve.ps1` and `.\desktop\play_pvp.ps1`. Append `--reveal` to show AI ship positions during debugging. In `wallship_play.c`, selecting PvE mode lets you choose `Random`, `Balanced`, or `Aggressive` interactively.)*
- **Run firmware HAL-free host unit tests:**
  ```powershell
  powershell -NoProfile -ExecutionPolicy Bypass -File .\firmware\host\run_host_tests.ps1
  ```
- **Note on `tests/run_tests.ps1`:** That script also references local test/example files excluded by `.gitignore` (`test_wallship_ai.c`, `test_wallship_game.c`, `test_placement_failure.c`, `examples/wallship_game.c`), so running it unmodified requires removing those entries or compiling `tests/test_game_rules.c` and `tests/test_header_scoring.c` directly.

## STM32CubeIDE Integration
STM32CubeMX-generated files (`.ioc`, `main.c`, and `Drivers/`) are not committed in this repository. To build for the **Nucleo-F767ZI** board:
1. Generate a CubeMX project using the pinout and peripheral settings in [`firmware/PINOUT.md`](firmware/PINOUT.md) and [`firmware/README.md`](firmware/README.md).
2. Add include paths for `core/` and each `firmware/` module directory (`app`, `1_switch`, `2_led`, `3_game`, `4_tft`, `5_lcd`, `6_ai`, `sound`).
3. Import `firmware/` into the project and **Exclude from build** the `host/` folder.
4. In `main.c` (`USER CODE` sections), add `#include "app.h"`, call `App_Init();` after peripheral initialization, and call `App_Loop();` inside `while (1)`.

Detailed bring-up, wiring, and specification notes are in [`firmware/BRINGUP.md`](firmware/BRINGUP.md), [`firmware/HARNESS.md`](firmware/HARNESS.md), and [`firmware/SPEC.md`](firmware/SPEC.md).

---
*Note: Developed as a collaborative team project (6 members) for 01076050 Microcontroller Application and Development and 01076051 Microcontroller Project at King Mongkut's Institute of Technology Ladkrabang (KMITL), Semester 1, Academic Year 2026 (2569).*
