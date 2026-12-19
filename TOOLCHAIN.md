# Ferramentas de software: C, C++, Rust e depuração

## 1. Regra

Uma extensão só está pronta quando as ferramentas sabem usá-la. Hardware que passa nos testes e que o compilador não alcança não fecha o portão, o critério que libera o passo ou a fase seguinte.

| Prova | C e C++ | Rust |
| :--- | :--- | :--- |
| Compila um programa com a extensão ligada, e a instrução aparece no binário | `-march` e `-mabi` | alvo e `target-feature` |
| Roda na referência (o simulador Spike) e no núcleo com o mesmo resultado | Spike e simulação | Spike e simulação |
| A biblioteca padrão existe para a combinação | picolibc e libstdc++ | `core` e `alloc` |
| Depura no código-fonte | GDB | `rust-gdb` |

Onde o compilador não gera a instrução, a prova usa `asm` embutido nas três linguagens, e isso é registrado como limitação. Onde não existe alvo Rust estável, o Rust é dispensado e cobrado no portão indicado em [FASES-E-PORTOES.md](FASES-E-PORTOES.md).

## 2. Versão das linguagens

Todo o código do projeto usa os dialetos GNU.

| Linguagem | Opção | Norma de base |
| :--- | :--- | :--- |
| C | `-std=gnu23` | ISO/IEC 9899:2024<sup>[3](#nota-3)</sup> |
| C++ | `-std=gnu++23` | ISO/IEC 14882:2024 |
| Rust | edição 2024 | sem norma ISO |

No C++ a opção tem de ser escrita, porque o padrão do GCC 16 é o C++20.

As regras de cada linguagem são as dos [guias de contribuição da organização](https://github.com/insper-riscv/.github/tree/main/contributing), e valem para os programas de fechamento. As que mais pesam neste plano:

| Linguagem | Regra do guia |
| :--- | :--- |
| C e C++ | `-Wall -Wextra -Werror`, sem `-Wpedantic`, que reprovaria as extensões do `gnu23` |
| C e C++ | `asm` e `__builtin_*` só onde a norma não tem equivalente, com comentário do motivo |
| C++ | Em código embarcado, `-fno-exceptions` e `-fno-rtti` |
| Rust | Canal `stable`, sem *nightly* |
| Rust | `unsafe` proibido por padrão; o `asm!` fica num módulo próprio, com `// SAFETY:` |
| Todas | Sem comentário que silencie ferramenta |

### 2.1. Estado atual do que precisa mudar

| Onde precisa mudar | Hoje |
| :--- | :--- |
| Conferidor do *embench* no Insper-RISC-V (`check_oracle.py`) | `-std=gnu17` |
| DOOM (`scripts/test_*.c` e docs de placa) | `gnu17` em scripts auxiliares; `gnu99` em código de terceiros |
| Construção do GTKWave na Infra | `gnu17`, ferramenta de terceiros |
| Extensão do VS Code | Modelos de C e Rust, sem modelo de C++ nem `launch.json` |

O `riscv-tools`, o SDK da Platform e o FreeRTOS já usam `-std=gnu23` e `-std=gnu++23` sem `-Wpedantic` e Rust edição 2024. O DOOM (código de terceiros) e o GTKWave só mudam se compilarem sem alteração no fonte.

## 3. O que as imagens têm hoje

| Ferramenta | Estado |
| :--- | :--- |
| GCC 16 com front ends C e C++ | RV32 e RV64, com `picolibc`, `libstdc++` e `libs-build` sob demanda |
| Toolchain Linux `glibc` (`base-glibc`) | `riscv64-unknown-linux-gnu` multilib RV32 e RV64 |
| Rust (`stable`, edição 2024) | `rust-src` + geração sob demanda (`-Zbuild-std`) em RV32 e RV64, e `rust-gdb` |
| GDB e OpenOCD | GDB com Python e Guile; OpenOCD com alvo RISC-V (`remote_bitbang`, `jtag_vpi`, `usb_blaster`, `ftdi`) |
| Spike, Sail e `cocotb` | Presentes (Spike com `DEBUG_START` em `0x70000000`) |
| Verificador `check-multilib` | Implementado no Tools (`riscv-tools check-multilib`) |

Faltam nas imagens `riscv-tests/debug` e os segundos decodificadores de referência de `E-Trace` e `N-Trace`.

## 4. O que cada fase precisa

| Onde | C e C++ | Rust | Depuração e referência |
| :--- | :--- | :--- | :--- |
| Fase 1, `MC200-32`, depuração e trace | `-g`, `-march` com `m`, `b`, `zce`; `libs-build --threads posix`, `pthread` e `threads.h` (C11/C23) sobre `FreeRTOS` (sem `A`, `freertos_atomics.c`) para C e C++ (`std::thread`); *semihosting* | `-g`, `target-feature`, *wrapper* `no_std` sobre `FreeRTOS`/`pthread` (sem `A`), *semihosting* | GDB, `rust-gdb`, OpenOCD, `riscv-tests/debug` e decodificadores na simulação; na placa, fase 1.V |
| Fase 2, `A`, `S` e `Sv32` | Atômicas, revisão do `FreeRTOS` POSIX/`threads.h` para `A` nativas (sem `freertos_atomics.c`), CSRs e traps | `core::sync::atomic`, *wrapper* `no_std` com `A` e *crate* `riscv` | GDB com traps e tradução |
| Fase 3, Linux RV32 | Toolchain Linux (`base-glibc` / Buildroot) com threads POSIX e C11/C23 completos (`pthread.h`, `threads.h` e `std::thread`) | Dispensado até o F7 | GDB com o kernel |
| Fase 4, memória | `cbo.*` e `fence` por intrínsecos | `asm!` | Spike |
| Fase 5, RV64 | Bibliotecas 64 bits sob demanda | Alvo `riscv64imac` | GDB de 64 bits |
| Fase 6, `F`, `D`, `Q` e `Zfinx` | Variantes com float sob demanda (`F`, `D`, `Zfinx`); `asm` embutido para `Q` enquanto o GCC não o aceitar | `riscv32imafc` e `riscv64gc`; `asm!` para `Q` | Registradores `f` no GDB |
| Fase 7, Linux RV64 e perfis | Toolchain Linux 64 bits; `B`, `Zbc`, `Zbk*`, `Za*` | `riscv64gc` para Linux com `std::thread` nativo; `target-feature` estáveis | GDB e Spike |
| Fase 8, vários harts | Bibliotecas com `a` para Linux SMP e `FreeRTOS` SMP | Alvos com `a` para Linux SMP e `FreeRTOS` SMP | GDB com vários harts |
| Fase 9, CFI e virtualização | Versão com suporte, a conferir | Sem opção estável para CFI | Spike |
| Fase 10, vetores | Variantes `Zve*` e `V`, e intrínsecos RVV | `asm!` | Registradores `v` no GDB e no OpenOCD |
| Fase 11, criptografia | `-march` com `Zk*` e `Zvk*` | A conferir | Spike |
| Fase 12, TPU | `.insn`, por serem rascunhos | `asm!` | Modelo próprio |
| Trilha da GPU | Intrínsecos próprios com `.insn` | `asm!` e uma *crate* própria | Depurar uma thread por vez |
| Trilha da NPU | Biblioteca própria sobre registradores | *crate* própria | Modelo de referência em Python |

## 5. Depuração no código

| Camada | O que é preciso |
| :--- | :--- |
| Compilação | Informação de depuração (`-g`, DWARF) nas três linguagens |
| Depurador | GDB para C e C++, `rust-gdb` para Rust, ambos já nas imagens |
| Ligação com o alvo | OpenOCD pelo JTAG, simulado na fase 1 e da placa na 1.V |
| Antes da placa | Spike com OpenOCD, e um JTAG simulado em `cocotb` |
| Editor | Configuração de depuração na extensão do VS Code, para as três linguagens |
| Comando | O Tools sobe o OpenOCD e o GDB com o `-march` e o mapa da plataforma |

Os passos da depuração no hardware e no código são os 1.9 a 1.12.

### 5.1. Semihosting<sup>[2](#nota-2)</sup>

*Semihosting* é o programa no alvo pedindo console, arquivos e hora à máquina que o depura ou simula. Os serviços são os da norma de *semihosting* da Arm, e a RISC-V define só como chamá-los.

| Item | Regra |
| :--- | :--- |
| Chamada | Três instruções de 32 bits seguidas, mesmo com a extensão `C` |
| Operação e parâmetro | Número em `a0` e parâmetro em `a1`; o resultado volta em `a0`, tudo com `XLEN` bits |
| Memória virtual | Com tradução ligada, a sequência e os dados precisam estar na memória, senão o efeito não é definido |

```asm
slli x0, x0, 0x1f
ebreak
srai x0, x0, 7
```

As instruções ao redor do `ebreak` não têm efeito e só o distinguem de um ponto de parada comum. No passo 1.12, o OpenOCD, o Spike ou o QEMU atendem a chamada, a picolibc liga a sua camada de *semihosting* nos programas em C e C++, e o Rust usa uma *crate* equivalente. Sem depurador, o `ebreak` gera uma exceção comum, e um programa que vai rodar sozinho é ligado sem essa camada.

## 6. Bibliotecas em três níveis

As imagens de hoje têm 384 variantes, cerca de 13 GB dos 24,7 GB da imagem de compilação. Multiplicar por cada extensão nova não cabe.

| Nível | Regra |
| :--- | :--- |
| 1. Reaproveitar | Uma extensão que não muda a ABI usa a instrução no código do usuário e liga com a biblioteca base, que só não a usa por dentro |
| 2. Conjunto base | As imagens trazem as combinações das plataformas e dos perfis que existem, e não todas |
| 3. Sob demanda | A combinação que faltar é compilada uma vez e publicada, com chave formada por `march`, ABI e as versões do GCC e da picolibc |

Uma variante nova só se justifica quando muda a ABI (`E`, `F`, `D`) ou quando a própria libc ganha com a extensão (`B`, `V`). O cache é por combinação completa, porque imagens separadas por extensão não se somam numa combinação.

### 6.1. Conjunto base medido

Levantados os pares de `-march` e `-mabi` das plataformas, da matriz do Core, dos programas e da certificação, em 2026-12-13, com o GCC 16.1.0.

| Uso | Bibliotecas | Tamanho |
| :--- | :--- | :--- |
| Só as plataformas | `rv32i`/`ilp32` e `rv32im_zmmul`/`ilp32` | 55 MiB |
| Todos os pedidos | As duas anteriores, `rv32i_zmmul`/`ilp32`, `rv32e`/`ilp32e`, `rv32e_zmmul`/`ilp32e` e `rv32em_zmmul`/`ilp32e` | 168 MiB |
| As equivalentes em 64 bits, para a fase 7 | Seis variantes | 241 MiB a mais |

As demais 378 variantes não são escolhidas por pedido nenhum. Com o conjunto de todos os pedidos, a toolchain cai de cerca de 13 GiB para 0,55 GiB. A redução só vale depois de construir a imagem e conferir todos os pares nela, porque um GCC com menos variantes pode escolher de outro jeito.

### 6.2. Multithreading POSIX e C11/C23 (`FreeRTOS`, Linux e SMP)

O suporte a threads progride em etapas conforme o hardware ganha atômicas, MMU e vários harts, permitindo testar código concorrente leve em C (`pthread.h` e `threads.h` do C11/C23), C++ (`std::thread`) e Rust (*wrapper* `no_std`) já no fechamento da fase 1 (simulação) e da fase 1.V (placas).

| Fase | Ambiente | C e C++ | Rust |
| :--- | :--- | :--- | :--- |
| 1 e 1.V | `FreeRTOS` sem `A` | Camada `pthread` sobre `FreeRTOS`, *wrapper* fino de `threads.h` (C11/C23: `thrd_*`, `mtx_*`, `cnd_*`, `call_once`, `tss_*`) sobre `pthread`, TLS da `picolibc` e `libstdc++` via `libs-build --threads posix` com `freertos_atomics.c` (seção crítica) | *Wrapper* leve `no_std` sobre `FreeRTOS`/`pthread` |
| 2 | `FreeRTOS` com `A` | Mesma camada `pthread`/`threads.h` e `libstdc++` revisadas para atômicas em hardware (`LR`/`SC`/`AMO`), sem `freertos_atomics.c` | *Wrapper* `no_std` com `core::sync::atomic` |
| 3 | Linux RV32 (`glibc`) | Threads POSIX e C11/C23 nativos da `glibc` (`pthread.h`, `threads.h` e `std::thread`) com processos e arquivos | Dispensado até a fase 7 (alvo `linux-gnu` estável exige `F` e `D`) |
| 7 | Linux RV64 (`glibc`) | Threads POSIX e C11/C23 completos em 64 bits | `std::thread` nativo do `std` em `riscv64gc-unknown-linux-gnu` |
| 8 | Vários harts (SMP) | Paralelismo real no Linux SMP e no `FreeRTOS` SMP (`configNUMBER_OF_CORES > 1`, com `A`) | `std::thread` no Linux SMP e *wrapper* no `FreeRTOS` SMP |

## 7. Em qual biblioteca cada pedido cai

Medido na imagem de compilação em 2026-12-13, com `-print-multi-directory`.

| Pedido | Biblioteca escolhida | Observação |
| :--- | :--- | :--- |
| `rv32i`, `ilp32` | raiz (`rv32i`) | |
| `rv32im_zbb`, `ilp32` | `rv32im` | A libc não usa `Zbb` |
| `rv32im_zba_zbb_zbs` ou `rv32imb` | `rv32im` com `Zba`, `Zbb`, `Zbs` | |
| `rv32im_zicond`, `_zbc_zbkb_zbkx`, `_zknh`, `_zacas_zabha` | `rv32im` | Nível 1 |
| `rv32imac_zcb` | `rv32imac` | |
| `rv32im_zfinx`, `ilp32` | `rv32im` | Float em software dentro da libc |
| `rv32im_zve32x`, `ilp32` | `rv32im` | A libc não usa vetor |
| `rv32imv`, `ilp32` | `rv32imfd` | O `V` traz o `D`, então a biblioteca tem instruções de float |
| `rv64gcv`, `lp64d` | `rv64imafdc` | |
| `rv32imafdq` | **erro do compilador** | Este GCC não aceita o `Q` |

O passo de `Q` é o 6.2 da [fase 6](06-FLOAT.md). Ele depende de um compilador que o aceite, ou fica com `asm` embutido.

## 8. Verificador da escolha

Um comando recebe `-march` e `-mabi` e reprova quando a biblioteca escolhida não serve.

| Falha | Quando |
| :--- | :--- |
| ABI diferente | A biblioteca foi feita para outro `-mabi` |
| Instrução a mais | A biblioteca usa uma extensão que o pedido não tem |
| Queda na raiz | Nada combinou, e o GCC usou a biblioteca padrão sem avisar |
| Arquitetura errada | Largura de 32 e 64 bits trocada |

Ele informa, sem reprovar, as extensões pedidas que a biblioteca não usa. A conferência lê a arquitetura gravada nos objetos da biblioteca, e não só o nome do diretório.

## 9. ABI<sup>[1](#nota-1)</sup>

A ABI é o contrato binário entre os módulos compilados, e vale para C, C++ e Rust. Misturar bibliotecas de ABIs diferentes não liga.

| Assunto | O que a especificação fixa |
| :--- | :--- |
| Registradores e chamada | Quais são preservados e como argumentos e retornos passam |
| ABIs nomeadas | `ILP32`, `ILP32F`, `ILP32D` e `ILP32E` em 32 bits; `LP64`, `LP64F`, `LP64D` e `LP64Q` em 64 bits |
| Padrão recomendado | `ILP32D` em RV32G e `LP64D` em RV64G |
| `ILP32E` | Ainda em rascunho |
| Tipos | Tamanhos, alinhamentos e `va_list` de C e C++, com o apêndice próprio do Linux |
| Modelos de código | `medlow`, `medany` e código independente de posição |
| Binário ELF | Cabeçalho, relocações, atributos, ligação dinâmica e relaxamento do ligador |
| Armazenamento por thread | Os modelos de `TLS`, usados por threads no Linux e num RTOS |

A convenção das chamadas de sistema não é desta especificação, e sim do sistema operacional e da SBI. Os registradores de vetor não passam argumentos na convenção padrão.

| Onde o plano usa | O que se confere |
| :--- | :--- |
| Toda fase | O `-mabi` do programa e o da biblioteca são o mesmo |
| Fase 1 e FreeRTOS | `TLS` e o registrador de thread preservados na troca de contexto |
| Fases 3 e 7 | Toolchain de Linux com as regras do apêndice de Linux, carga de ELF e ligação dinâmica |
| Fase 6 | A passagem de `ILP32` e `LP64` para as ABIs com float em registrador |
| Trace e depuração | DWARF e nomes dos registradores iguais aos da ABI |

## 10. Notas

1. <a id="nota-1"></a>[*RISC-V ABIs Specification* 1.0](https://docs.riscv.org/reference/abi/_attachments/riscv-abi.pdf).
2. <a id="nota-2"></a>[*RISC-V Semihosting* 1.0](https://docs.riscv.org/reference/semihosting/_attachments/riscv-semihosting.pdf), capítulo 2.
3. <a id="nota-3"></a>Norma ISO/IEC 9899:2024 (C23), com cópia em `Capstone/Docs/Normas/ISO_IEC_9899_2024(en).pdf`. Ver [REFERENCIAS.md](REFERENCIAS.md).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
