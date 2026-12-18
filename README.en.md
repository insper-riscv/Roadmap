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

In the phase documents, the file number is the phase number, and `03V` is phase 3.V, done in the middle of phase 3. These documents are written in Portuguese.

| Phase | Document | What it delivers |
| :--- | :--- | :--- |
| 1 | [01-RENOMEACAO.md](01-RENOMEACAO.md) | New names, split SoC, extension table, profile check and no minimum address width |
| 2 | [02-DEPURACAO.md](02-DEPURACAO.md) | Debug Module, triggers, source-level GDB, `E-Trace` and `N-Trace` and trace connectors |
| 3 | [03-ISA-RV32.md](03-ISA-RV32.md) | Multiplier by parameter, integer compressed instructions and atomics |
| 3.V | [03V-PLACAS.md](03V-PLACAS.md) | Validation on the boards, right after the multiplier step of phase 3 |
| 4 | [04-PRIVILEGIO.md](04-PRIVILEGIO.md) | PMP, supervisor and user modes, `Sv32`, timer and complete PLIC |
| 5 | [05-LINUX-RV32.md](05-LINUX-RV32.md) | SBI firmware, loader and a shell on the board |
| 6 | [06-MEMORIA.md](06-MEMORIA.md) | AXI4, widths, DMA, cache operations and memory ordering |
| 7 | [07-RV64.md](07-RV64.md) | RV64 with `M`, `A` and `C`, and multiplier and divider variants |
| 8 | [08-FLOAT.md](08-FLOAT.md) | Single and double precision floating point |
| 9 | [09-LINUX-RV64.md](09-LINUX-RV64.md) | 64-bit Linux, `B`, further extensions and the `RVA20`, `RVA22` and `RVB23` profiles |
| 10 | [10-VARIOS-HARTS.md](10-VARIOS-HARTS.md) | Several harts, L2, coherence and ordering tests |
| 11 | [11-SEGURANCA-E-VIRTUALIZACAO.md](11-SEGURANCA-E-VIRTUALIZACAO.md) | Control-flow integrity, machine extensions, IOMMU, hypervisor and `AIA` |
| 12 | [12-VETORIAL.md](12-VETORIAL.md) | Complete vector extension |
| 13 | [13-CRIPTO.md](13-CRIPTO.md) | Scalar and vector cryptography, and the `RVA23` profile |
| 14 | [14-TPU.md](14-TPU.md) | Matrix extensions `Zvvm`, `Zvt*` and `Ztt` |

The tracks run in parallel with the phases, and the optional goals stay outside the gates.

| Track or goal | Document | What it delivers |
| :--- | :--- | :--- |
| GPU | [TRILHA-GPU.md](TRILHA-GPU.md) | SIMT, scalar unit, rendering, SIMD and tensors |
| NPU | [NPU.md](NPU.md) | `SOC_NPU` neural network peripheral |
| Peripherals | [TRILHA-PERIFERICOS.md](TRILHA-PERIFERICOS.md) | Watchdog, CAN and LIN |
| Fault tolerance | [TOLERANCIA-A-FALHAS.md](TOLERANCIA-A-FALHAS.md) | Redundancy, error-correcting codes and error records |
| ASIC | [ASIC.md](ASIC.md) | Layout flow, macros and netlist |
| Optional goals | [METAS-OPCIONAIS.md](METAS-OPCIONAIS.md) | `Q`, `Zfinx`, `Ztso`, `Zcmp`, `Zcmt`, `Zilsd`, L3 and `Ssqosid` |
| Optional goal | [SERVIDOR.md](SERVIDOR.md) | Server platform |

For reference, see [REFERENCIAS.md](REFERENCIAS.md), with Vortex, Gemmini and the matrix extensions (NEORV32 is in document 00), and [ESTADO.md](ESTADO.md), with the progress.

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
