# Estado

Situação auditada nas branches `main` em 2026-12-18.

| Cartão | Situação | Agente e pasta | PRs | Evidência | Trava |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1.1 | em andamento | limpeza de nomes e docs | `Certification#48`, `Tests#82`, `Core#154`, `Memory#142`, `Insper-RISC-V#220`, `.github#12` | `Tools v2.6.1`, `Common-Components 8b033cc`, `Core 56be69f`, `Platform 616aa2c` com nomes novos, SoC dividido, `decode_hub`, tabela de extensões e periféricos | ativar `check-names` no CI; limpar `DOOM` e `Platform/sdk`; mover bancos CSR `U`/`Smpmp`/`Smrnmi` para pastas próprias |
| 1.2 | em andamento | `ADDR_BITS` no topo e testes | | `Common-Components`, `Core` (`is_beyond_addr` e formal `14` bits), `Tools` e 15 controladores `Memory` prontos | remover limites de 32 bits em `Platform`/`Memory` caches/`Certification`/`FreeRTOS`; rodar `Tests` e ACT4 em `ADDR_BITS != 32`; trava de PMP |
| 1.3 | em andamento | alinhamento e CI | | `FreeRTOS` passa em `sim-freertos`; `Tools`, `Core`, `Common-Components`, `Memory`, `Peripherals` verdes | alinhar submódulos (`Common-Components` -> `Memory`/`Peripherals`/`Platform` -> `Insper-RISC-V`); corrigir timeout 2h em `Tests` (`regression`), auto-cancelamento em `Certification` (ACT4) e falha de `embench` em `Insper-RISC-V`; adicionar programas C/C++/Rust + GDB sobre Spike em `Tests` |
| 1.4 | em andamento | `M` parametrizável no `Core` | | `FPGA_DSP`, `ASIC_ITER` radix 2/4, `ASIC_TREE` Dadda, `ASIC_SYNTH` e `DIV_RADIX` 2/4 na `main` do `Core` (`56be69f`) | propagar submódulo ao topo, certificar variantes no ACT4 e registrar síntese |
| 1.5 | em andamento | comprimidas `Zc*` no `Core` e POSIX no `FreeRTOS` | `Tools#211`, `Infra#118`, `FreeRTOS#8` | `Zca`, `Zcb`, `Zcmop`, `Zcmp`, `Zcmt` (`jvt`) e `Zce` na `main` do `Core` (`56be69f`); rascunho de `libs-build --threads posix` e `pthread` sobre `FreeRTOS` nos PRs abertos | declarar `ISA_C`, validar cruzamento de linha na `icache` em `Memory`, certificar no ACT4, compilar `FreeRTOS` com `C` e fechar multithread leve POSIX e C11/C23 (C `pthread.h`/`threads.h`, C++ `std::thread` e *wrapper* Rust `no_std`) sem `A` |
| 1.6 | em andamento | bitmanip `B` no `Core` | | `B` (`Zba`, `Zbb`, `Zbs`), `Zbc`, `Zbkb`, `Zbkc` e `Zbkx` na `main` do `Core` (`56be69f`) | propagar ao topo e certificar em `Tests` e `Certification` (ACT4) |
| 1.7 | em andamento | `U`, `Smpmp`, `Smepmp` e `Smrnmi` | `Platform#43`, `Insper-RISC-V#218` | `ISA_U`, `PRIV_PMP_ENTRIES` (0/16/64) e `ISA_SMRNMI` na `main` do `Core` (`56be69f`) | implementar `Smepmp` (`mseccfg`, `MML`, `MMWP`, `RLB`), corrigir `mode` fixo em M no `trace_retire.vhd`, mesclar fiação de `Smrnmi` no SoC e certificar `PMP` no ACT4 |
| 1.8 | a fazer | certificação em 3 camadas | | `RVI20U32` existe em `Tools` e `Common-Components`; `Certification` roda 18 perfis mínimos antigos | P1.2, P1.4, P1.5, P1.6 e P1.7; incluir `MC100-32` e `MC200-32` no Tools/`check_config`, completar mínimos por extensão (bases `I` e `E`) e atualizar `rv32im_full`/`rv32em_full` com todas as extensões |
| 1.9 | em revisão (rascunho) | `Sdext` | `Common-Components#61`, `Core#155` | `ISA_SDEXT` declarada no `Tools` (`table.yaml`) | P1.8 e revisão/merge dos PRs de `Sdext` |
| 1.10 a 1.23 | a fazer | depuração e trace | | `Infra` já traz GDB, `rust-gdb`, OpenOCD e `cocotb`; `Tools` emite `-g` e `gdbinit` | P1.9; adicionar `riscv-tests/debug` e segundos decodificadores `E-Trace` e `N-Trace` na `Infra` |
| 1.24 | a fazer | reorganização de `Insper-RISC-V/src/` e `Benchmarks` | | Hoje `src/` tem 36 plataformas separadas por família de FPGA (`cyclone-v`, `cyclone-iv-e`, `max-10`, `simulation`, `periph-examples`, `calibration`), `benchmarks/embench/` vive no `Insper-RISC-V` e `insper-riscv/Benchmarks` já existe (vazio) | P1.8 e P1.22; migrar `src/` para `test` (`MIN_I`, `MIN_E`, `PERIPHERALS`, `DEBUG`, `RV32E`, `RV32I`), `DOOM`, `FreeRTOS`, `example` (com `Zicsr` nas 7 placas) e `calibration`, extrair Embench (e `.github/` pelo usuário) para `Benchmarks` e atualizar `docs/*/conformance/` |
| 1.25 | a fazer | síntese completa da Fase 1 | | | P1.8, P1.12, P1.19, P1.22, P1.23 e P1.24 |
| 1.V e fases 2 a 12 | a fazer | | | | F1 |

| Fora do plano | Situação | Agente | PRs |
| :--- | :--- | :--- | :--- |
| Bibliotecas sob demanda (`libs-build` base C/C++/Rust), `check-multilib` e `base-glibc` | mesclado na base (extensão `--threads posix` acompanhada no cartão 1.5) | `libs-*` | |

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
