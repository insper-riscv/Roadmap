# Fase 1: base, MC100-32, MC200-32, depuração e trace

## 1. O que entra

Esta fase fecha o núcleo RV32 de microcontrolador completo em simulação e síntese, sem placa. Ela reúne três frentes que convergem antes da validação nas placas da [fase 1.V](01V-PLACAS.md):

1. Base modular e limpa: nomenclatura unificada, memórias nomeadas pela função, SoC dividido, decodificador mestre, registro decodificado pelo pipeline, CSRs por extensão, tabelas únicas de extensões e periféricos, `ADDR_BITS` sem mínimo fixo, reorganização das plataformas em `Insper-RISC-V/src/` por categoria, extração do Embench para `insper-riscv/Benchmarks`, `FreeRTOS` com threads POSIX (sem `A`) na suíte e fechamento em C, C++ e Rust.
2. Metas de compatibilidade RV32 sem `A`, `F` e `D`: `RVI20U32` (com todos os opcionais fora de `A`, `F` e `D`), `MC100-32` e `MC200-32`, cobrindo `M` parametrizável para FPGA e ASIC, `C`/`Zce`/`Zcmop`, `B` e manipulação de bits, modo usuário `U`, `Smpmp`, `Smepmp` e `Smrnmi`.
3. Depuração no chip e trace completo: `Sdext`, `Sdtrig`, Debug Module, JTAG simulado, depuração de código-fonte com *semihosting*, `RHTI`, `E-Trace` de instruções e dados, `N-Trace` completa e conectores de trace em simulação e síntese.

Os documentos anteriores das fases 1 a 3.V estão preservados em `old/`. Um *hart* é uma thread de hardware da RISC-V, com PC e registradores próprios.

## 2. Nomes, memórias e modularidade<sup>[1](#nota-1)</sup>

### 2.1. Prefixos e regras de dependência

| Prefixo | O que é | Exemplo |
| :--- | :--- | :--- |
| `RV` | Base da ISA | `RV64`, `RVE` |
| `ISA_` | Extensão da ISA | `ISA_M`, `ISA_B`, `ISA_ZCE` |
| `PRIV_` | Recurso da arquitetura privilegiada | `PRIV_M_INTERRUPTS`, `PRIV_PMP_ENTRIES` |
| `MEM_` | Sistema de memória | `MEM_L1I`, `MEM_L1D` |
| `CAP_` | Derivado de outros, ninguém escolhe | `CAP_COUNTERS`, `CAP_B` |
| `SOC_` | Periférico ou bloco presente no SoC | `SOC_UART` |
| `DBG_` | Depuração e trace | `DBG_MODULE`, `DBG_TRACE` |
| `OPT_` | Pino ou função opcional de um periférico | `OPT_RW` |

Constantes ficam em maiúsculas e generics em minúsculas (`isa_m`, `soc_uart`). As macros do código de boot usam `RV_ISA_<EXTENSÃO>`, `RV_PRIV_ACCESS_FAULTS`, `RV_PRIV_M_INTERRUPTS` e `RV_RVE`. As regiões de memória usam a função (`INSTR_BASE`, `DATA_BASE`, `i_imem_*`, `o_imem_*`, `o_dmem_*`, `instr=`, `data=`), deixando `FLASH`, `ROM` e `RAM` apenas para o tipo físico de chip.

O verificador `riscv-tools check-names` recusa os nomes antigos no CI de todos os repositórios.

| Escolha | Liga automaticamente |
| :--- | :--- |
| `ISA_M` | `ISA_ZMMUL` |
| `ISA_ZICNTR`, `ISA_ZIHPM` | `ISA_ZICSR` |
| `ISA_B` | `ISA_ZBA`, `ISA_ZBB`, `ISA_ZBS` |
| `ISA_ZBC` | `ISA_ZBKC` |
| `ISA_C` | `ISA_ZCA` |
| `ISA_ZCB`, `ISA_ZCMP`, `ISA_ZCMOP` | `ISA_ZCA` |
| `ISA_ZCLSD` | `ISA_ZILSD`, `ISA_ZCA` |
| `ISA_ZCMT` | `ISA_ZCA`, `ISA_ZICSR` |
| `ISA_ZCE` | `ISA_ZCA`, `ISA_ZCB`, `ISA_ZCMP`, `ISA_ZCMT`, `ISA_ZICSR` |

| Escolha | Exige (erro se faltar) |
| :--- | :--- |
| `PRIV_ACCESS_FAULTS`, `PRIV_M_INTERRUPTS`, `ISA_U`, `ISA_SMRNMI`, `ISA_SDEXT`, `ISA_SDTRIG` | `ISA_ZICSR` |
| `PRIV_PMP_ENTRIES` maior que zero | `ISA_ZICSR` |
| `ISA_SMEPMP` | `PRIV_PMP_ENTRIES` maior que zero |
| `ISA_SSCOFPMF` | `ISA_ZIHPM` e `PRIV_M_INTERRUPTS` |
| `DBG_MODULE` | `ISA_SDEXT` |
| `DBG_JTAG` | `DBG_MODULE` |

### 2.2. Estrutura modular do núcleo e do SoC

- **SoC dividido:** `soc.vhd`, `soc_pkg.vhd`, `soc_tile.vhd`, `soc_memory.vhd`, `soc_interrupts.vhd` e `soc_peripherals.vhd`, com sinais agrupados em *records* e periféricos e linhas do PLIC dirigidos por tabela a partir do `platform.yaml`.
- **Decodificador mestre e pipeline:** `decode_hub` junta os decodificadores das extensões num *record* uniforme que guia hazard, adiantamento, mux de resultado, paradas e descartes, com prova formal de que nenhum par reivindica a mesma instrução.
- **CSRs e tabela única:** cada extensão mantém seu banco de CSRs na própria pasta, combinados no bloco mestre sem sobreposição, `misa` calculado bit a bit e tabela central no Tools gerando listas de fontes, `isa_string`, `#include` de boot e validações.

### 2.3. Largura do endereço físico (`ADDR_BITS`)<sup>[2](#nota-2)</sup>

A plataforma escolhe `address_bits` no `platform.yaml`, levado ao pacote de configuração como `ADDR_BITS`, derivando `addr_st` e `map_addr_st`. Não há mínimo fixo de 16 bits: o piso é o que o mapa da plataforma precisa para caber em $2^n$ bytes, com $n$ igual a `ADDR_BITS`.

| Caso | `ADDR_BITS` máximo | Fase que libera |
| :--- | :--- | :--- |
| Sem MMU (`PRIV_MMU = NONE`) | `XLEN` (32 em RV32, 64 em RV64) | Fase 1 em RV32; fase 5 em RV64 |
| Com PMP (`PRIV_PMP_ENTRIES > 0`) | 34 em RV32 e 56 em RV64 | Fase 1 (trava no Tools e na elaboração) |
| RV32 com `Sv32` | 34 | Fase 2, passo 2.3 |
| RV64 com `Sv39`, `Sv48` ou `Sv57` | 56 | Fase 7, passo 7.0 |

O PC, os registradores e as contas de endereço seguem em `XLEN` bits. Um acesso acima de `ADDR_BITS` nunca sofre truncamento para um endereço existente: gera falha de acesso quando `PRIV_ACCESS_FAULTS` está ligado ou devolve zero em leitura e descarta escrita quando desligado.

### 2.4. Reorganização de `Insper-RISC-V/src/` por categoria

Em vez de separar as plataformas por família de FPGA (`cyclone-v`, `cyclone-iv-e`, `max-10`, `simulation` e `periph-examples`), o repositório `Insper-RISC-V` passa a organizar `src/` por categoria de uso, mantendo `src/calibration/` como categoria própria de calibração das sete placas.

```text
Insper-RISC-V/src/
├── test/
│   ├── MIN_I/          (RV32I e RV32I+Zicclsm, +Zifencei no external; 4 modos de memória)
│   ├── MIN_E/          (RV32E e RV32E+Zicclsm, +Zifencei quando couber; 4 modos de memória)
│   ├── PERIPHERALS/    (RV32I + Zicsr + CLINT/PLIC + Zifencei + Zicclsm, external, todos os periféricos)
│   ├── DEBUG/          (RISC-V-Debug: Sdext, Sdtrig, Debug Module, JTAG, E-Trace/N-Trace)
│   ├── RV32E/          (RV32E + extensões de tests/rv32e do ACT4, todos os periféricos; 4 modos)
│   └── RV32I/          (RV32I + extensões de tests/rv32i e priv/PMP do ACT4, todos os periféricos; 4 modos)
├── DOOM/
│   ├── DE0-CV/
│   └── DE2-115/
├── FreeRTOS/
│   ├── DE0-CV/
│   └── DE2-115/
├── example/
│   └── <placa>/        (7 placas de Platform/boards; internal e external com Zicsr)
└── calibration/
    └── <placa>/        (calibração das 7 placas)
```

| Categoria | Escopo | Conteúdo obrigatório |
| :--- | :--- | :--- |
| `src/test/MIN_I` | Só simulação | Dois perfis base (`RV32I` e `RV32I` + `Zicclsm`), cada um nos quatro modos de memória (`internal`, `external-data`, `external-instructions` e `external`), acrescentando `Zifencei` no modo `external` |
| `src/test/MIN_E` | Só simulação | Mesmo arranjo de `MIN_I` sobre a base `RV32E` (`RV32E` e `RV32E` + `Zicclsm`), nos quatro modos de memória, acrescentando `Zifencei` quando fizer sentido |
| `src/test/PERIPHERALS` | Só simulação | `RV32I` + `Zicsr` + interrupções (`CLINT`/`PLIC`) + `Zifencei` + `Zicclsm`, no modo de memória `external`, com todos os periféricos conectados |
| `src/test/DEBUG` | Só simulação | Perfil dedicado para testar `RISC-V-Debug` (`RV32I` + `Zicsr` + `Sdext` + `Sdtrig` + `DBG_MODULE` + `DBG_JTAG` + `RHTI`/`E-Trace`/`N-Trace`), validando `riscv-tests/debug`, OpenOCD, GDB e *semihosting* |
| `src/test/RV32E` | Só simulação | Os quatro modos de memória (`internal`, `external-data`, `external-instructions` e `external`), todos os periféricos e o conjunto exato testável pelo ACT4 em `tests/rv32e/` (`E`, `M` implicando `Zmmul`, `Zca`, `Zcb`, `Zba`, `Zbb` e `Zbs`) |
| `src/test/RV32I` | Só simulação | Os quatro modos de memória (`internal`, `external-data`, `external-instructions` e `external`), todos os periféricos e o conjunto exato testável pelo ACT4 em `tests/rv32i/` e `tests/priv/PMP` (`I`, `M`, `Zicsr`, `Zicntr`, `Zihpm`, `Zicclsm`, `Zimop`, `Zicond`, `Zihintntl`, `Zihintpause`, `Zca`, `Zcb`, `Zcmop`, `B`, `Zbc`, `Zbkc`, `Zbkb`, `Zbkx` e `Smpmp`), acrescentando `Zifencei` apenas no modo `external` |
| `src/DOOM/<placa>` | Placas `DE0-CV` e `DE2-115` | Plataformas dedicadas do DOOM (`VIDEO`, `KBD` e `SD`) para `DE0-CV` e `DE2-115` |
| `src/FreeRTOS/<placa>` | Placas `DE0-CV` e `DE2-115` | Plataformas dedicadas de `FreeRTOS` (com `C`, `pthread.h`, `threads.h`, `std::thread` e *wrapper* Rust `no_std`, sem `A` na fase 1 e revisadas para `A` na fase 2) |
| `src/example/<placa>` | Todas as sete placas de `Platform/boards` (`de0-cv`, `de0-nano`, `de0-nano-soc`, `de10-lite`, `de10-nano`, `de2-115` e `mkr-vidor-4000`) | Dois perfis por placa com `Zicsr` ligado; `internal` usa memória interna e todos os periféricos da placa que não são de memória, e `external` não instancia memória de programa nem de dados em LUTs/BRAM (usa apenas caches L1 sobre todas as memórias externas físicas da placa, como SDRAM, Flash/NOR e SRAM) com todos os periféricos da placa conectados |
| `src/calibration/<placa>` | Todas as sete placas de `Platform/boards` | Categoria própria de calibração das placas, preservada |

Os benchmarks hoje em `Insper-RISC-V/benchmarks/embench/` (incluindo `evidence/` e os três workflows de Embench) são extraídos para o repositório dedicado [`insper-riscv/Benchmarks`](https://github.com/insper-riscv/Benchmarks) (já existente, vazio, consumindo `Insper-RISC-V` ou `Platform` como submódulo), mantendo o `Insper-RISC-V` focado nas plataformas de exemplo, síntese e documentação de conformidade e abrindo espaço para futuras suítes (CoreMark, ponto flutuante, RV64, SMP, vetores, criptografia, NPU e TPU). A configuração dos workflows em `.github/` é ação do usuário.

## 3. Alvos de compatibilidade: `RVI20U32`, `MC100-32` e `MC200-32`<sup>[3](#nota-3)</sup>

| Alvo | Obrigatório | Observação |
| :--- | :--- | :--- |
| `RVI20U32` (sem `A`, `F`, `D`) | Base `I` (com `fence.tso` e `ISA_ZTSO = true`) mais todos os demais opcionais: `M`, `C` (`Zca`), `Zifencei`, `Zicntr`, `Zihpm`, `Zicclsm` | `Zicclsm` garante loads e stores desalinhados na memória principal sem exceção; `ISA_ZTSO = true` garante ordem total de stores inclusive ao escalar para vários harts |
| `MC100-32` | `I`, `C` (`Zca`), `Zicsr`, `Sm` (v1.11+), `M`, `Zicntr`, `Zifencei`, `Zicclsm`, `Zihpm`, `Smpmp` (16 entradas), `ISA_ZTSO = true` | Pré-requisito de microcontrolador do `MC200-32` |
| `MC200-32` | Tudo do `MC100-32` mais `B` (`Zba`, `Zbb`, `Zbs`), `Zce` (`Zca`, `Zcb`, `Zcmp`, `Zcmt`), `U` e `Smpmp` (16 ou 64 entradas) | `CLIC` fica fora enquanto não for ratificado; o SoC usa `CLINT` e `PLIC` |

Além dos três alvos, o núcleo RV32 desta fase inclui `Zbc`, `Zbkb`, `Zbkc`, `Zbkx`, `Zcmop`, `Zilsd`, `Zclsd`, `Sscofpmf`, `Zicond`, `Zimop`, `Zihintntl`, `Zihintpause`, `Smepmp`, `Smrnmi`, `ISA_ZTSO` (`false` para `RVWMO`, `true` para `Ztso`) e suporte opcional a `RV32E`. Toda extensão e bloco novo desta fase deve respeitar as regras de compatibilidade ASIC de [ASIC.md](ASIC.md) (`riscv-tools asic check` verde no CI).

### 3.1. `M` parametrizável para FPGA e ASIC<sup>[4](#nota-4)</sup>

| Parâmetro | Valores | Padrão |
| :--- | :--- | :--- |
| `MUL_IMPL` | `FPGA_DSP`, `ASIC_ITER`, `ASIC_TREE`, `ASIC_SYNTH` | `FPGA_DSP` |
| `MUL_RADIX` | 2, 4 | 2 |
| `MUL_STAGES` | 1 a 4 | 2 |
| `DIV_IMPL` | `ITER` | `ITER` |
| `DIV_RADIX` | 2, 4 | 2 |

| Variante | Circuito | Latência alvo | Área |
| :--- | :--- | :--- | :--- |
| `FPGA_DSP` | `*` mapeado nos blocos DSP | 3 ciclos | DSP, pouca lógica |
| `ASIC_ITER` radix 2 | Booth sequencial, 1 bit por ciclo | 33 ciclos | Muito pequena |
| `ASIC_ITER` radix 4 | Booth sequencial, 2 bits por ciclo | 17 ciclos | Pequena |
| `ASIC_TREE` | Booth, árvore Wallace/Dadda em pipeline | `MUL_STAGES` + 1 | Grande |
| `ASIC_SYNTH` | `*` com registradores redistribuídos pela síntese | `MUL_STAGES` + 1 | Definida pela ferramenta |

O contrato comum recebe a largura por generic (32 bits na CPU e 8 bits nos PEs da TPU) e preserva a fusão de pares (`MULH` seguido de `MUL`). O suporte em 64 bits e a largura de 8 bits ficam na [fase 5](05-RV64.md).

### 3.2. Comprimidas (`C`, `Zce` e `Zcmop`)<sup>[5](#nota-5)</sup>

| Extensão | Constante | O que faz | Exige |
| :--- | :--- | :--- | :--- |
| `C` | `ISA_C` | Liga `ISA_ZCA` | Nenhuma |
| `Zca` | `ISA_ZCA` | Instruções comprimidas de inteiros (16 bits) | Nenhuma |
| `Zcb` | `ISA_ZCB` | Formas curtas adicionais de load, store e aritmética | `ISA_ZCA` |
| `Zcmp` | `ISA_ZCMP` | `push`, `pop` e movimentos em par | `ISA_ZCA`, sem `Zcd` |
| `Zcmt` | `ISA_ZCMT` | Salto por tabela com CSR `jvt` | `ISA_ZCA` e `ISA_ZICSR`, sem `Zcd` |
| `Zce` | `ISA_ZCE` | Grupo para microcontroladores (`Zca`, `Zcb`, `Zcmp`, `Zcmt`) | Membros |
| `Zcmop` | `ISA_ZCMOP` | Operações reservadas comprimidas | `ISA_ZCA` |
| `Zilsd` | `ISA_ZILSD` | Loads e stores de pares de registradores em RV32 | `RV32` |
| `Zclsd` | `ISA_ZCLSD` | Formas comprimidas de pares de registradores em RV32 | `ISA_ZILSD` e `ISA_ZCA`, sem `Zcf` |

Com `ISA_ZCA`, `IALIGN = 16`, desvios alinham a 2 bytes, a exceção de instrução desalinhada (causa 0) deixa de ocorrer, e instruções de 32 bits partidas entre palavras ou entre duas linhas da `icache` funcionam transparentemente. Depuração e trace distinguem instruções de 16 e 32 bits.

### 3.3. Manipulação de bits (`B`) e privilégio de microcontrolador (`U`, `Smpmp`, `Smepmp`, `Smrnmi`)

- **`B` e apoio a cripto:** `Zba`, `Zbb`, `Zbs` (grupo `B`), `Zbc`, `Zbkb`, `Zbkc` e `Zbkx` em RV32; as variantes de 64 bits e `Zkt` entram na [fase 7](07-LINUX-RV64.md).
- **Modo usuário `U` (`ISA_U`):** nível 0, `mstatus.MPP`, `MPRV`, `TW` (bloqueando `WFI` em modo U), `mcounteren`, `menvcfg`/`menvcfgh`, `ecall` de modo U (causa 8) e negação de CSRs privilegiados.
- **`Smpmp` (`PRIV_PMP_ENTRIES = 0, 16 ou 64`):** `pmpcfg0..15`, `pmpaddr0..63`, modos `OFF`, `TOR`, `NA4` e `NAPOT`, granularidade de 4 bytes e bit de trava `L`.
- **`Smepmp` (`ISA_SMEPMP`):** endurece o PMP para o modo máquina com o CSR `mseccfg` (`0x747`) e `mseccfgh` (`0x757`), implementando os bits `MML` (*Machine Mode Lockdown*, diferenciando permissões de `M` vs. `U` via `R = 0, W = 1` e impondo W^X em `M`), `MMWP` (*default-deny* em modo `M`) e `RLB` (controle de trava no boot). Exige `PRIV_PMP_ENTRIES` maior que zero.
- **`Smrnmi` (`ISA_SMRNMI`):** interrupção não mascarável retomável (`mnscratch`, `mnepc`, `mncause`, `mnstatus`, `mnret`) ligada até o topo do SoC.

### 3.4. Estratégia de certificação em três camadas no `Certification`

As extensões extras implementadas no núcleo não ganham perfil artificial. Toda a certificação no repositório `Certification` (ACT4) valida contra o **Sail** (`sail_riscv_sim`), o modelo formal de referência da RISC-V International, organizada em três camadas complementares:

| Camada | Papel | O que cobre |
| :--- | :--- | :--- |
| 1. Perfis da RISC-V | Conferência formal de perfil (`ISA_PROFILE`) no Tools, na elaboração e no ACT4 (Sail) | `RVI20U32` (sem `A`, `F` e `D`), `MC100-32` e `MC200-32` |
| 2. Perfis mínimos por extensão | Teste unitário de cada extensão em isolamento (`minimal_profiles.yaml`, ACT4 com Sail) | Na base `I`, `I`, `M`, `Zmmul`, `Zicsr`, `Zicntr`, `Zihpm`, `Zicclsm`, `Zifencei`, `Zimop`, `Zicond`, `Zihintntl`, `Zihintpause`, `Zca`, `Zcb`, `Zcmop`, `Zba`, `Zbb`, `Zbs`, `Zbc`, `Zbkc`, `Zbkb`, `Zbkx` e `PMP`; na base `E`, as oito pastas existentes em `tests/rv32e/` (`E`, `M`, `Zmmul`, `Zca`, `Zcb`, `Zba`, `Zbb` e `Zbs`) |
| 3. Perfis completos `RV32I` e `RV32E` | Teste de integração com todas as extensões do núcleo ligadas ao mesmo tempo (ACT4 com Sail) | `rv32im_full`, `rv32im_full_zifencei`, `rv32em_full` e `rv32em_full_zifencei` com todas as extensões RV32 implementadas ativas juntas |

Extensões já presentes no núcleo que ainda não possuem pasta na branch `act4` do `riscv-arch-test` (`Zcmp`, `Zcmt`, `Zilsd`, `Zclsd`, `Ztso`, `Sscofpmf`, `Smepmp`, `Smrnmi`, modo `U` completo, `Sdext` e `Sdtrig`) são validadas contra o Sail (onde suportado), por testes dirigidos, comparação instrução a instrução contra o Spike, provas formais e, no caso da depuração, `riscv-tests/debug`.

## 4. Depuração no chip e trace<sup>[6](#nota-6)</sup>

### 4.1. Depuração externa

```text
GDB  -->  OpenOCD  -->  JTAG  -->  DTM  -->  Debug Module  -->  núcleo e memória
```

| Parte | Constante | O que faz | Exige |
| :--- | :--- | :--- | :--- |
| `Sdext` | `ISA_SDEXT` | Modo de depuração no núcleo, parada e passo a passo | `ISA_ZICSR` |
| `Sdtrig` | `ISA_SDTRIG`, `DBG_TRIGGERS` | Gatilhos em instrução, dado, contagem, interrupção e exceção | `ISA_ZICSR` |
| Debug Module | `DBG_MODULE` | Controla os harts e acessa registradores e memória pelo núcleo | `ISA_SDEXT` |
| Transporte JTAG | `DBG_JTAG = PINS` ou `VIRTUAL` | Liga o computador ao Debug Module via DTM | `DBG_MODULE` |

| Grupo | Registradores e endereços |
| :--- | :--- |
| CSRs de gatilho (`Sdtrig`) | `tselect`–`tdata3` (`0x7A0`–`0x7A3`), `tinfo` (`0x7A4`), `tcontrol` (`0x7A5`) |
| CSRs de depuração (`Sdext`) | `dcsr` (`0x7B0`), `dpc` (`0x7B1`), `dscratch0` (`0x7B2`), `dscratch1` (`0x7B3`) |
| Debug Module (DMI) | `data0`–`data11` (`0x04`–`0x0F`), `dmcontrol`/`dmstatus` (`0x10`/`0x11`), `hartinfo` (`0x12`), `abstractcs`/`command`/`abstractauto` (`0x16`–`0x18`), `progbuf0+` (`0x20`), `authdata` (`0x30`), `sbcs`/`sbaddress0`/`sbdata0` (`0x38`/`0x39`/`0x3C`) |
| Instruções JTAG | `IDCODE` (`0x01`), `dtmcs` (`0x10`), `dmi` (`0x11`), `BYPASS` (`0x1F`) |

### 4.2. Trace completo (`E-Trace`, `N-Trace` e conectores)

O trace de instruções e dados (`E-Trace` 2.1), o trace Nexus (`N-Trace` 1.0), a interface `RHTI`, o *Trace Control Interface*, o funil, o `PIB`, o `ATB` e os conectores `MIPI20` e `Mictor-38` seguem integralmente [TRACE.md](TRACE.md). Nesta fase tudo fecha em simulação e síntese; a captura física pelos conectores na placa entra no portão FV da [fase 1.V](01V-PLACAS.md).

## 5. Passos e portões

O portão `PN.M` é o critério de pronto do passo N.M. O ACT4 é a suíte oficial de testes de arquitetura, validada no `Certification` contra o Sail (`sail_riscv_sim`), o modelo formal de referência da RISC-V International; o Spike atua na regressão rápida de programas, na comparação de trace e na depuração inicial.

### 5.1. Passo 1.1: Limpeza final de nomes, modularidade e `check-names` no CI

Encerra os resíduos da renomeação (`ISA_*`, `PRIV_*`, `MEM_*`, `SOC_*`, `OPT_*`, `INSTR_`/`DATA_`, `imem`/`dmem`, `instr=`/`data=`) nos repositórios restantes (`DOOM`, `Certification`, `Tests`, `Platform/sdk`, `PlatformApp`, `Insper-RISC-V`, `.github`), move os bancos de CSRs `U`, `Smpmp` e `Smrnmi` para suas pastas próprias e ativa `riscv-tools check-names` no CI de todos os repositórios.

- **Parâmetros:** todos os prefixos da seção 2.1
- **Depende de:** nenhum passo
- **Repositórios:** todos
- **Pronto quando (P1.1):** `check-names` verde no CI de todos os repositórios, nenhum nome antigo fora das exceções permitidas e síntese da DE0-CV preservada

### 5.2. Passo 1.2: Endereço físico `ADDR_BITS` sem mínimo fixo

Remove as premissas remanescentes de 32 bits e de largura mínima em `Platform`, `Memory`, `Certification` e `FreeRTOS`, adiciona a trava de `ADDR_BITS` com PMP (`<= 34` em RV32 e `<= 56` em RV64) no Tools e em `config_pkg.vhd`, e roda simulação, ACT4 e provas formais em mais de uma largura.

- **Parâmetros:** `address_bits`, `ADDR_BITS`, `PRIV_PMP_ENTRIES`
- **Depende de:** P1.1
- **Repositórios:** Common-Components, Tools, Core, Memory, Peripherals, Platform, FreeRTOS, Tests, Certification
- **Pronto quando (P1.2):** simulação, ACT4 e formal passam com `ADDR_BITS` abaixo de 16 bits e em 32 bits, acessos acima de `ADDR_BITS` não sofrem truncamento, e PMP acima do limite físico é recusado no Tools e na elaboração

### 5.3. Passo 1.3: Alinhamento de submódulos, CI verde e programas base C, C++ e Rust

Alinha a cascata de submódulos (`Common-Components` -> `Memory`/`Peripherals` -> `Core`/`Platform` -> `Insper-RISC-V` -> `Tests`/`Certification`), estabiliza o CI na `main` (`Tests` `regression` abaixo do limite de tempo, `Certification` ACT4 sem auto-cancelamento, `Insper-RISC-V` `embench` verde com `-std=gnu23`, `Platform` `check` verde), remove `NOLINTNEXTLINE` do `FreeRTOS` e versiona os programas equivalentes em C (`-std=gnu23`), C++ (`-std=gnu++23 -fno-exceptions -fno-rtti`) e Rust (edição 2024, `stable`) no CI de `Tests`, depurados no GDB e `rust-gdb` sobre o Spike.

- **Parâmetros:** nenhum novo
- **Depende de:** P1.1
- **Repositórios:** todos
- **Pronto quando (P1.3):** submódulos alinhados, CI verde na `main` de todos os repositórios, `FreeRTOS` passando no CI, e os três programas (C, C++ e Rust) dão o mesmo resultado na simulação e passam na depuração automatizada com GDB e `rust-gdb` sobre o Spike

### 5.4. Passo 1.4: Multiplicador e divisor parametrizáveis (`M` para FPGA e ASIC)

Propaga ao topo e certifica no ACT4 todas as variantes de `MUL_IMPL`, `MUL_RADIX`, `MUL_STAGES` e `DIV_RADIX` em RV32, registrando área e Fmax comparados.

- **Parâmetros:** `MUL_IMPL`, `MUL_RADIX`, `MUL_STAGES`, `DIV_IMPL`, `DIV_RADIX`
- **Depende de:** P1.3
- **Repositórios:** Common-Components, Tools, Core, Platform, Insper-RISC-V, Certification
- **Pronto quando (P1.4):** ACT4 passa em cada variante de `MUL_IMPL` e `DIV_RADIX`, e `FPGA_DSP` sintetiza igual ao padrão

### 5.5. Passo 1.5: Comprimidas (`C`, `Zce`, `Zcmop`, `Zilsd`, `Zclsd`), cache e FreeRTOS com `C` e threads POSIX e C11/C23

Declara `ISA_C` ligando `ISA_ZCA`, implementa `Zilsd` e `Zclsd` (pares de load e store em RV32, com trava contra `Zcf`), valida busca de 2 bytes com instrução de 32 bits partida entre palavras e cruzando linhas da `icache`, certifica `Zca`, `Zcb`, `Zcmop`, `Zcmp`, `Zcmt` e `Zce` em RV32 e coloca o `FreeRTOS` compilado com `C` e suporte de threads POSIX e ISO C (`threads.h`) na suíte do CI. A camada POSIX entrega `pthread` sobre o escalonador do `FreeRTOS` (`pthread_create`, `pthread_join`, `pthread_mutex_*`, `pthread_cond_*`, `pthread_once` e TLS via `picolibc`), um *wrapper* fino de `<threads.h>` do C11/C23 (`thrd_*`, `mtx_*`, `cnd_*`, `call_once`, `tss_*`) sobre essa camada `pthread`, variante sob demanda da `libstdc++` com `--threads posix` (usando `freertos_atomics.c` por seção crítica, sem `A`) para `std::thread`, `std::mutex`, `std::condition_variable` e `std::call_once` em C++, e um *wrapper* leve em Rust `no_std` sobre `FreeRTOS`/`pthread`.

- **Parâmetros:** `ISA_C`, `ISA_ZCA`, `ISA_ZCB`, `ISA_ZCMOP`, `ISA_ZCMP`, `ISA_ZCMT`, `ISA_ZCE`, `ISA_ZILSD`, `ISA_ZCLSD`; `libs-build --threads posix` (sem `A`)
- **Depende de:** P1.3
- **Repositórios:** Common-Components, Tools, Infra, Core, Memory, Platform, FreeRTOS, Tests, Certification
- **Pronto quando (P1.5):** `icache` trata instrução partida entre linhas, ACT4 (Sail) e testes dirigidos (Sail e Spike) passam para todo o grupo `Zce`/`Zcmop` e `Zilsd`/`Zclsd` (com recusa de `Zclsd` + `Zcf`), o `FreeRTOS` compilado com `C` passa no CI, e programas multithread leves em C (`pthread.h` e `threads.h` do C11/C23), C++ (`std::thread`, `std::mutex`, `std::condition_variable` e `std::call_once`) e Rust (*wrapper* `no_std` sobre `FreeRTOS`/`pthread`) executam em simulação sem `A`

### 5.6. Passo 1.6: Manipulação de bits (`B` e `Zbc`/`Zbk*`) em RV32

Propaga ao topo e certifica em RV32 as extensões `B` (`Zba`, `Zbb`, `Zbs`), `Zbc`, `Zbkb`, `Zbkc` e `Zbkx`, garantindo que programas em C, C++ e Rust gerem e executem as instruções.

- **Parâmetros:** `ISA_B`, `ISA_ZBA`, `ISA_ZBB`, `ISA_ZBS`, `ISA_ZBC`, `ISA_ZBKB`, `ISA_ZBKC`, `ISA_ZBKX`
- **Depende de:** P1.3
- **Repositórios:** Common-Components, Tools, Core, Platform, Tests, Certification
- **Pronto quando (P1.6):** ACT4 e testes em C, C++ e Rust com `-march` de `B` passam na simulação

### 5.7. Passo 1.7: Modo usuário `U`, `Smpmp`, `Smepmp` e `Smrnmi`

Corrige o registro de privilégio no `RVFI` (`trace_retire.vhd`) para reportar modo `U`, implementa `Smepmp` (`mseccfg`/`mseccfgh`, `MML`, `MMWP` e `RLB`), conclui a fiação de `Smrnmi` no SoC (`Platform` e `Insper-RISC-V`) e valida `ISA_U`, `PRIV_PMP_ENTRIES` (16 e 64), `ISA_SMEPMP` e `ISA_SMRNMI` no topo.

- **Parâmetros:** `ISA_U`, `PRIV_PMP_ENTRIES`, `ISA_SMEPMP`, `ISA_SMRNMI`
- **Depende de:** P1.3
- **Repositórios:** Common-Components, Tools, Core, Platform, Insper-RISC-V, Tests, Certification
- **Pronto quando (P1.7):** `RVFI` concorda com o Spike em modos M e U, `Smepmp` passa nos testes de permissão em cada modo (`MML`, `MMWP`, `RLB`) contra o Sail, o Spike e no formal, e os testes privilegiados e ACT4 (Sail, pasta `PMP`) passam no SoC completo

### 5.8. Passo 1.8: Certificação em três camadas (`RVI20U32`, `MC100-32`, `MC200-32`, mínimos e completos `I`/`E`)

Registra os três perfis da RISC-V (`RVI20U32` com opcionais exceto `A`, `F` e `D`, `MC100-32` e `MC200-32`, todos exigindo `ISA_ZTSO = true`) na tabela do Tools e na elaboração (`check_config`), recusa configurações incompletas indicando o que falta, amplia os perfis mínimos do `Certification` para cobrir toda extensão implementada que tenha pasta no ACT4 (bases `I` e `E`) e atualiza os perfis completos (`rv32im_full`, `rv32em_full` e variantes com `Zifencei`) com todas as extensões RV32 ligadas juntas.

- **Parâmetros:** `ISA_PROFILE` (`RVI20U32`, `MC100-32`, `MC200-32`), `ISA_ZTSO` (`true` nos três perfis); `minimal_profiles.yaml` completo para bases `I` e `E`
- **Depende de:** P1.2, P1.4, P1.5, P1.6 e P1.7
- **Repositórios:** Tools, Common-Components, Core, Tests, Certification
- **Pronto quando (P1.8):** os três perfis da RISC-V são conferidos no Tools e na elaboração (recusando item faltante com mensagem clara), todos os perfis mínimos por extensão (teste unitário) e os perfis completos nas bases `RV32I` e `RV32E` com todas as extensões ligadas (teste de integração) passam no ACT4 contra o Sail, as extensões sem pasta no ACT4 (`Zcmp`, `Zcmt`, `Sscofpmf`, `Smepmp`, `Smrnmi`, modo `U`) passam contra o Sail (onde suportado), o Spike e no formal, e os programas em C, C++ e Rust rodam na simulação

### 5.9. Passo 1.9: Modo de depuração (`Sdext`)

Implementa `Sdext`: entrada e saída de modo de depuração, parada, passo a passo (em 16 e 32 bits), `dcsr`, `dpc`, `dscratch0` e `dscratch1`.

- **Parâmetros:** `ISA_SDEXT`
- **Depende de:** P1.8
- **Repositórios:** Common-Components, Core, Tools
- **Pronto quando (P1.9):** na simulação o núcleo para, anda um passo em instruções de 16 e 32 bits e continua, e desligado o circuito é idêntico ao anterior

### 5.10. Passo 1.10: Debug Module e JTAG

Implementa o Debug Module e o transporte JTAG (DTM/DMI), acessando registradores e memória através do núcleo (comando abstrato ou buffer de programa), com modelo de JTAG em `cocotb` conectado ao OpenOCD.

- **Parâmetros:** `DBG_MODULE`, `DBG_JTAG = PINS` ou `VIRTUAL`
- **Depende de:** P1.9
- **Repositórios:** Core, Peripherals, Platform, Tools
- **Pronto quando (P1.10):** na simulação, com o JTAG simulado e OpenOCD, o GDB para, inspeciona registradores e memória e continua um programa, e `riscv-tests/debug` passa

### 5.11. Passo 1.11: Pontos de parada (`Sdtrig`)

Implementa `Sdtrig` para instruções e dados, com meta de ao menos 4 gatilhos de endereço de instrução, 4 de dado, 1 de contagem de instruções, 1 de interrupção e 1 de exceção.

- **Parâmetros:** `ISA_SDTRIG`, `DBG_TRIGGERS`
- **Depende de:** P1.9
- **Repositórios:** Core, Tools, Tests
- **Pronto quando (P1.11):** o GDB para num ponto de parada de hardware (em 16 e 32 bits) e numa escrita em variável, e os testes de gatilhos passam em `riscv-tests/debug` e contra Sail e Spike (e no ACT4 assim que a pasta `Sdtrig` existir no upstream)

### 5.12. Passo 1.12: Depuração no código (C, C++, Rust e semihosting)

Integra comandos de depuração no `Tools` e configuração no `VSCode` (incluindo suporte a C++ no editor), depurando C, C++ e Rust na simulação com console e leitura de arquivo do hospedeiro por *semihosting*.

- **Parâmetros:** `-g`, mapa e `-march` da plataforma
- **Depende de:** P1.10 e P1.11
- **Repositórios:** Infra, Tools, VSCode, Insper-RISC-V, Tests
- **Pronto quando (P1.12):** nas três linguagens, pelo terminal e pelo VS Code, parar numa linha, ver variáveis e pilha de chamadas, continuar, escrever no console e ler um arquivo do hospedeiro por *semihosting*

### 5.13. Passo 1.13: Interface de trace do hart (`RHTI`)

Implementa a interface `RHTI` de instruções (tipo em 4 bits, salto inferível em sequência, gatilho, contexto, privilégio M/U, tamanho 16/32 bits e tempo) e define a relação entre `DBG_TRACE` e `RVFI`. Ver [TRACE.md](TRACE.md).

- **Parâmetros:** `DBG_TRACE`
- **Depende de:** P1.11
- **Repositórios:** Core, Common-Components
- **Pronto quando (P1.13):** os sinais concordam com o `RVFI` em toda a suíte, inclusive em modo `U` e com instruções comprimidas

### 5.14. Passo 1.14: Codificador `E-Trace` de instruções

Implementa o algoritmo `E-Trace` 2.1 com modos obrigatórios, sincronização periódica, pacote de apoio padrão 2.1, fila e sinalização de trace perdido. Ver [TRACE.md](TRACE.md).

- **Parâmetros:** `DBG_TRACE`, `DBG_TRACE_FORMAT = ETRACE`
- **Depende de:** P1.13
- **Repositórios:** Core
- **Pronto quando (P1.14):** o caminho decodificado é igual ao executado e os pacotes conferem com o modelo de referência

### 5.15. Passo 1.15: Controle, envelope e destino em RAM

Implementa a *Trace Control Interface*, o envelope de pacotes e o destino em RAM própria (`DBG_TRACE_SINK = RAM`), com descarte e ressincronização ou parada do hart. O destino em memória do sistema (`SMEM`) entra no passo 4.3. Ver [TRACE.md](TRACE.md).

- **Parâmetros:** `DBG_TRACE_SINK = RAM`, `DBG_TRACE_RAM_KB`
- **Depende de:** P1.14
- **Repositórios:** Core, Peripherals, Platform, Tools
- **Pronto quando (P1.15):** o trace é configurado e lido por software e pelo Debug Module

### 5.16. Passo 1.16: Modos opcionais da `E-Trace`, filtros e tempo

Implementa endereço completo, exceção implícita, salto inferível, retorno implícito com contador ou pilha (`irets` da versão 2.1), preditor de desvios, cache de destinos, filtros, gatilhos e carimbo de tempo. Ver [TRACE.md](TRACE.md).

- **Parâmetros:** `DBG_TRACE_RETURN_MODE`, `DBG_TRACE_RETURN_STACK`, `DBG_TRACE_BPRED_BITS`, `DBG_TRACE_JTC_BITS`, `DBG_TRACE_TIME_BITS`
- **Depende de:** P1.15
- **Repositórios:** Core
- **Pronto quando (P1.16):** cada modo decodifica certo, ligado sozinho e em conjunto

### 5.17. Passo 1.17: Trace de dados (`E-Trace`)

Implementa a interface de dados da `RHTI` e os pacotes de loads, stores, acessos múltiplos (`Zcmp`) e CSRs, com opções de só endereços, só dados e separação de fluxo. Ver [TRACE.md](TRACE.md).

- **Parâmetros:** `DBG_TRACE_DATA` (exige `DBG_TRACE_FORMAT = ETRACE`)
- **Depende de:** P1.15
- **Repositórios:** Core, Common-Components
- **Pronto quando (P1.17):** os acessos reconstruídos conferem com os executados

### 5.18. Passo 1.18: Funil, pinos (`PIB`) e ponte `ATB`

Implementa o funil multi-fonte, o destino em pinos (`PIB` serial e paralelo de 1 a 16 bits com padrão de calibração e sequência de ociosidade) e a ponte `ATB`. Ver [TRACE.md](TRACE.md).

- **Parâmetros:** `DBG_TRACE_SINK`, `DBG_TRACE_PIB_WIDTH`
- **Depende de:** P1.15
- **Repositórios:** Peripherals, Platform
- **Pronto quando (P1.18):** duas fontes de teste saem separadas pela identificação do hart

### 5.19. Passo 1.19: Software da `E-Trace`

Implementa configuração, coleta, decodificação (validada contra um segundo decodificador independente) e visualização no VS Code. Ver [TRACE.md](TRACE.md).

- **Parâmetros:** `-g` e o `platform.yaml`
- **Depende de:** P1.12, P1.16, P1.17 e P1.18
- **Repositórios:** Tools, Infra, VSCode, Insper-RISC-V
- **Pronto quando (P1.19):** os programas em C, C++ e Rust são reconstruídos até a linha do código, na simulação

### 5.20. Passo 1.20: Codificador `N-Trace`

Implementa o protocolo `N-Trace` 1.0 sobre a mesma `RHTI` e os mesmos componentes de controle, nos modos `BTM` e `HTM`, com todas as mensagens da norma. Ver [TRACE.md](TRACE.md).

- **Parâmetros:** `DBG_TRACE_FORMAT = NTRACE`, `DBG_TRACE_NTRACE_MODE` (exige `DBG_TRACE_DATA = false`, `DBG_TRACE_BPRED_BITS = 0` e `DBG_TRACE_JTC_BITS = 0`)
- **Depende de:** P1.15
- **Repositórios:** Core, Common-Components, Tools
- **Pronto quando (P1.20):** nos dois modos, o caminho decodificado pelo código de referência é igual ao executado

### 5.21. Passo 1.21: Otimizações da `N-Trace`

Implementa salto inferível em sequência, retorno implícito (pilha até 32 níveis), histórico repetido, corte dos bits altos do endereço e registro de todos os saltos. Ver [TRACE.md](TRACE.md).

- **Parâmetros:** `DBG_TRACE_RETURN_MODE`, `DBG_TRACE_RETURN_STACK` (até 5)
- **Depende de:** P1.20 e P1.16
- **Repositórios:** Core, Tools
- **Pronto quando (P1.21):** cada otimização decodifica certo, ligada sozinha e em conjunto

### 5.22. Passo 1.22: Software da `N-Trace`

Integra configuração, coleta, decodificação e visualização da `N-Trace` na mesma ferramenta do passo 1.19, escolhendo o protocolo pelo `platform.yaml`. Ver [TRACE.md](TRACE.md).

- **Parâmetros:** `-g` e o `platform.yaml`
- **Depende de:** P1.19 e P1.21
- **Repositórios:** Tools, Infra, VSCode, Insper-RISC-V
- **Pronto quando (P1.22):** os programas em C, C++ e Rust são reconstruídos até a linha do código em `N-Trace`, na simulação

### 5.23. Passo 1.23: Conectores de trace nas placas (simulação e síntese)

Declara os pinos de `MIPI20` (cabeçalhos de 40 pinos na DE0-CV e DE2-115) e `Mictor-38` (`HSMC` na DE2-115) no `platform.yaml`, valida todas as regras de compartilhamento no Tools e testa calibração e captura em simulação. A prova física com adaptadora e sonda entra na [fase 1.V](01V-PLACAS.md). Ver [TRACE.md](TRACE.md).

- **Parâmetros:** `DBG_TRACE_CONNECTOR`, `DBG_TRACE_PIB_WIDTH`
- **Depende de:** P1.10, P1.18, P1.19 e P1.22
- **Repositórios:** Platform, Tools, Insper-RISC-V
- **Pronto quando (P1.23):** os pinos de `MIPI20` e `Mictor-38` estão declarados no `platform.yaml`, o Tools valida cada combinação, a síntese fecha com os pinos atribuídos, e a captura simulada recebe o padrão de calibração e decodifica `E-Trace` e `N-Trace` iguais ao executado

### 5.24. Passo 1.24: Reorganização de `Insper-RISC-V/src/`, extração de `Benchmarks` e conformidade

Reorganiza `Insper-RISC-V/src/` da divisão por família de FPGA para a estrutura por categoria da seção 2.4 (`src/test/MIN_I`, `src/test/MIN_E`, `src/test/PERIPHERALS`, `src/test/DEBUG`, `src/test/RV32E`, `src/test/RV32I`, `src/DOOM/<placa>`, `src/FreeRTOS/<placa>`, `src/example/<placa>` e `src/calibration/<placa>` para todas as placas suportadas em `Platform/boards`), extrai `benchmarks/embench/` (com `evidence/` e seus três workflows) para o repositório dedicado `insper-riscv/Benchmarks` (já existente, com `suite.yaml` apontando para `src/test/` e perfis explícitos de `C`/`Zce`, `B`, `MC100-32`, `MC200-32` e `RV32E` em `Core/profiles/`), atualiza `paths.yaml`, testes e geradores (`tests/python/`, `Makefile`, CI e referência de `platform_doom` no `DOOM`), e atualiza `docs/*/conformance/` (`pt-br` e `en`) com todas as extensões e perfis da fase.

- **Parâmetros:** árvore por categoria da seção 2.4 (`src/test`, `src/DOOM`, `src/FreeRTOS`, `src/example` e `src/calibration`); repositório `insper-riscv/Benchmarks`
- **Depende de:** P1.8 e P1.22
- **Repositórios:** Insper-RISC-V, Platform, Core, Tools, DOOM, FreeRTOS, Benchmarks
- **Pronto quando (P1.24):** todas as categorias em `Insper-RISC-V/src/` existem e passam em `make all` e no CI (incluindo os quatro modos de memória em `MIN_I`, `MIN_E`, `RV32E` e `RV32I` com os conjuntos exatos do ACT4 e `Zifencei` só no `external`, `PERIPHERALS` com `Zicsr` e todos os periféricos, `DEBUG` validando `RISC-V-Debug`, `DOOM` e `FreeRTOS` em `DE0-CV` e `DE2-115`, `example` com `Zicsr`, periféricos não-memória no `internal` e só caches sobre SDRAM/Flash/NOR/SRAM + todos os periféricos no `external`, e `calibration` preservada), `docs/*/conformance/` reflete a fase 1, `Insper-RISC-V` não carrega mais `benchmarks/embench/` nem os workflows de Embench, e `insper-riscv/Benchmarks` roda o Embench verde medindo inclusive `C`/`Zce` e `B`

### 5.25. Passo 1.25: Síntese completa da Fase 1

Registra ALMs, blocos de memória e Fmax na meta de 100 MHz para as plataformas reorganizadas (`src/example/`, `src/FreeRTOS/`, `src/DOOM/`), a base limpa, `MC200-32`, variantes de multiplicador e divisor, com e sem depuração, `E-Trace`, `N-Trace` e conectores.

- **Parâmetros:** meta de 100 MHz
- **Depende de:** P1.8, P1.12, P1.19, P1.22, P1.23 e P1.24
- **Repositórios:** Insper-RISC-V
- **Pronto quando (P1.25):** tabela de ALMs, blocos e Fmax registrada para cada combinação

## 6. Fechamento da fase (portão F1)

A fase fecha em simulação e síntese, sem placa. A seguinte é a [fase 1.V](01V-PLACAS.md), que leva todo este conjunto para a DE0-CV e a DE2-115.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | Base modular, multi-`ADDR_BITS`, plataformas reorganizadas em `Insper-RISC-V/src/` (`test`, `DOOM`, `FreeRTOS` e `example`), perfis `RVI20U32` (sem `A`/`F`/`D`), `MC100-32` e `MC200-32`, perfis mínimos de todas as extensões no ACT4 (Sail), perfis completos `RV32I` e `RV32E` com todas as extensões ligadas, `FreeRTOS` com `C` e threads POSIX (sem `A`), depuração (`Sdext`, `Sdtrig`, Debug Module), `E-Trace` (instruções e dados), `N-Trace` e conectores simulados | Testes por instrução, ACT4 (Sail), `riscv-tests/debug`, comparação de trace e regressão com Spike, formal e simulação |
| C | Os programas de fechamento (produto de matrizes com e sem compressão e multithread leve em `pthread.h` e `threads.h` sobre `FreeRTOS`, sem `A`), depurados com *semihosting* e reconstruídos por `E-Trace` e `N-Trace` | Simulação, depurado no GDB |
| C++ | Os mesmos programas, incluindo multithread leve com `std::thread`, `std::mutex` e `std::condition_variable` sobre `FreeRTOS` (sem `A`) | Simulação, depurado no GDB |
| Rust | Os mesmos programas, incluindo multithread leve com *wrapper* `no_std` sobre `FreeRTOS`/`pthread` (sem `A`) | Simulação, depurado no `rust-gdb` |

Os três programas dão o mesmo resultado e ficam versionados no repositório de testes, rodando no CI. As regras de cada linguagem estão em [TOOLCHAIN.md](TOOLCHAIN.md).

## 7. Infra

| O que falta | Opções | Recomendação |
| :--- | :--- | :--- |
| Testes da depuração | `riscv-tests/debug`; OpenOCD, GDB, `rust-gdb` e `cocotb` (já nas imagens) | Adicionar `riscv-tests/debug` nas imagens `:latest` |
| Segundos decodificadores de trace | Modelo Python da especificação `E-Trace` ou `riscv-etrace` (Rust); código de referência em C da `N-Trace` | Incluir um segundo decodificador `E-Trace` e o decodificador de referência `N-Trace` nas imagens `:latest` |

## 8. Notas

1. <a id="nota-1"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, capítulos 6 (`Zicsr`), 7 (`Zicntr`, `Zihpm`), 12 (`M`, `Zmmul`), 19 (`Ztso`), 35 (`Zilsd`, `Zclsd`) e 37 (nomes); [volume II (privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-privileged.pdf), capítulos 3 (`Sm`, PMP), 6 (`Smepmp`), 8 (`Smrnmi`) e 14 (`Sscofpmf`); [NEORV32](https://github.com/stnolting/neorv32) (referência de organização modular em VHDL, ver [REFERENCIAS.md](REFERENCIAS.md)).
2. <a id="nota-2"></a>[Manual RISC-V, volume I](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), seção 1.4 (memória); [volume II](https://docs.riscv.org/reference/isa/_attachments/riscv-privileged.pdf), seção 3.7 (PMP, 34 bits em RV32 e 56 em RV64).
3. <a id="nota-3"></a>[*RISC-V Profiles* 1.0](https://docs.riscv.org/reference/rva20-rvi20-rva22/_attachments/RISC-V_Profiles.pdf) (`RVI20U32` e `Zicclsm`) e modelos de microcontrolador `MC100-32` e `MC200-32` do programa de certificação RISC-V (`riscv-unified-db` e `riscv-arch-test`).
4. <a id="nota-4"></a>[Manual RISC-V, volume I](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), capítulo 12 (`M` e `Zmmul`), e vídeo sobre arquiteturas de multiplicador para FPGA e ASIC (<https://youtu.be/vDwLVl_A_Sk?t=896>).
5. <a id="nota-5"></a>[Manual RISC-V, volume I](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), capítulos 10 (`Zcmop`), 28 (`C`), 29 (`Zc*`) e 35 (`Zilsd`, `Zclsd`).
6. <a id="nota-6"></a>[*RISC-V Debug Specification* 1.0](https://docs.riscv.org/reference/debug/_attachments/riscv-debug-specification.pdf), [*RISC-V Semihosting* 1.0](https://docs.riscv.org/reference/semihosting/_attachments/riscv-semihosting.pdf), [*RISC-V RHTI* 1.0](https://docs.riscv.org/reference/hti/_attachments/riscv-hart-trace-interface.pdf), [*Efficient Trace for RISC-V* 2.1](https://docs.riscv.org/reference/e-trace/_attachments/riscv-trace-spec.pdf), [*Trace Control Interface* 1.0](https://docs.riscv.org/reference/trace-control-interface/_attachments/RISC-V-Trace-Control-Interface.pdf), [*Trace Encapsulation* 1.0](https://docs.riscv.org/reference/trace-encap/_attachments/e-trace-encap.pdf), [*RISC-V N-Trace* 1.0](https://docs.riscv.org/reference/nexus-trace/_attachments/RISC-V-N-Trace.pdf), [*RISC-V Trace Connectors* 1.0](https://docs.riscv.org/reference/trace-connectors/_attachments/RISC-V-Trace-Connectors.pdf) e manuais das placas em `Capstone/Docs/Altera` e `Capstone/Docs/Arduino` ([REFERENCIAS.md](REFERENCIAS.md)).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
