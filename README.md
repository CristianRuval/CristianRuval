# Cristian Alejandro Ruvalcaba Davalos

**Computer Science Senior @ The University of Texas at Dallas (May 2027)** · **US Citizen** · **Dallas–Fort Worth, TX**  
Texas Leadership Scholar · Hardware/RF Tooling, Systems (Rust/C++), Embedded & Real-Time 3D Pipelines

[cristianruval.dev](https://cristianruval.dev) · [Cristianruval309@gmail.com](mailto:Cristianruval309@gmail.com) · Open to DFW & US roles

---

### What I Build

I work across the hardware–software boundary: pure-Rust EDA/CAD tooling, FDTD electromagnetic simulation, local fine-tuned LLM workflows, embedded STM32 RF switching, and automated GPU-first Blender → Unreal Engine 5.5 pipelines.

### Featured Engineering Work

#### 1. **pcbforge** — Pure-Rust PCB, RF, CAD & AI Workbench
17-crate pure-Rust hexagonal workspace (`edition 2024`, `unsafe_code = "forbid"`, ~245 tests) with a custom 3D octilinear A* + PathFinder router hitting **0 DRC errors** on a 102-part 6-layer board (97.2% baseline completion), STM32 `pins.h` sync, and SHA-256 Gerber freshness guardrails.  
*Core design rule: LLMs emit compact JSON plans only — deterministic Rust & Python handle all geometry, routing, and simulation.*
- **01A. RF Solver & EM Optimization:** `openEMS` FDTD + `nf2ff` HDF5, 2-layer parametric Geometry IR, 3-stage escalation (intent routing → gradient-free nudger → topological edits), sub-10 ms cascade/array superposition (**915 MHz S11 −31.21 dB**, 0 DRC errors).
- **01B. Local LLM & LoRA Training (SFT + GRPO):** Self-hosted `Qwen3.8-27B` (`Q3_K_S`) in 16 GB VRAM via `llama.cpp` with zero-switch-time hot-swappable adapters — **88% PCB eval (22/25)** and isolated 600-sample RF Sprint 3 corpus lifting baseline reward from **+0.1169 → +0.6579**.
- **01C. 3D CAD, Enclosures & Radome Co-Design:** Headless `solidcraft-cli` (FreeCAD fallback), COTS STEP library, deterministic bolt/coax/CoG mate solvers, mechanical DRC, pure-Rust parametric `exploded.glb` meshes, PLA/ASA radome detuning co-sim, and ~57-file manufacturing pack export.

#### 2. **Automated Blender → UE 5.5 3D & Technical Art Pipeline**
Reusable GPU-first asset automation harness (`pipeline.py`, Blender 5.3 Cycles HIP → Unreal Engine 5.5.4) importing **288 Nanite meshes** with transforms verified to **0.001 cm**, Lumen & path-traced MRQ presets, 9-map procedural PBR packs, automated geometry QA gates (`audit_anti_slop.py`), 27-bone `SK_Mannequin` auto-rigging & cm-scale FBX animation retargeting, and multi-agent build coordination with GPU locks.

#### 3. **5.8 GHz Vivaldi Phased Array & ECS RIDE Research (UT Dallas)**
Undergraduate RF & electromagnetics research modeling antipodal Vivaldi microstrip antennas and Wilkinson power dividers (Ansys HFSS, Keysight ADS), plus STM32 embedded RF switch-routing firmware, Python/ST-Link host sequencing, and live VNA S-parameter testing.

#### 4. **SyllaBuddy**
Full-stack PDF/DOCX syllabus parser (Go, Python/FastAPI, Gemini API, GCP) converting unstructured course schedules into structured calendars and weighted grade calculators.

### Technical Stack

- **Systems & Languages:** Rust (`prost`, Axum, `rstar`, MCP), C/C++, Python, Go, TypeScript, Verilog HDL, SQL
- **EDA, RF & Embedded:** KiCad 10 (IPC/CLI), `openEMS` (FDTD), Ansys HFSS, Keysight ADS, STM32, RP2350, ST-Link, SolidWorks, FreeCAD / `solidcraft-cli`, JLCPCB DFM/CPL
- **AI & 3D Pipelines:** `llama.cpp`, Qwen LoRA Fine-Tuning (SFT + GRPO), Blender 5.x Cycles (HIP), Unreal Engine 5.5 (Nanite, Lumen, Sequencer, MRQ), Multi-Agent Orchestration
- **Infrastructure:** Linux (Ubuntu Server, Fedora, CachyOS), Docker, Google Compute Engine, Cloudflare Tunnels, WebView2, PostgreSQL, SQLite, ROS2

---

*Bilingual: English & Spanish · Open to full-time Software, Systems, RF/Hardware Tooling, Embedded, and Simulation/Graphics roles starting May 2027 (DFW preferred, open nationwide).*
