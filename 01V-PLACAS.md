# Fase 1.V: validação nas placas

## 1. O que entra

A [fase 1](01-FASE1-MC200-DEPURACAO.md) se prova inteira em simulação e síntese, incluindo a base modular, os alvos `RVI20U32` (sem `A`, `F` e `D`), `MC100-32` e `MC200-32`, o `FreeRTOS` com `C` e threads POSIX (sem `A`), a depuração no chip e o trace completo. Esta fase leva esse resultado para as placas DE0-CV e DE2-115<sup>[1](#nota-1)</sup>, antes de a [fase 2](02-ATOMICAS-E-PRIVILEGIO.md) abrir as atômicas `A`, o modo supervisor e a MMU `Sv32`. Ela não traz extensão nem circuito novo: o que falhar na placa é corrigido aqui, no repositório de onde vem o defeito.

A síntese não precisa de placa, então a área e a frequência continuam sendo medidas em cada passo. A placa prova o que a simulação não alcança:

- o *timing* real com o clock da placa;
- a travessia entre domínios de clock;
- a SDRAM e os demais chips da placa;
- o JTAG (`PINS` e `VIRTUAL`) e os pinos dos conectores de trace<sup>[2](#nota-2)</sup>.

## 2. Passos

O portão `PV.N` é o critério de pronto do passo V.N.

### 2.1. Passo V.1: Núcleo `MC200-32` e SoC na placa

Os programas de fechamento em C, C++ e Rust (incluindo os testes multithread leves em `pthread.h`, `threads.h`, `std::thread` e *wrapper* Rust `no_std`), a suíte de testes e o `FreeRTOS` compilado com `C` e threads POSIX e C11/C23 (sem `A`) rodam nas duas placas a partir das plataformas reorganizadas em `Insper-RISC-V/src/` (`src/FreeRTOS/`, `src/DOOM/` e `src/example/` para `DE0-CV` e `DE2-115`), com o SoC dividido, a tabela de periféricos, as variantes do multiplicador e do divisor e o conjunto completo `RVI20U32`, `MC100-32` e `MC200-32`.

- **Depende de:** F1
- **Repositórios:** Tests, Insper-RISC-V
- **Pronto quando (PV.1):** os três programas (inclusive multithread leve em C, C++ e Rust) e o `FreeRTOS` dão na placa o mesmo resultado da simulação, e a suíte passa

### 2.2. Passo V.2: Depuração na placa

GDB e `rust-gdb` ligados ao núcleo pelo OpenOCD, com o transporte `DBG_JTAG = PINS` (adaptador JTAG externo) e `VIRTUAL` (pelo cabo de programação). O transporte `VIRTUAL` só existe na placa, então é aqui que ele se prova.

- **Depende de:** PV.1
- **Repositórios:** Peripherals, Platform, Tools, VSCode, Insper-RISC-V
- **Pronto quando (PV.2):** nas três linguagens, pelo terminal e pelo VS Code, parar numa linha (em instruções de 16 e 32 bits), ver variáveis e pilha de chamadas, andar passo a passo, continuar, usar *semihosting* e parar numa escrita em variável

### 2.3. Passo V.3: Trace e conectores na placa

Os traces `E-Trace` (instruções e dados) e `N-Trace`, com destino em RAM e pelos pinos, incluindo os conectores `MIPI20` e `Mictor-38` do passo 1.23 com placa adaptadora e sonda ou segunda placa. A captura pelos pinos começa pelo padrão de calibração.

- **Depende de:** PV.2
- **Repositórios:** Platform, Tools, Insper-RISC-V
- **Pronto quando (PV.3):** os programas em C, C++ e Rust são reconstruídos da captura da placa até a linha do código em `E-Trace` e `N-Trace`, a sonda ou segunda placa recebe o padrão de calibração e o trace pelos conectores do passo 1.23, e a frequência útil dos pinos fica registrada

## 3. Fechamento da fase (portão FV)

A [fase 2](02-ATOMICAS-E-PRIVILEGIO.md) começa depois do FV.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | Suíte de testes, `RVI20U32`, `MC100-32`, `MC200-32`, `FreeRTOS` com `C` e threads POSIX (sem `A`), parada, passo a passo, gatilhos, Debug Module, trace `E-Trace`, `N-Trace` e conectores de trace | DE0-CV e DE2-115 |
| C | Os programas da fase 1 (incluindo multithread leve em `pthread.h` e `threads.h` sobre `FreeRTOS`), depurados e reconstruídos pelo trace | Placa, com GDB |
| C++ | Os mesmos programas (incluindo `std::thread` sobre `FreeRTOS`), depurados e reconstruídos pelo trace | Placa, com GDB |
| Rust | Os mesmos programas (incluindo *wrapper* `no_std` sobre `FreeRTOS`/`pthread`), depurados e reconstruídos pelo trace | Placa, com `rust-gdb` |

## 4. Notas

1. <a id="nota-1"></a>Terasic, [*DE0-CV User Manual*](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=139&No=921) e [*DE2-115 User Manual*](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=139&No=502). Ver [REFERENCIAS.md](REFERENCIAS.md).
2. <a id="nota-2"></a>[*RISC-V Debug Specification* 1.0](https://docs.riscv.org/reference/debug/_attachments/riscv-debug-specification.pdf) e [*RISC-V Trace Connectors* 1.0](https://docs.riscv.org/reference/trace-connectors/_attachments/RISC-V-Trace-Connectors.pdf).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
