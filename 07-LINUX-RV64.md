# Fase 7: Sv39, Linux em RV64 e perfis

## 1. O que entra

Esta fase leva a MMU a 64 bits, dá boot no Linux de 64 bits e completa as extensões que os perfis `RVA20`, `RVA22` e `RVB23` pedem. Os formatos, os campos do `satp` e o parâmetro `PRIV_MMU` estão em [02-ATOMICAS-E-PRIVILEGIO.md](02-ATOMICAS-E-PRIVILEGIO.md), e a interface de firmware em [03-LINUX-RV32.md](03-LINUX-RV32.md).

## 2. Extensões da tradução<sup>[1](#nota-1)</sup>

Acrescentam recursos sem criar um modo novo. A lista é a da especificação privilegiada de 01/2026.

| Extensão | Constante | O que faz | Exige |
| :--- | :--- | :--- | :--- |
| `Svade` | `ISA_SVADE` | Gera falha de página quando os bits de acessado ou sujo precisam ser ligados, e o software os liga | `PRIV_MMU` diferente de `NONE` |
| `Svadu` | `ISA_SVADU` | O hardware liga esses bits na própria tabela, com escolha em execução pelo bit `ADUE` do `menvcfg` | `PRIV_MMU` diferente de `NONE` e `ISA_ZAAMO` |
| `Svnapot` | `ISA_SVNAPOT` | Uma tradução cobre um bloco contíguo e alinhado de páginas, como 64 KiB, e ocupa uma entrada de TLB | `SV39` ou maior |
| `Svpbmt` | `ISA_SVPBMT` | Define o tipo de memória por página (sem cache ou entrada e saída), por cima do que a plataforma define | `SV39` ou maior |
| `Svinval` | `ISA_SVINVAL` | Separa a invalidação da TLB em instruções mais finas que o `sfence.vma`, para invalidar várias páginas de uma vez | `PRIV_MMU` diferente de `NONE` |
| `Svvptc` | `ISA_SVVPTC` | Garante que uma entrada que passa a válida seja vista em tempo limitado, sem o kernel precisar de `sfence.vma` | `PRIV_MMU` diferente de `NONE` |
| `Svrsw60t59b` | `ISA_SVRSW60T59B` | Deixa os bits 60 e 59 da entrada livres para o kernel | `SV39` ou maior |

Todas vêm desligadas, menos `ISA_SVADE`, que é o comportamento padrão deste núcleo quando há MMU. Cada exigência é verificada no pacote de configuração e no Tools.

### 2.1. Atualização da entrada pela `Svadu`

O hardware grava os bits de acessado e sujo numa operação atômica, pelo mesmo caminho das `AMO`. Ele relê a entrada, confere que continua igual à usada na tradução e só então grava. Uma escrita do kernel ou de outro hart no meio faz a tradução recomeçar.

## 3. Manipulação de bits<sup>[2](#nota-2)</sup>

A extensão `B` é a soma de `Zba`, `Zbb` e `Zbs`.

| Extensão | Constante | O que faz |
| :--- | :--- | :--- |
| `B` | `ISA_B` | Liga as três abaixo |
| `Zba` | `ISA_ZBA` | Somas com deslocamento, para calcular endereços |
| `Zbb` | `ISA_ZBB` | Contagem de zeros e de uns, rotação, mínimo, máximo, extensão de sinal e inversão de bytes |
| `Zbs` | `ISA_ZBS` | Ligar, desligar, inverter e ler um bit |

Fora da `B` ficam as extensões de multiplicação sem *carry* e de apoio à criptografia.

| Extensão | Constante | O que faz |
| :--- | :--- | :--- |
| `Zbc` | `ISA_ZBC` | Multiplicação sem *carry* (`clmul`, `clmulh`, `clmulr`) |
| `Zbkb` | `ISA_ZBKB` | Rotações, empacotamento e inversões de bits para criptografia |
| `Zbkc` | `ISA_ZBKC` | `clmul` e `clmulh`, com latência independente do dado |
| `Zbkx` | `ISA_ZBKX` | Permutação por tabela em registrador |

Cada ligação tem verificação no pacote de configuração e no Tools. Em RV64 entram também as versões sobre 32 bits.

### 3.1. O que muda no núcleo

| Parte | Mudança |
| :--- | :--- |
| Decode | Instruções novas nos opcodes `OP`, `OP-IMM` e nas versões `W` |
| ULA | Novas operações, algumas reaproveitando o somador e o deslocador |
| Compilador | As letras entram no `-march` |

A ULA está no caminho crítico. Uma operação que não fechar 100 MHz passa a levar um ciclo a mais.

## 4. Comprimidas adicionais

A `Zcb` e a `Zcmop` são exigidas pelo perfil `RVB23` (já presentes em RV32 na fase 1; aqui entram as formas de 64 bits). O que cada uma faz está em [01-FASE1-MC200-DEPURACAO.md](01-FASE1-MC200-DEPURACAO.md).

## 5. Atômicas adicionais<sup>[3](#nota-3)</sup>

A tabela das extensões está em [02-ATOMICAS-E-PRIVILEGIO.md](02-ATOMICAS-E-PRIVILEGIO.md).

### 5.1. Bloco de reserva

`Za64rs` e `Za128rs` não trazem instrução. Elas limitam o tamanho do bloco que o `LR` reserva.

| `MEM_RESERVATION_BYTES` | Atende |
| :--- | :--- |
| até 64 | `Za64rs` e `Za128rs` |
| 128 | `Za128rs` |

### 5.2. Pontos de atenção

- O `Zacas` lê três operandos, porque o valor comparado vem do próprio `rd`. O banco de registradores precisa de mais uma porta de leitura ou de um ciclo a mais.
- Em RV32, o `amocas.d` usa pares de registradores. Em RV64, o mesmo vale para o `amocas.q`.

## 6. Ponto flutuante adicional

A `Zfhmin` é exigida pelo `RVA22` e a `Zfa` pelo `RVB23`. O que cada uma faz está em [06-FLOAT.md](06-FLOAT.md).

## 7. Passos e portões

O portão `PN.M` é o critério de pronto do passo N.M. Uma decisão citada por número é uma escolha que o usuário aprova antes do passo; a lista está em [FASES-E-PORTOES.md](FASES-E-PORTOES.md). O ACT4 é a suíte oficial de testes de arquitetura validada contra o Sail (`sail_riscv_sim`) no `Certification`, e toda extensão `Z*`/`Sv*` nova desta fase deve ser certificada tanto em teste unitário (perfil mínimo isolado) quanto integrada no perfil completo de 64 bits, além de manter o fluxo ASIC verde no CI. O Spike atua na regressão rápida de programas e na comparação de trace.

### 7.1. Passo 7.0: MMU de 64 bits

Três a cinco níveis.

- **Parâmetros:** `PRIV_MMU = SV39`, `SV48` ou `SV57`; `ADDR_BITS` até 56
- **Depende de:** F6
- **Repositórios:** Core, Tools
- **Pronto quando (P7.0):** O mesmo critério em cada valor, e com MMU um `ADDR_BITS` acima de 56 é recusado no Tools e na elaboração

### 7.2. Passo 7.1: Extensões da tradução

As da seção 2.

- **Parâmetros:** `ISA_SVADE`, `SVADU`, `SVNAPOT`, `SVPBMT`, `SVINVAL`, `SVVPTC`, `SVRSW60T59B`
- **Depende de:** P7.0
- **Repositórios:** Core, Tools
- **Pronto quando (P7.1):** Ligada passa, desligada não muda o resultado, e a `Svadu` liga os bits por uma operação atômica

### 7.3. Passo 7.2: Linux RV64

O mesmo em 64 bits.

- **Parâmetros:** `PRIV_MMU = SV39`
- **Depende de:** P7.0
- **Repositórios:** Tools, Insper-RISC-V
- **Pronto quando (P7.2):** Na placa, um shell no console roda um programa em 64 bits

### 7.4. Passo 7.3: Zba em RV64

Leva a 64 bits (inclusive instruções `.uw`) as somas com deslocamento já presentes em RV32 na fase 1.

- **Parâmetros:** `ISA_ZBA`
- **Depende de:** P7.2
- **Repositórios:** Common-Components, Tools, Core
- **Pronto quando (P7.3):** Testes passam em RV64, e sem a extensão o núcleo é o de antes

### 7.5. Passo 7.4: Zbb em RV64

Leva a 64 bits as contagens, rotações, mínimo, máximo e bytes já presentes em RV32 na fase 1.

- **Parâmetros:** `ISA_ZBB`
- **Depende de:** P7.3
- **Repositórios:** Core
- **Pronto quando (P7.4):** Testes em RV32 e RV64

### 7.6. Passo 7.5: Zbs e a letra B em RV64

Leva a 64 bits as operações de um bit, com `ISA_B` ligando as três.

- **Parâmetros:** `ISA_ZBS`, `ISA_B`
- **Depende de:** P7.4
- **Repositórios:** Core, Tools
- **Pronto quando (P7.5):** Um programa de 64 bits compilado com `B` roda

### 7.7. Passo 7.6: Zbc em RV64

Leva a 64 bits a multiplicação sem carry já presente em RV32 na fase 1.

- **Parâmetros:** `ISA_ZBC`
- **Depende de:** P7.5
- **Repositórios:** Core, Tools
- **Pronto quando (P7.6):** Testes em RV32 e RV64

### 7.8. Passo 7.7: Zbkb, Zbkc e Zbkx em RV64

Leva a 64 bits o apoio à criptografia já presente em RV32 na fase 1.

- **Parâmetros:** `ISA_ZBKB`, `ISA_ZBKC`, `ISA_ZBKX`
- **Depende de:** P7.6
- **Repositórios:** Core, Tools
- **Pronto quando (P7.7):** Testes passam em RV32 e RV64

### 7.9. Passo 7.8: Zkt

Garante latência independente do dado nas instruções que a norma lista. Vale para o núcleo inteiro, inclusive multiplicadores que terminam mais cedo.

- **Parâmetros:** `ISA_ZKT`
- **Depende de:** P7.7
- **Repositórios:** Core, Tools
- **Pronto quando (P7.8):** Contagem de ciclos igual para qualquer operando

### 7.10. Passo 7.9: Zcb em RV64

Leva a 64 bits as formas curtas adicionais já presentes em RV32 na fase 1.

- **Parâmetros:** `ISA_ZCB`
- **Depende de:** P7.5
- **Repositórios:** Core, Tools
- **Pronto quando (P7.9):** Testes passam em RV64

### 7.11. Passo 7.10: Zcmop em RV64

Valida em 64 bits as operações reservadas comprimidas já presentes em RV32 na fase 1.

- **Parâmetros:** `ISA_ZCMOP`
- **Depende de:** F6
- **Repositórios:** Core, Tools
- **Pronto quando (P7.10):** Testes passam em RV64

### 7.12. Passo 7.11: Zacas

Compare-and-swap, com pares de registradores.

- **Parâmetros:** `ISA_ZACAS`
- **Depende de:** F6
- **Repositórios:** Core, Tools
- **Pronto quando (P7.11):** Testes, inclusive os de par

### 7.13. Passo 7.12: Zabha

Byte e meia palavra.

- **Parâmetros:** `ISA_ZABHA`
- **Depende de:** F6
- **Repositórios:** Core, Memory, Tools
- **Pronto quando (P7.12):** Cada posição na palavra

### 7.14. Passo 7.13: Zawrs

Espera em reserva.

- **Parâmetros:** `ISA_ZAWRS`
- **Depende de:** F6
- **Repositórios:** Core, Tools
- **Pronto quando (P7.13):** Acorda por escrita e por interrupção

### 7.15. Passo 7.14: Zalasr

`load-acquire` e `store-release`.

- **Parâmetros:** `ISA_ZALASR`
- **Depende de:** F6
- **Repositórios:** Core, Tools
- **Pronto quando (P7.14):** Testes de ordenação com um hart; a ordem entre harts é provada no passo 8.3

### 7.16. Passo 7.15: Zama16b e reserva

Acesso desalinhado atômico e bloco de reserva.

- **Parâmetros:** `ISA_ZAMA16B`; `MEM_RESERVATION_BYTES` até 64 ou 128
- **Depende de:** P7.11 a P7.14
- **Repositórios:** Core, Memory, Tools, Certification
- **Pronto quando (P7.15):** testes desalinhados e de reserva passam no ACT4 (Sail, unitário e integrado) e contra o Spike

### 7.17. Passo 7.16: Zfhmin e Zfh

Meia precisão (incluindo a integração com `Zhinxmin`/`Zhinx` da fase 6). O `Zfhmin` é exigido pelo `RVA22`.

- **Parâmetros:** `ISA_ZFHMIN`, `ISA_ZFH`
- **Depende de:** F6
- **Repositórios:** Core, Tools, Certification
- **Pronto quando (P7.16):** testes de meia precisão passam em TestFloat, no ACT4 (Sail, unitário e integrado) e no fluxo ASIC

### 7.18. Passo 7.17: Zfa

Instruções adicionais, exigidas pelo `RVB23`.

- **Parâmetros:** `ISA_ZFA`
- **Depende de:** F6
- **Repositórios:** Core, Tools, Certification
- **Pronto quando (P7.17):** `Zfa` passa no ACT4 (Sail, unitário e integrado), contra o Spike e no fluxo ASIC

### 7.19. Passo 7.18: Síntese, placa, ASIC e certificação de todos os perfis `RVA20`, `RVA22` e `RVB23`

Mede o custo das extensões da fase em FPGA e no fluxo ASIC e certifica no `Certification` (ACT4 contra o Sail) **todos** os perfis das famílias `RVA20` (`RVA20U64` e `RVA20S64`), `RVA22` (`RVA22U64` e `RVA22S64`) e `RVB23` (`RVB23U64` e `RVB23S64`) de [PERFIS.md](PERFIS.md), além dos perfis mínimos unitários de cada extensão nova da fase e do perfil completo integrado de `RV64`.

- **Parâmetros:** meta de 100 MHz; `ISA_PROFILE` (`RVA20U64`, `RVA20S64`, `RVA22U64`, `RVA22S64`, `RVB23U64`, `RVB23S64`)
- **Depende de:** P7.1, P7.2, P7.8, P7.9, P7.10, P7.15, P7.16 e P7.17
- **Repositórios:** Tools, Insper-RISC-V, Certification
- **Pronto quando (P7.18):** ALMs, blocos, área ASIC e Fmax registrados, cada perfil de `RVA20`, `RVA22` e `RVB23` é conferido no Tools e na elaboração e passa no `Certification` (ACT4 com Sail) junto dos perfis mínimos por extensão e do perfil completo `RV64`, e o software de referência roda na placa

## 8. Fechamento da fase (portão F7)

A fase só termina quando o hardware e o software passam. A seguinte começa depois do F7. Aqui o programa em Rust dispensado no portão F3 é cobrado, com o alvo `riscv64gc` para Linux, fechando o multithreading POSIX completo com `std::thread` nativo nas três linguagens.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | Boot do Linux de 64 bits, falhas de página em `Sv39`, cada extensão `Z*`/`Sv*` da fase (unitário e integrado) e todos os perfis `RVA20`, `RVA22` e `RVB23` | Placa, fluxo ASIC e `Certification` (ACT4 contra Sail) |
| C | Um programa de usuário com arquivo, processo, threads (`pthread.h` e `threads.h`), contagem de bits e tipos atômicos | Placa, depurado no GDB |
| C++ | O mesmo programa, com `std::thread` e `std::atomic` sobre Linux | Placa, depurado no GDB |
| Rust | O mesmo programa, com `std::thread` nativo do `std` sobre `riscv64gc` Linux | Placa, depurado no `rust-gdb` |

Os três programas dão o mesmo resultado e ficam versionados no repositório de testes. O CI os compila, e a execução sobre o Linux é na placa. As regras de cada linguagem estão em [TOOLCHAIN.md](TOOLCHAIN.md).

## 9. Infra

| O que falta | Opções | Recomendação |
| :--- | :--- | :--- |
| Variantes de biblioteca com as `Zb*` que o GCC atual não gera | Novas variantes na imagem do GCC; compilar só com `-march` e intrínsecos, sem variante | Sem variante nova, até um programa precisar |
| Referência para as `Za*` | Spike e Sail atualizados | Spike |
| Ordenação das atômicas | `herd7` com os testes *litmus* do RISC-V | `herd7` |
| Montar o sistema de 64 bits | Buildroot; `debootstrap` do Debian | Buildroot |

## 10. Notas

1. <a id="nota-1"></a>[Manual RISC-V, volume II (privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-privileged.pdf), edição 20260120, seções 12.7 (`Svnapot`), 12.8 (`Svpbmt`), 12.9 (`Svinval`), 12.10 (`Svadu`), 12.11 (`Svvptc`) e 12.12 (`Svrsw60t59b`). A `Svade` está descrita junto da `Svadu` e do bit `ADUE`.
2. <a id="nota-2"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, capítulos 13 a 17 (`Za*`), 24 e 26 (`Zfh`, `Zfa`), 29 (`Zcb`), 30 (`B`) e 32 (`Zbc`, `Zbk*`, `Zkt`).
3. <a id="nota-3"></a>Perfis RISC-V: [*RISC-V Profiles* 1.0](https://docs.riscv.org/reference/rva20-rvi20-rva22/_attachments/RISC-V_Profiles.pdf) (`RVA20`, `RVA22`), [*RVB23 Profile* 1.0](https://docs.riscv.org/reference/rvb23/_attachments/rvb23-profile.pdf) e [*RVA23* 1.0](https://docs.riscv.org/reference/rva23/_attachments/rva23-profile.pdf) (`Za64rs`, `Za128rs`, `Zama16b`). Ver [REFERENCIAS.md](REFERENCIAS.md).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
