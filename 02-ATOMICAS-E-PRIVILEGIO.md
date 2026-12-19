# Fase 2: atômicas e privilégio em RV32

## 1. O que entra

A [fase 1](01-FASE1-MC200-DEPURACAO.md) já entrega o modo usuário `U` e a proteção de modo máquina (`Smpmp` e `Smepmp`), e a [fase 1.V](01V-PLACAS.md) valida o núcleo nas placas. Esta fase acrescenta o que falta para sustentar um kernel Linux em RV32 sobre o barramento e as caches atuais: as atômicas `A` (`Zaamo` e `Zalrsc`), os atributos físicos de memória (PMA), o modo supervisor `S`, a MMU `Sv32`, o temporizador do supervisor (`Sstc`), uma UART compatível com a 16550 e o PLIC completo. A extensão `A` também revisa o multithreading POSIX sobre o `FreeRTOS` vindo da fase 1, substituindo a emulação por seção crítica (`freertos_atomics.c`) por atômicas em hardware (`LR`, `SC` e `AMO`).

## 2. Atômicas (`A`)<sup>[1](#nota-1)</sup>

A extensão `A` é a soma de `Zaamo` e `Zalrsc`. As demais extensões atômicas entram na [fase 7](07-LINUX-RV64.md).

| Extensão | Constante | O que faz | Exige |
| :--- | :--- | :--- | :--- |
| `A` | `ISA_A` | Liga `Zaamo` e `Zalrsc` | Nenhuma |
| `Zaamo` | `ISA_ZAAMO` | Operações atômicas (`AMO`) de leitura, cálculo e escrita (`amoswap`, `amoadd`, `amoxor`, `amoand`, `amoor`, `amomin`, `amomax`, `amominu`, `amomaxu`) | Nenhuma |
| `Zalrsc` | `ISA_ZALRSC` | O par de reserva `LR` e `SC` | Nenhuma |

- No barramento nativo, com um hart, a `AMO` segura o caminho de dados enquanto lê, calcula e escreve.
- O `LR` marca uma reserva, e o `SC` só escreve se ela continuar válida. A interface entre o núcleo e a memória já leva o pedido e a resposta de acesso exclusivo que o passo 4.1 liga ao AXI4 e a fase 8 usa entre harts.
- `LR` e `SC` desalinhados geram exceção (o `Zicclsm` cobre apenas loads e stores comuns).

## 3. MMU (`Sv32`)<sup>[2](#nota-2)</sup>

### 3.1. Formatos

| Modo | Base | Endereço virtual | Níveis da tabela | Página | Endereço físico pela norma |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Sv32` | RV32 | 32 bits | 2 | 4 KiB | 34 bits |
| `Sv39` | RV64 | 39 bits | 3 | 4 KiB | 56 bits |

O passo 2.3 leva o endereço físico de RV32 com `Sv32` a até 34 bits. Uma tabela que aponte para cima do `ADDR_BITS` da plataforma gera falha de acesso. Os limites de `ADDR_BITS` estão em [01-FASE1-MC200-DEPURACAO.md](01-FASE1-MC200-DEPURACAO.md), seção 2.3.

### 3.2. Partes e fluxo de acesso

| Parte | Função |
| :--- | :--- |
| `satp` | Liga a tradução e aponta para a tabela raiz |
| TLB de instruções e TLB de dados | Guardam as traduções recentes |
| Percorredor da tabela (*page table walker*) | Em falta de TLB, lê a tabela na memória (inclusive superpáginas de 4 MiB) |
| Conferência de permissão | Bits de leitura, escrita, execução e usuário de cada página |
| `sfence.vma` | Descarta traduções antigas |

1. A TLB procura a página.
2. Se achar, confere a permissão e entrega o endereço físico.
3. Se não achar, o percorredor lê um nível da tabela por vez e preenche a TLB.
4. Se a entrada for inválida ou a permissão faltar, gera falha de página (causa 12 na busca, 13 no load e 15 no store).

Os bits de acessado (`A`) e sujo (`D`) geram falha quando precisam ser ligados, e o kernel os liga. Com vias da L1 de até 4 KiB, o índice da cache cabe no deslocamento dentro da página, permitindo ler TLB e cache em paralelo.

## 4. Atributos PMA e parâmetros<sup>[3](#nota-3)</sup>

| Item | Constante | O que faz | Exige |
| :--- | :--- | :--- | :--- |
| PMA | Nenhuma | Atributos fixos de cada região (cache, atomicidade, ordem e efeito colateral) vindos do mapa | Nenhuma |
| Modo supervisor | `PRIV_S_MODE` | Liga modo `S`, delegação de traps e `sret` (implica `ISA_U`) | `ISA_ZICSR` e `PRIV_M_INTERRUPTS` |
| MMU | `PRIV_MMU` | Maior modo de tradução (`NONE`, `SV32`, `SV39`, `SV48`, `SV57`) | `PRIV_S_MODE`, se diferente de `NONE` |

| `PRIV_MMU` | Base | Níveis | Modos aceitos no `satp` |
| :--- | :--- | :--- | :--- |
| `NONE` | RV32 ou RV64 | 0 | Sem tradução |
| `SV32` | Só RV32 | 2 | `Sv32` |
| `SV39` | Só RV64 | 3 | `Sv39` |
| `SV48` | Só RV64 | 4 | `Sv39` e `Sv48` |
| `SV57` | Só RV64 | 5 | `Sv39`, `Sv48` e `Sv57` |

O modo `SV32` entra nesta fase, e os modos de 64 bits entram no passo 7.0. Cada exigência é verificada no pacote de configuração e no Tools.

## 5. Valores

### 5.1. Modos, `satp` e entrada de página

| Campo | Valores |
| :--- | :--- |
| Modos de privilégio | 0 usuário, 1 supervisor, 2 reservado, 3 máquina |
| `satp.MODE` (RV32) | 0 `Bare`, 1 `Sv32` |
| `satp` (RV32) | `MODE` bit 31, `ASID` bits 30 a 22, `PPN` bits 21 a 0 |
| Entrada de página (bits 0 a 7) | `V`, `R`, `W`, `X`, `U`, `G`, `A`, `D` |
| Causas de exceção | 1/5/7 falha de acesso, 4/6 desalinhado, 8/9/11 `ecall` U/S/M, 12/13/15 falha de página, 16 trap duplo |

- `W = 1` com `R = 0` é reservado (salvo a pilha de sombra da fase 9 e o modo `MML` do `Smepmp` no `pmpcfg`).
- Superpágina desalinhada gera falha, e `D`, `A` e `U` em entrada não folha são reservados.
- Escrever um `MODE` não suportado no `satp` faz a escrita inteira ser ignorada.

## 6. Passos e portões

O portão `PN.M` é o critério de pronto do passo N.M. O ACT4 é a suíte oficial de testes de arquitetura validada contra o Sail (`sail_riscv_sim`) no `Certification` (em teste unitário por extensão nova e integrado com todas ligadas), todo bloco novo deve passar em `riscv-tools asic check`, e o Spike atua na regressão rápida de programas e na comparação de trace.

### 6.1. Passo 2.0: Atômicas `A` em RV32 e revisão do `FreeRTOS` POSIX

Implementa `Zaamo` e `Zalrsc` sobre o barramento nativo com um hart, já expondo a interface de acesso exclusivo entre núcleo e memória, e revisa o `FreeRTOS`, a camada `pthread` (e o *wrapper* `threads.h` sobre ela), a `libstdc++` (`--threads posix`) e o *wrapper* Rust `no_std` para usar atômicas nativas (`LR`/`SC`/`AMO`) no lugar de `freertos_atomics.c` (seção crítica).

- **Parâmetros:** `ISA_A`, `ISA_ZAAMO`, `ISA_ZALRSC`
- **Depende de:** FV
- **Repositórios:** Common-Components, Tools, Core, Memory, Platform, FreeRTOS, Tests, Certification
- **Pronto quando (P2.0):** ACT4 (Sail, unitário em `Zaamo`/`Zalrsc` e integrado no perfil completo) e testes passam, o trace de dados registra as atômicas, os programas multithread sobre `FreeRTOS` com POSIX e C11/C23 em C (`pthread.h` e `threads.h`), C++ (`std::thread`) e Rust (*wrapper* `no_std` com `core::sync::atomic`) rodam usando atômicas em hardware sem `freertos_atomics.c`, `asic check` passa, e sem `A` o núcleo é idêntico ao anterior

### 6.2. Passo 2.1: Atributos PMA do mapa

Gera e aplica os atributos físicos de memória (PMA) derivados do mapa da plataforma (cacheabilidade, atomicidade, ordenação e efeito colateral), integrados ao PMP e ao `Smepmp` da fase 1.

- **Parâmetros:** atributos por região no `platform.yaml`
- **Depende de:** FV
- **Repositórios:** Core, Common-Components, Platform, Tools
- **Pronto quando (P2.1):** acessos a regiões de periférico e memória obedecem aos atributos PMA gerados do mapa, recusando operações não permitidas pela região

### 6.3. Passo 2.2: Modo supervisor

Implementa os CSRs de supervisor, `sret` e delegação de traps (`medeleg` e `mideleg`), sobre o modo usuário `U` da fase 1.

- **Parâmetros:** `PRIV_S_MODE`
- **Depende de:** P2.1
- **Repositórios:** Core, Common-Components, Tools
- **Pronto quando (P2.2):** testes privilegiados em modos M, S e U passam no ACT4 (Sail) e contra o Spike

### 6.4. Passo 2.3: MMU de 32 bits (`Sv32`)

Implementa TLB, percorredor de tabela e superpáginas de 4 MiB, ampliando `ADDR_BITS` até 34 bits em RV32 com `Sv32` no barramento, nas caches e no PMP.

- **Parâmetros:** `PRIV_MMU = SV32`; `ADDR_BITS` até 34
- **Depende de:** P2.2
- **Repositórios:** Common-Components, Core, Memory, Platform, Tools
- **Pronto quando (P2.3):** testes de memória virtual passam com `ADDR_BITS` em 32 e 34, o PMP confere os bits 33 a 2, e acima de 32 sem `Sv32` a configuração é recusada no Tools e na elaboração

### 6.5. Passo 2.4: Interrupções e temporizador do supervisor e UART 16550

Implementa contexto de supervisor no PLIC, `Sstc` e uma UART compatível com a 16550 (interrupção, controle de fluxo e 115200 baud) para o firmware e o Linux.

- **Parâmetros:** `PRIV_S_MODE`, `ISA_SSTC`, `UART_MODEL = NATIVE` ou `NS16550`
- **Depende de:** P2.2
- **Repositórios:** Core, Peripherals, Platform
- **Pronto quando (P2.4):** um programa em modo supervisor recebe interrupções externas e do temporizador e comunica pela UART 16550

### 6.6. Passo 2.5: PLIC completo<sup>[4](#nota-4)</sup>

Implementa todas as regras de [PLIC.md](PLIC.md), com *gateway* de borda e registradores `WARL`.

- **Parâmetros:** `PLIC_SOURCES`, `PLIC_PRIORITY_BITS`, `PLIC_GATEWAY`
- **Depende de:** P2.4
- **Repositórios:** Peripherals, Platform, Tools
- **Pronto quando (P2.5):** um teste por regra passa, inclusive empate, limiar e borda durante o atendimento

### 6.7. Passo 2.6: Síntese e placa

Mede área e frequência com `A`, PMA, modo supervisor e MMU `Sv32` nas placas.

- **Parâmetros:** meta de 100 MHz
- **Depende de:** P2.0, P2.3 e P2.5
- **Repositórios:** Insper-RISC-V
- **Pronto quando (P2.6):** ALMs, blocos e Fmax registrados

## 7. Fechamento da fase (portão F2)

A fase só termina quando o hardware e o software passam. A [fase 3](03-LINUX-RV32.md) começa depois do F2.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | `LR`, `SC`, `AMO`, `FreeRTOS` com threads POSIX sobre atômicas nativas `A`, PMA, `sret`, `mret`, `sfence.vma`, `ecall` entre modos, falhas de página, temporizador `Sstc`, UART 16550 e PLIC | Testes por instrução, ACT4 (Sail), comparação de trace com o Spike, simulação e placa |
| C | Contador com tipos atômicos (`stdatomic.h`), multithread (`pthread.h` e `threads.h`) sobre `FreeRTOS` com `A` e um pequeno sistema que troca de modo com MMU, trata a exceção e volta | Simulação e placa, depurado no GDB |
| C++ | Os mesmos programas (`std::atomic`, `std::thread` sobre `FreeRTOS` com `A` e troca de modo) | Simulação e placa, depurado no GDB |
| Rust | Os mesmos programas (`core::sync::atomic`, *wrapper* multithread `no_std` sobre `FreeRTOS` com `A` e troca de modo) | Simulação e placa, depurado no `rust-gdb` |

Os três programas dão o mesmo resultado e ficam versionados no repositório de testes, rodando no CI. As regras de cada linguagem estão em [TOOLCHAIN.md](TOOLCHAIN.md).

## 8. Infra

| O que falta | Opções | Recomendação |
| :--- | :--- | :--- |
| Testes de memória virtual e atômicas | `riscv-tests` (ambiente `v`), testes privilegiados e de `A` do ACT4, Spike e Sail | ACT4 e `riscv-tests` |

## 9. Notas

1. <a id="nota-1"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, capítulo 13 (`A`, `Zalrsc`, `Zaamo`) e capítulo 18 (`RVWMO`).
2. <a id="nota-2"></a>[Manual RISC-V, volume II (privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-privileged.pdf), edição 20260120, seções 12.1.11 (`satp`) e 12.3 a 12.6 (`Sv32`, `Sv39`, `Sv48`, `Sv57`).
3. <a id="nota-3"></a>[Manual RISC-V, volume II (privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-privileged.pdf), edição 20260120, seções 3.6 e 3.7 (PMA e PMP) e capítulo 6 (`Smepmp`).
4. <a id="nota-4"></a>[*RISC-V PLIC*](https://docs.riscv.org/reference/plic/_attachments/riscv-plic.pdf) e manuais Terasic [DE0-CV](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=139&No=921) e [DE2-115](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=139&No=502). Ver [REFERENCIAS.md](REFERENCIAS.md).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
