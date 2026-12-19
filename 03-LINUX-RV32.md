# Fase 3: Linux em RV32

## 1. Ponto de partida

As fases anteriores entregam a depuração, as extensões `M`, `C` e `A`, os modos supervisor e usuário, a MMU `Sv32`, o temporizador e o PLIC. `Zicsr` e `Zifencei` o núcleo já tem. Ponto flutuante não é pré-requisito, porque o sistema é compilado com ponto flutuante em software. O Linux de 64 bits é da fase 7.

## 2. O que falta<sup>[1](#nota-1)</sup><sup>[2](#nota-2)</sup><sup>[3](#nota-3)</sup><sup>[4](#nota-4)</sup>

| Peça | Para quê |
| :--- | :--- |
| Interrupções de supervisor, com contexto próprio no PLIC (o controlador das interrupções externas) | Temporizador e periféricos tratados pelo kernel |
| Firmware SBI (*Supervisor Binary Interface*) | Serviços do modo máquina que o kernel pede |
| Árvore de dispositivos | Descrever o hardware ao kernel |
| Carregador e sistema de arquivos | Dar boot |

## 3. Memória da placa<sup>[5](#nota-5)</sup>

| Placa | SDRAM |
| :--- | :--- |
| DE0-CV | 64 MB |
| DE2-115 | 128 MB |

## 4. Interface de firmware (SBI)<sup>[2](#nota-2)</sup>

A *Supervisor Binary Interface* (SBI) é o conjunto de funções que o software de supervisor pede a quem está acima dele, o firmware em modo máquina ou o hipervisor. A chamada é um `ecall`.

| Item | Regra |
| :--- | :--- |
| Identificadores | `a7` leva a extensão (`EID`) e `a6` a função (`FID`) |
| Argumentos e retorno | Argumentos em `a0` a `a5`; o erro volta em `a0` e o valor em `a1` |
| Registradores | Todos preservados, menos `a0` e `a1` |
| Função ausente | Devolve `SBI_ERR_NOT_SUPPORTED` |
| Lista de harts | Máscara de até `XLEN` bits e o número do primeiro hart |
| Memória compartilhada | Endereço físico, em ordem *little-endian*, que o firmware confere quanto a acesso e permissão antes de usar |
| Extensão anunciada | Traz todas as funções da versão informada, salvo quando tem consulta própria |

Cada extensão da SBI 3.0 entra no passo indicado e todas devem ser implementadas (nenhuma fica como opcional no roteiro).

| Extensão | `EID` | O que faz | Quando é necessária | Passo |
| :--- | :--- | :--- | :--- | :--- |
| Base | `0x10` | Versão, implementação, `mvendorid`, `marchid`, `mimpid` e consulta de extensões | Sempre | 3.0 |
| `TIME` | `0x54494D45` | Programa o temporizador | Sem `Sstc` | 3.0 |
| `sPI` | `0x735049` | Interrupção entre harts | Sem `IMSIC` | 3.0 e 8.2 |
| `RFNC` | `0x52464E43` | `FENCE.I`, `SFENCE.VMA` e `HFENCE` em outros harts | Sem `IMSIC`; as `HFENCE` só com `H` | 3.0 e 9.8 |
| `HSM` | `0x48534D` | Liga, para, suspende e consulta harts | Sempre no boot padronizado da [plataforma de servidor](SERVIDOR.md) | 3.0 e 9.15 |
| `SRST` | `0x53525354` | Desliga e reinicia, a frio ou a quente | Desligar e reiniciar | 3.0 |
| `DBCN` | `0x4442434E` | Console de depuração | Console antes do *driver* | 3.0 |
| `DBTR` | `0x44425452` | Gatilhos de depuração para o supervisor | Pontos de parada do Linux | 3.0 |
| `PMU` | `0x504D55` | Contadores do hardware e do firmware | Sem `Sscsrind` e `Ssccfg` | 9.7 |
| `NACL` | `0x4E41434C` | Acelera um hipervisor dentro de outro | Hipervisor aninhado com `H` (obrigatória) | 9.10 |
| `STA` | `0x535441` | Tempo que o convidado ficou sem o hart | Contabilização de tempo roubado de convidado (obrigatória) | 9.10 |
| `FWFT` | `0x46574654` | Liga recursos do hardware para o supervisor | Controle de recursos de hardware no supervisor (obrigatória) | 9.1 |
| `SSE` | `0x535345` | Eventos que interrompem qualquer *trap* | Eventos prioritários de software e `RAS` (obrigatória) | 9.2 |
| `SUSP` | `0x53555350` | Suspende o sistema inteiro | Suspensão do sistema para memória (obrigatória) | 9.15 |
| `CPPC` | `0x43505043` | Controle de desempenho dos harts | Controle de desempenho na plataforma de servidor (obrigatória) | SRV.12 |
| `MPXY` | `0x4D505859` | Troca de mensagens com o microcontrolador de plataforma | Transporte `RPMI` na plataforma de servidor (obrigatória) | SRV.12 |

As extensões antigas, de `0x00` a `0x0F`, são opcionais e obsoletas, substituídas por `TIME`, `sPI`, `RFNC`, `SRST` e `DBCN`, e ficam desligadas. Há ainda faixas reservadas a experimentos (`0x08000000`), a fabricantes (`0x09000000`, com os 24 bits baixos do `mvendorid`) e à implementação do firmware (`0x0A000000`), que o projeto não usa.

## 5. Passos e portões

O portão `PN.M` é o critério de pronto do passo N.M. Uma decisão citada por número é uma escolha que o usuário aprova antes do passo; a lista está em [FASES-E-PORTOES.md](FASES-E-PORTOES.md). O ACT4 é a suíte oficial de testes de arquitetura validada contra o Sail (`sail_riscv_sim`) no `Certification`, e o Spike atua na regressão rápida de programas e na comparação de trace.

### 5.1. Passo 3.0: Firmware e carregador

OpenSBI, árvore de dispositivos e carga da imagem, com as extensões da seção 4 marcadas com 3.0. Antes de passar ao supervisor, o firmware configura a PMP, e um hart ligado pela `HSM` começa com `satp` zero, interrupções desligadas, o seu número em `a0` e o valor de quem o ligou em `a1`. A `DBTR` recebe os gatilhos numa memória compartilhada, instala, atualiza, liga e desliga, e nunca deixa o supervisor marcar o gatilho para o modo máquina ou de depuração externa.

- **Parâmetros:** PMP e `Smepmp` da fase 1; SBI 3.0 ou mais nova, com a extensão `DBTR`, para o kernel usar os pontos de parada do passo 1.11. O Tools recusa a `DBTR` sem `ISA_SDTRIG`
- **Depende de:** F2
- **Repositórios:** Tools, Insper-RISC-V
- **Pronto quando (P3.0):** O firmware imprime e passa ao modo supervisor, e um teste em modo supervisor chama cada função das extensões deste passo e recebe a resposta prevista na norma, inclusive os erros

### 5.2. Passo 3.1: Linux RV32

Kernel e sistema mínimo com Buildroot.

- **Parâmetros:** `PRIV_MMU = SV32`
- **Depende de:** P3.0
- **Repositórios:** Insper-RISC-V, Tests
- **Pronto quando (P3.1):** Na placa, um shell no console roda um programa

O passo 3.0 confere se o firmware escolhido exige proteção de memória física (PMP). O boot do Linux não cabe na simulação em GHDL, então o passo 3.1 se prova na placa, com o trace comparado ao Spike para depurar.

## 6. Fechamento da fase (portão F3)

A fase só termina quando o hardware e o software passam. A seguinte começa depois do F3. Aqui o alvo é `linux-gnu`, não o *bare-metal*, levando o multithreading POSIX da camada leve sobre `FreeRTOS` para `glibc` completa (com processos, arquivos e threads) em C e C++. O programa em Rust é dispensado, porque o alvo `linux-gnu` estável de Rust exige `F` e `D`, e é cobrado no portão F7.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | Boot do Linux, interrupções de temporizador e externas e cada extensão da SBI do passo 3.0 | Placa, com o Spike como referência |
| Firmware | Cada extensão da SBI implementada, com as respostas de erro | Testes em modo supervisor, no Spike, na simulação e na placa |
| C | Um programa de usuário com arquivo, processo e threads (`pthread.h` e `threads.h`) sobre `glibc` no Linux | Placa, depurado no GDB |
| C++ | O mesmo programa, com `std::thread` sobre `glibc` no Linux | Placa, depurado no GDB |

Os dois programas dão o mesmo resultado e ficam versionados no repositório de testes. O CI os compila, e a execução é na placa. As regras de cada linguagem estão em [TOOLCHAIN.md](TOOLCHAIN.md).

## 7. Infra

| O que falta | Opções | Recomendação |
| :--- | :--- | :--- |
| Testes da SBI | Testes de SBI do `kvm-unit-tests`; `sbi` do Linux em *selftests*; testes próprios | `kvm-unit-tests`, a conferir a cobertura |
| Toolchain para Linux, porque o atual é *bare-metal* com picolibc | Toolchain interna do Buildroot; `crosstool-ng` | Buildroot |
| Montar kernel e sistema de arquivos | Buildroot; Yocto | Buildroot |
| Firmware SBI e carregador | OpenSBI; RustSBI; U-Boot como carregador opcional | OpenSBI, sem U-Boot no começo |
| Árvore de dispositivos | `dtc` | `dtc`, gerada pelo Tools a partir do `platform.yaml` |
| Referência para depurar o boot | QEMU; Spike | QEMU para o software e Spike para comparar o trace |

## 8. Notas

1. <a id="nota-1"></a>[Manual RISC-V, volume II (privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-privileged.pdf), edição 20260120, capítulos 12 (nível supervisor) e 13 (`Sstc`, temporizador do supervisor).
2. <a id="nota-2"></a>[*RISC-V Supervisor Binary Interface* 3.0](https://docs.riscv.org/reference/sbi/_attachments/riscv-sbi.pdf). Chamada no capítulo 3, extensões nos capítulos 4 a 20 e faixas reservadas nos 21 a 23.
3. <a id="nota-3"></a>[*RISC-V Platform-Level Interrupt Controller Specification*](https://docs.riscv.org/reference/plic/_attachments/riscv-plic.pdf).
4. <a id="nota-4"></a>*Devicetree Specification*: <https://www.devicetree.org/specifications/>.
5. <a id="nota-5"></a>Terasic, [*DE0-CV User Manual*](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=139&No=921) (64 MB SDRAM), [*DE2-115 User Manual*](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=139&No=502) (128 MB SDRAM) e ISSI [*IS42S16320F*](https://www.issi.com/WW/pdf/42-45R-S86400F_16320F_32160F.pdf). Ver [REFERENCIAS.md](REFERENCIAS.md).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
