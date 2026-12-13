# Fase 4: privilégio e plataforma em RV32

## 1. O que entra

O núcleo só tem o modo máquina. Esta fase acrescenta a proteção de memória (PMP), os modos supervisor e usuário, a MMU `Sv32` e a plataforma que um kernel pede, com temporizador e interrupções de supervisor, UART compatível com a 16550 e PLIC completo. Ela usa o barramento e as caches atuais.

## 2. MMU

### 2.1. Para que serve

Cada processo enxerga o seu próprio espaço de endereços. O kernel fica protegido dos programas, e um programa dos outros. Sem isso o Linux comum não roda.

### 2.2. Formatos<sup>[1](#nota-1)</sup>

| Modo | Base | Endereço virtual | Níveis da tabela | Página | Endereço físico pela norma |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Sv32` | RV32 | 32 bits | 2 | 4 KiB | 34 bits |
| `Sv39` | RV64 | 39 bits | 3 | 4 KiB | 56 bits |

O passo 4.2 leva o endereço físico de RV32 com `Sv32` a até 34 bits. Uma tabela que aponte para cima do `ADDR_BITS` da plataforma gera falha de acesso. Os limites estão em [01-RENOMEACAO.md](01-RENOMEACAO.md), seção 14.

### 2.3. Partes

| Parte | Função |
| :--- | :--- |
| `satp` | Liga a tradução e aponta para a tabela raiz |
| TLB de instruções e TLB de dados | Guardam as traduções recentes |
| Percorredor da tabela (*page table walker*) | Em falta de TLB, lê a tabela na memória |
| Conferência de permissão | Bits de leitura, escrita, execução e usuário de cada página |
| `sfence.vma` | Descarta traduções antigas |

### 2.4. Um acesso

1. A TLB procura a página.
2. Se achar, confere a permissão e entrega o endereço físico.
3. Se não achar, o percorredor lê um nível da tabela por vez e preenche a TLB.
4. Se a entrada for inválida ou a permissão faltar, há falha de página: causa 12 na busca, 13 no load e 15 no store.

As entradas também têm os bits de acessado e sujo. O núcleo gera falha quando precisam ser ligados, e o kernel os liga.

### 2.5. Efeito no timing

Se cada via da L1 não passar de 4 KiB, o índice da cache cabe no deslocamento dentro da página, que a tradução não muda. A TLB e a cache podem então ser lidas em paralelo.

## 3. Modo máquina e proteção<sup>[2](#nota-2)</sup>

A proteção vem junto do modo supervisor. As demais extensões privilegiadas são do passo 11.0.

| Item | Constante | O que faz | Exige |
| :--- | :--- | :--- | :--- |
| PMP | `PRIV_PMP_ENTRIES` (0, 16 ou 64) | Regiões de memória física com permissão, controladas pelo modo máquina | `ISA_ZICSR` |
| `Smepmp` | `ISA_SMEPMP` | Restringe também o próprio modo máquina | `PRIV_PMP_ENTRIES` maior que zero |
| PMA | nenhuma | Atributos fixos de cada região: cache, atomicidade, ordem e efeito colateral, vindos do mapa | nenhuma |

Cada exigência tem verificação no pacote de configuração e no Tools.

## 4. Parâmetros

| Parâmetro | Exige | Significado |
| :--- | :--- | :--- |
| `PRIV_S_MODE` | `ISA_ZICSR` e `PRIV_M_INTERRUPTS` | Modos supervisor e usuário |
| `PRIV_MMU` | `PRIV_S_MODE`, se diferente de `NONE` | Maior modo de tradução: `NONE`, `SV32`, `SV39`, `SV48` ou `SV57` |

| `PRIV_MMU` | Base | Níveis | Modos que o software pode escolher no `satp` |
| :--- | :--- | :--- | :--- |
| `NONE` | RV32 ou RV64 | 0 | sem tradução |
| `SV32` | só RV32 | 2 | `Sv32` |
| `SV39` | só RV64 | 3 | `Sv39` |
| `SV48` | só RV64 | 4 | `Sv39` e `Sv48` |
| `SV57` | só RV64 | 5 | `Sv39`, `Sv48` e `Sv57` |

O parâmetro define o hardware, e o software escolhe em execução um dos modos que ele aceita. A norma exige que um modo maior aceite também os menores. O percorredor é um só, com o número de níveis por parâmetro, e aceita superpáginas, que o Linux usa.

As exigências e a base de cada modo são verificadas no pacote de configuração e no Tools. A MMU funciona com os dois barramentos.

O modo `SV32` é desta fase, e os modos de 64 bits são do passo 9.0.

## 5. Valores

### 5.1. Modos de privilégio

| Valor | Modo |
| :--- | :--- |
| 0 | usuário |
| 1 | supervisor |
| 2 | reservado |
| 3 | máquina |

### 5.2. `satp.MODE`

| Base | Valor | Modo |
| :--- | :--- | :--- |
| RV32 | 0 | `Bare` |
| RV32 | 1 | `Sv32` |
| RV64 | 0 | `Bare` |
| RV64 | 8 | `Sv39` |
| RV64 | 9 | `Sv48` |
| RV64 | 10 | `Sv57` |
| RV64 | 11 | reservado para `Sv64` |

### 5.3. Campos do `satp`

| Base | `MODE` | `ASID` | `PPN` |
| :--- | :--- | :--- | :--- |
| RV32 | bit 31 | bits 30 a 22 | bits 21 a 0 |
| RV64 | bits 63 a 60 | bits 59 a 44 | bits 43 a 0 |

### 5.4. Bits da entrada de página

| Bit | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Nome | `V` | `R` | `W` | `X` | `U` | `G` | `A` | `D` |

### 5.5. Causas de exceção ligadas à memória

| Causa | Exceção |
| :--- | :--- |
| 1, 5, 7 | falha de acesso na busca, no load e no store |
| 4, 6 | load e store desalinhados |
| 8, 9, 11 | `ecall` de usuário, supervisor e máquina |
| 12, 13, 15 | falha de página na busca, no load e no store |
| 16 | trap duplo |

### 5.6. `pmpcfg`

| Campo | Valor |
| :--- | :--- |
| `R`, `W`, `X` | bits 0, 1 e 2 |
| `A` (bits 4 e 3) | 0 desligado, 1 `TOR`, 2 `NA4`, 3 `NAPOT` |
| `L` | bit 7 |

### 5.7. Regras da entrada de página

- `W` = 1 com `R` = 0 é reservado, salvo a pilha de sombra da fase 11.
- Em RV64, os bits 63, 62 e 61 e de 60 a 54 geram falha de página se ligados sem a extensão correspondente.
- Superpágina desalinhada gera falha. `D`, `A` e `U` em entrada que não é folha são reservados.
- O endereço virtual precisa ser canônico: em `Sv39`, os bits 63 a 39 iguais ao bit 38.
- Escrever um `MODE` não suportado no `satp` faz a escrita inteira ser ignorada.

### 5.8. Regras do PMP

- `R` = 0 com `W` = 1 é reservado, salvo no modo `MML` do `Smepmp`. Os bits 6 e 5 são zero.
- `NA4` não existe quando a granularidade passa de 4 bytes.
- `pmpaddr` guarda os bits 33 a 2 do endereço em RV32 e 55 a 2 em RV64.

## 6. Passos e portões

O portão `PN.M` é o critério de pronto do passo N.M. Uma decisão citada por número é uma escolha que o usuário aprova antes do passo; a lista está em [FASES-E-PORTOES.md](FASES-E-PORTOES.md). O Spike é o simulador de referência da RISC-V, e o ACT4 é a suíte oficial de testes de arquitetura.

### 6.1. Passo 4.0: Proteção do modo máquina

PMP, `Smepmp` e atributos vindos do mapa. Vem antes do supervisor porque o firmware a usa.

- **Parâmetros:** `PRIV_PMP_ENTRIES = 0`, `16` ou `64`; `ISA_SMEPMP`
- **Depende de:** F3
- **Repositórios:** Core, Common-Components, Tools
- **Pronto quando (P4.0):** Testes de permissão em cada modo

### 6.2. Passo 4.1: Supervisor e usuário

CSRs, `sret`, delegação de traps.

- **Parâmetros:** `PRIV_S_MODE`
- **Depende de:** P4.0
- **Repositórios:** Core, Common-Components, Tools
- **Pronto quando (P4.1):** Testes privilegiados contra o Spike

### 6.3. Passo 4.2: MMU de 32 bits

TLB, percorredor e superpáginas de 4 MiB. A regra `ADDR_BITS <= XLEN` passa a aceitar até 34 bits em RV32 com `Sv32`, e o barramento, as caches e o PMP passam a levar os bits a mais.

- **Parâmetros:** `PRIV_MMU = SV32`; `ADDR_BITS` até 34
- **Depende de:** P4.1
- **Repositórios:** Common-Components, Core, Memory, Platform, Tools
- **Pronto quando (P4.2):** Testes de memória virtual com as caches atuais, com `ADDR_BITS` em 32 e em 34, o PMP confere os bits 33 a 2, e acima de 32 sem `Sv32` a configuração é recusada no Tools e na elaboração

### 6.4. Passo 4.3: Interrupções e temporizador do supervisor

Contexto de supervisor no PLIC, temporizador próprio e uma UART compatível com a 16550, que o Linux e o firmware reconhecem sem driver novo, com interrupção, controle de fluxo e 115200 baud.

- **Parâmetros:** `PRIV_S_MODE`, `ISA_SSTC`, `UART_MODEL = NATIVE` ou `NS16550`
- **Depende de:** P4.1
- **Repositórios:** Core, Peripherals, Platform
- **Pronto quando (P4.3):** Programa em modo supervisor recebe os dois

### 6.5. Passo 4.4: PLIC completo

Todas as regras de [PLIC.md](PLIC.md), com *gateway* de borda (o detector de borda de cada fonte) e registradores `WARL` (aceitam qualquer escrita e devolvem só valores legais).

- **Parâmetros:** `PLIC_SOURCES`, `PLIC_PRIORITY_BITS`, `PLIC_GATEWAY`
- **Depende de:** P4.3
- **Repositórios:** Peripherals, Platform, Tools
- **Pronto quando (P4.4):** Um teste por regra passa, inclusive empate, limiar e borda durante o atendimento

### 6.6. Passo 4.5: Síntese e placa

Mede com e sem supervisor e MMU.

- **Parâmetros:** meta de 100 MHz
- **Depende de:** P4.2 e P4.4
- **Repositórios:** Insper-RISC-V
- **Pronto quando (P4.5):** ALMs, blocos e Fmax registrados

## 7. Fechamento da fase (portão F4)

A fase só termina quando o hardware e o software passam. A seguinte começa depois do F4.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | `sret`, `mret`, `sfence.vma`, `ecall` entre modos, falhas de página, PMP, temporizador, UART e PLIC | Testes por instrução, testes de arquitetura, comparação com o Spike, simulação e placa |
| C | Um pequeno sistema que troca de modo, trata a exceção e volta | Simulação e placa, depurado no GDB |
| C++ | O mesmo programa | Simulação e placa, depurado no GDB |
| Rust | O mesmo programa | Simulação e placa, depurado no `rust-gdb` |

Os três programas dão o mesmo resultado e ficam versionados no repositório de testes, rodando no CI. As regras de cada linguagem estão em [TOOLCHAIN.md](TOOLCHAIN.md).

## 8. Infra

| O que falta | Opções | Recomendação |
| :--- | :--- | :--- |
| Testes de memória virtual | `riscv-tests` (ambiente `v`); testes privilegiados do ACT4; Sail como referência | ACT4 e `riscv-tests` |

## 9. Notas

1. <a id="nota-1"></a>[Manual RISC-V, volume II (privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-privileged.pdf), edição 20260120, seções 12.1.11 (`satp`) e 12.3 a 12.6 (`Sv32`, `Sv39`, `Sv48`, `Sv57`). A seção 12.3.2 traz o algoritmo de tradução.
2. <a id="nota-2"></a>[Manual RISC-V, volume II (privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-privileged.pdf), edição 20260120, seções 3.6 e 3.7 (PMA e PMP) e capítulos 4 (`Smstateen`), 5 (`Smcsrind`), 6 (`Smepmp`), 8 (`Smrnmi`), 10 e 17 (`Smdbltrp` e `Ssdbltrp`) e 18 (mascaramento de ponteiro).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
