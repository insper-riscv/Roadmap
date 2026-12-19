# Fase 3.V: validação nas placas

## 1. O que entra

As fases 1 e 2 e o passo 3.0, do multiplicador e do divisor do `M`, se provam em simulação. Esta fase leva esse resultado para as placas DE0-CV e DE2-115, antes de a fase 3 continuar com o `C` e o `A`. Ela não traz extensão nem circuito novo: o que falhar na placa é corrigido aqui, no repositório de onde vem o defeito.

A síntese não precisa de placa, então a área e a frequência continuam sendo medidas em cada passo. A placa prova o que a simulação não alcança:

- o *timing* real com o clock da placa;
- a travessia entre domínios de clock;
- a SDRAM e os demais chips da placa;
- o JTAG e os pinos do trace.

## 2. Passos

O portão `PV.N` é o critério de pronto do passo V.N.

### 2.1. Passo V.1: Núcleo e SoC na placa

Os programas de exemplo em C, C++ e Rust e a suíte de testes rodam nas duas placas, com o SoC dividido, a tabela de periféricos e as duas variantes do multiplicador e do divisor.

- **Depende de:** F2 e P3.0
- **Repositórios:** Tests, Insper-RISC-V
- **Pronto quando (PV.1):** Os três programas dão na placa o mesmo resultado da simulação, e a suíte passa

### 2.2. Passo V.2: Depuração na placa

GDB ligado ao núcleo pelo OpenOCD, com o transporte `DBG_JTAG = PINS`, que usa um adaptador JTAG externo, ou `VIRTUAL`, que usa o cabo de programação. O transporte `VIRTUAL` só existe na placa, então é aqui que ele se prova.

- **Depende de:** PV.1
- **Repositórios:** Peripherals, Platform, Tools, VSCode, Insper-RISC-V
- **Pronto quando (PV.2):** Nas três linguagens, pelo terminal e pelo VS Code, parar numa linha, ver variáveis e pilha de chamadas, andar passo a passo, continuar e parar numa escrita em variável

### 2.3. Passo V.3: Trace na placa

Os traces `E-Trace` (instruções e dados) e `N-Trace`, com destino em RAM e pelos pinos, incluindo os conectores `MIPI20` e `Mictor-38` do passo 2.15 com placa adaptadora e sonda ou segunda placa. A captura pelos pinos começa pelo padrão de calibração.

- **Depende de:** PV.2
- **Repositórios:** Platform, Tools, Insper-RISC-V
- **Pronto quando (PV.3):** Os programas em C, C++ e Rust são reconstruídos da captura da placa até a linha do código em `E-Trace` e `N-Trace`, a sonda ou segunda placa recebe o padrão de calibração e o trace pelos conectores do passo 2.15, e a frequência útil dos pinos fica registrada

## 3. Fechamento da fase (portão FV)

Os passos 3.1 a 3.6 começam depois do FV.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | Suíte de testes, parada, passo a passo, gatilhos, Debug Module, trace `E-Trace`, `N-Trace` e conectores de trace | DE0-CV e DE2-115 |
| C | Os programas da fase 1, depurados e reconstruídos pelo trace | Placa, com GDB |
| C++ | O mesmo programa | Placa, com GDB |
| Rust | O mesmo programa | Placa, com `rust-gdb` |

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](../LICENSE).
