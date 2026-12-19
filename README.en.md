# Roadmap: the future of Insper RISC-V

🌐 [Português](README.md) · [English](README.en.md)

## 1. Goal

This repository describes where the [insper-riscv](https://github.com/insper-riscv) project is going and in what order. The centre of the roadmap is a single RISC-V core that a parameter generates as one of three kinds.

| Kind | What it is | What it is for |
| :--- | :--- | :--- |
| `CPU` | The scalar pipeline of the Core | Control code and ordinary programs |
| `GPU` | The same fetch and decode front end with several lanes (SIMT) and several warps | Parallel loops with branches and irregular accesses |
| `TPU` | The CPU with vectors and the RISC-V matrix extensions, on a systolic grid | Matrix multiplication, as in neural networks |

The three share the same blocks and the same choice of multiplication hardware. The NPU is not a fourth kind of core but a peripheral that the CPU programs (`SOC_NPU`). The same base serves from a microcontroller to a server, and the platform chooses the address width.

A lane is the hardware that runs one thread, a warp is the group of threads that shares the PC, and SIMT is the execution of one instruction by several threads. The systolic grid is a mesh of processing elements where data moves from neighbour to neighbour every cycle. A gate is the criterion that unlocks the next step or phase, and a card is the unit of work handed to an agent.

## 2. Reading order

| Document | What it is for |
| :--- | :--- |
| [FASES-E-PORTOES.md](FASES-E-PORTOES.md) | Order of the phases, gate rules, resources, risks and open decisions |
| [IMPLEMENTACAO.md](IMPLEMENTACAO.md) | Cards, rules and steps for the orchestrator |
| [00-NUCLEO-CONFIGURAVEL.md](00-NUCLEO-CONFIGURAVEL.md) | Overview of the three kinds of core and what they share |

In the phase documents, the file number is the phase number, and `01V` is phase 1.V, right after phase 1. Earlier drafts of phases 1 to 3.V are archived in `old/`. These documents are written in Portuguese.

| Phase | Document | What it delivers |
| :--- | :--- | :--- |
| 1 | [01-FASE1-MC200-DEPURACAO.md](01-FASE1-MC200-DEPURACAO.md) | Modular base, `RVI20U32` (without `A`/`F`/`D`), `MC100-32`, `MC200-32` (`Zilsd`/`Zclsd` and `Ztso`), debug and full trace (`E-Trace`, `N-Trace` and connectors) |
| 1.V | [01V-PLACAS.md](01V-PLACAS.md) | Validation on the DE0-CV and DE2-115 boards (`MC200-32` core, debug, trace and connectors) |
| 2 | [02-ATOMICAS-E-PRIVILEGIO.md](02-ATOMICAS-E-PRIVILEGIO.md) | Atomics (`A`), PMA, supervisor, `Sv32`, `Sstc` timer, 16550 UART and complete PLIC |
| 3 | [03-LINUX-RV32.md](03-LINUX-RV32.md) | SBI firmware, loader and a shell on the board |
| 4 | [04-MEMORIA.md](04-MEMORIA.md) | AXI4, widths, DMA, `SMEM` trace sink, cache operations, `RVWMO` and `Ztso` |
| ASIC | [ASIC.md](ASIC.md) | ASIC flow, memory macros, layout and netlist (`S.0` and `S.1` after F1; `S.2` to `S.5` after F4, closing `FS`) |
| 5 | [05-RV64.md](05-RV64.md) | RV64 with `M`, `A` and `C`, 64-bit multiplier and divider variants and `RVI20U64` profile |
| 6 | [06-FLOAT.md](06-FLOAT.md) | Single, double and quad precision floating point (`F`, `D`, `Q`) and the `Zfinx` family |
| 7 | [07-LINUX-RV64.md](07-LINUX-RV64.md) | 64-bit Linux, `B` on RV64, further extensions and all `RVA20`, `RVA22` and `RVB23` profiles |
| 8 | [08-VARIOS-HARTS.md](08-VARIOS-HARTS.md) | Several harts, L2, L3, coherence and ordering tests (`RVWMO` and `Ztso`) |
| 9 | [09-SEGURANCA-E-VIRTUALIZACAO.md](09-SEGURANCA-E-VIRTUALIZACAO.md) | Control-flow integrity, machine extensions, `Ssqosid`, full SBI, IOMMU, hypervisor and `AIA` |
| 10 | [10-VETORIAL.md](10-VETORIAL.md) | Complete vector extension |
| 11 | [11-CRIPTO.md](11-CRIPTO.md) | Scalar and vector cryptography, and the `RVA23` profile |
| 12 | [12-TPU.md](12-TPU.md) | Matrix extensions `Zvvm`, `Zvt*` and `Ztt` |
| Server | [SERVIDOR.md](SERVIDOR.md) | Server platform (`SRV.0` to `SRV.14`, after F11) |

The tracks run in parallel with the phases. There are no optional goals outside the roadmap, and every new extension or block must be ASIC-compatible and certified in `Certification` (ACT4 against Sail) in both unit and integrated modes.

| Track | Document | What it delivers |
| :--- | :--- | :--- |
| GPU | [TRILHA-GPU.md](TRILHA-GPU.md) | SIMT, scalar unit, rendering (`IMR`, `TBR` and `TBDR`), SIMD and tensors |
| NPU | [NPU.md](NPU.md) | `SOC_NPU` neural network peripheral |
| Peripherals | [TRILHA-PERIFERICOS.md](TRILHA-PERIFERICOS.md) | Watchdog, CAN and LIN |
| Fault tolerance | [TOLERANCIA-A-FALHAS.md](TOLERANCIA-A-FALHAS.md) | Redundancy, error-correcting codes and error records |

For reference, see [REFERENCIAS.md](REFERENCIAS.md), with NEORV32, Vortex, Gemmini, the matrix extensions and manuals (RISC-V, boards, memories and standards), and [ESTADO.md](ESTADO.md), with the progress.

The compatibility goals are in [PERFIS.md](PERFIS.md). Support for C, C++, Rust and debugging is in [TOOLCHAIN.md](TOOLCHAIN.md), the interrupt controller in [PLIC.md](PLIC.md), and the trace in [TRACE.md](TRACE.md).

## 3. Scope

| In | Out |
| :--- | :--- |
| Core in RV32 and RV64, with Linux and hypervisor, and instruction and data trace (`E-Trace` and `N-Trace`) | Neural network training |
| 8-bit tensors with 32-bit accumulation, on the TPU, the GPU and the NPU | Ray tracing |
| Simulation, DE2-115 and DE0-CV, with a graphics path on the GPU | OpenCL and Vulkan |
| CPU as host of the GPU and the TPU | |

---

Copyright 2026 Insper. Licensed under the [Apache License, Version 2.0](LICENSE).
