# Fase 2: depuração no chip e trace

## 1. O que entra

Esta fase acrescenta a depuração no chip e o trace do processador, sobre o núcleo RV32 de modo máquina. Ela vem antes das extensões novas, da proteção e do Linux, para que cada uma delas já nasça depurável.

Um *hart* é uma thread de hardware da RISC-V, com PC e registradores próprios. O trace registra o caminho executado sem parar o processador, e os seus protocolos, componentes e parâmetros estão em [TRACE.md](../TRACE.md).

## 2. Depuração no chip<sup>[1](#nota-1)</sup>

Permite parar o núcleo, ler e escrever registradores e memória e andar passo a passo com o GDB, no hardware.

| Parte | Constante | O que faz | Exige |
| :--- | :--- | :--- | :--- |
| `Sdext` | `ISA_SDEXT` | Modo de depuração no núcleo, parada e passo a passo | `ISA_ZICSR` |
| `Sdtrig` | `ISA_SDTRIG`, `DBG_TRIGGERS` (quantidade) | Pontos de parada em instrução e em dado | `ISA_ZICSR` |
| Debug Module | `DBG_MODULE` | Controla os harts (threads de hardware) e acessa a memória | `ISA_SDEXT` |
| Transporte por JTAG | `DBG_JTAG = PINS` ou `VIRTUAL` | Liga o computador ao Debug Module | `DBG_MODULE` |

```text
GDB  -->  OpenOCD  -->  JTAG  -->  DTM  -->  Debug Module  -->  núcleo e memória
```

O DTM (*Debug Transport Module*) é o lado JTAG do Debug Module. A especificação pede um TAP JTAG próprio. Há dois caminhos nas placas:

| Caminho | Como | Ponto a conferir |
| :--- | :--- | :--- |
| `PINS` | TAP próprio em quatro pinos do conector, com um adaptador JTAG externo | Precisa do adaptador |
| `VIRTUAL` | JTAG virtual da Intel, pelo mesmo cabo que programa a placa | Se o OpenOCD consegue falar através dele |

Ligada, a depuração dá controle total da máquina. Numa versão para uso real ela precisa poder ser desligada ou exigir autenticação.

## 3. Valores

### 3.1. CSRs de depuração

| CSR | Endereço |
| :--- | :--- |
| `tselect`, `tdata1`, `tdata2`, `tdata3` | `0x7A0` a `0x7A3` |
| `dcsr` | `0x7B0` |
| `dpc` | `0x7B1` |
| `dscratch0`, `dscratch1` | `0x7B2`, `0x7B3` |
| `tinfo`, `tcontrol` | `0x7A4`, `0x7A5` |

### 3.2. Tipos de gatilho (`tdata1`)

| Valor | Tipo |
| :--- | :--- |
| 1 | antigo (*legacy*) |
| 2 | `mcontrol`, endereço ou dado |
| 3 | `icount`, contagem de instruções |
| 4 | `itrigger`, interrupção |
| 5 | `etrigger`, exceção |
| 6 | `mcontrol6`, endereço ou dado |
| 7 | fonte externa |
| 15 | desligado |

### 3.3. Debug Module e transporte

| Registrador | Endereço |
| :--- | :--- |
| `data0` a `data11` | `0x04` a `0x0F` |
| `dmcontrol`, `dmstatus` | `0x10`, `0x11` |
| `hartinfo`, `abstractcs`, `command`, `abstractauto` | `0x12`, `0x16`, `0x17`, `0x18` |
| `progbuf0` em diante | `0x20` |
| `authdata` | `0x30` |
| `sbcs`, `sbaddress0`, `sbdata0` | `0x38`, `0x39`, `0x3C` |
| Instruções JTAG: `IDCODE`, `dtmcs`, `dmi`, `BYPASS` | `0x01`, `0x10`, `0x11`, `0x1F` |

A `Sdext` é obrigatória para a depuração externa. A `Sdtrig` é independente dela, e só a ação de entrar em modo de depuração depende da `Sdext`. A autenticação usa o `authdata`.

## 4. Passos e portões

O portão `PN.M` é o critério de pronto do passo N.M. Uma decisão citada por número é uma escolha que o usuário aprova antes do passo; a lista está em [FASES-E-PORTOES.md](../FASES-E-PORTOES.md). O Spike é o simulador de referência da RISC-V, e o ACT4 é a suíte oficial de testes de arquitetura.

### 4.1. Passo 2.0: Modo de depuração

`Sdext`: parada, passo a passo, `dcsr` e `dpc`.

- **Parâmetros:** `ISA_SDEXT`
- **Depende de:** F1
- **Repositórios:** Core, Common-Components, Tools
- **Pronto quando (P2.0):** Na simulação, o núcleo para, anda um passo e continua, e desligado é o de antes

### 4.2. Passo 2.1: Debug Module e JTAG

Acesso a registradores e memória a partir do computador. O Debug Module acessa a memória através do núcleo, por comando abstrato ou pelo buffer de programa, e não é um mestre do barramento.

- **Parâmetros:** `DBG_MODULE`, `DBG_JTAG = PINS` ou `VIRTUAL`
- **Depende de:** P2.0
- **Repositórios:** Core, Peripherals, Platform, Tools
- **Pronto quando (P2.1):** Na simulação, com o JTAG simulado, o GDB para, inspeciona e continua um programa

### 4.3. Passo 2.2: Pontos de parada

`Sdtrig`, em instrução e em dado.

- **Parâmetros:** `ISA_SDTRIG`, `DBG_TRIGGERS`; a meta de referência é ter ao menos 4 gatilhos de endereço de instrução, 4 de endereço de dado, um de contagem de instruções, um de interrupção e um de exceção, e menos que isso só nas placas pequenas
- **Depende de:** P2.0
- **Repositórios:** Core, Tools
- **Pronto quando (P2.2):** O GDB para num ponto de parada e numa escrita em variável

### 4.4. Passo 2.3: Depuração no código

Depurar no código-fonte um programa em C, em C++ e em Rust, na simulação, pelo terminal e pelo VS Code, com o console e os arquivos do hospedeiro por *semihosting*. Detalhe em [TOOLCHAIN.md](../TOOLCHAIN.md).

- **Parâmetros:** `-g`, mapa e `-march` da plataforma
- **Depende de:** P2.1 e P2.2
- **Repositórios:** Infra, Tools, VSCode, Insper-RISC-V
- **Pronto quando (P2.3):** Nas três linguagens, parar numa linha, ver variáveis e pilha de chamadas, continuar, escrever no console e ler um arquivo do hospedeiro por *semihosting*

### 4.5. Passo 2.4: Interface de trace do hart

Nos passos de trace, o *codificador* é o bloco que observa um hart e comprime o caminho executado. A `E-Trace` e a `N-Trace` são os dois protocolos de saída, o `PIB` leva o trace a pinos do chip e o `ATB` é o barramento de trace da Arm. Ver [TRACE.md](../TRACE.md).

A interface `RHTI` de instruções, com os sinais opcionais que os modos usam: tipo da instrução em 4 bits, salto inferível em sequência, gatilho, contexto e tempo. Ela serve aos dois protocolos. Decide se `DBG_TRACE` continua ligando também o `RVFI`.

- **Parâmetros:** `DBG_TRACE`
- **Depende de:** P2.2
- **Repositórios:** Core, Common-Components
- **Pronto quando (P2.4):** Os sinais concordam com o `RVFI` em toda a suíte

### 4.6. Passo 2.5: Codificador de instruções

O algoritmo da `E-Trace` com os modos obrigatórios e a sincronização periódica. Os pacotes são os de sincronização, trap, contexto, endereço e mapa de desvios, mais o pacote de apoio no formato padrão da versão 2.1<sup>[2](#nota-2)</sup>. Uma fila absorve os casos de dois pacotes no mesmo ciclo, e o estouro é informado como trace perdido. Ver [TRACE.md](../TRACE.md).

- **Parâmetros:** `DBG_TRACE`, `DBG_TRACE_FORMAT = ETRACE`
- **Depende de:** P2.4
- **Repositórios:** Core
- **Pronto quando (P2.5):** O caminho decodificado é igual ao executado, e os pacotes são os do modelo de referência

### 4.7. Passo 2.6: Controle, envelope e destino em RAM

Os registradores da *Trace Control Interface*, com o protocolo, a versão e o número da fonte, o envelope dos pacotes e o destino em RAM própria, com descarte e ressincronização ou parada do hart. O destino na memória do sistema entra no passo 6.3, junto dos mestres de DMA. Ver [TRACE.md](../TRACE.md).

- **Parâmetros:** `DBG_TRACE_SINK = RAM`, `DBG_TRACE_RAM_KB`
- **Depende de:** P2.5
- **Repositórios:** Core, Peripherals, Platform, Tools
- **Pronto quando (P2.6):** O trace é configurado e lido por software e pelo Debug Module

### 4.8. Passo 2.7: Modos opcionais, filtros e tempo

Endereço completo, exceção implícita, salto inferível, retorno implícito com contador ou pilha, preditor de desvios, cache de destinos, filtros, gatilhos e carimbo de tempo. O retorno implícito usa o campo `irets` da extensão da versão 2.1<sup>[2](#nota-2)</sup>. Ver [TRACE.md](../TRACE.md).

- **Parâmetros:** `DBG_TRACE_RETURN_MODE`, `DBG_TRACE_RETURN_STACK`, `DBG_TRACE_BPRED_BITS`, `DBG_TRACE_JTC_BITS`, `DBG_TRACE_TIME_BITS`; os três tamanhos são expoentes de 0 a 7, e o retorno implícito exige tipo de instrução de 4 bits
- **Depende de:** P2.6
- **Repositórios:** Core
- **Pronto quando (P2.7):** Cada modo decodifica certo, ligado sozinho e em conjunto

### 4.9. Passo 2.8: Trace de dados

A interface de dados da `RHTI` e os pacotes de loads, stores, atômicas e CSRs, nos formatos da extensão de acessos múltiplos e *compare-and-swap*<sup>[2](#nota-2)</sup>. Inclui as opções de só endereços e só dados e a separação entre pacotes de dados e de instruções. Ver [TRACE.md](../TRACE.md).

- **Parâmetros:** `DBG_TRACE_DATA`, que exige `DBG_TRACE_FORMAT = ETRACE`
- **Depende de:** P2.6
- **Repositórios:** Core, Common-Components
- **Pronto quando (P2.8):** Os acessos reconstruídos conferem com os executados

### 4.10. Passo 2.9: Funil, pinos e `ATB`

O funil que junta fontes, o destino em pinos e a ponte `ATB`. O `PIB` tem os dois modos seriais, o paralelo de 1 a 16 bits, o relógio no centro do bit, o padrão de calibração e a sequência de ociosidade do protocolo escolhido. Ver [TRACE.md](../TRACE.md).

- **Parâmetros:** `DBG_TRACE_SINK`, `DBG_TRACE_PIB_WIDTH`
- **Depende de:** P2.6
- **Repositórios:** Peripherals, Platform
- **Pronto quando (P2.9):** Duas fontes de teste saem separadas pela identificação do hart

### 4.11. Passo 2.10: Software de trace

Configuração, coleta, decodificação e visualização no editor. Ver [TRACE.md](../TRACE.md).

- **Parâmetros:** `-g` e o `platform.yaml`
- **Depende de:** P2.7, P2.8, P2.9 e P2.3
- **Repositórios:** Tools, Infra, VSCode, Insper-RISC-V
- **Pronto quando (P2.10):** Os programas em C, C++ e Rust são reconstruídos até a linha do código, na simulação

### 4.12. Passo 2.11: Síntese

Mede com e sem depuração, com `E-Trace` e `N-Trace`, e com os pinos dos conectores de trace.

- **Parâmetros:** meta de 100 MHz
- **Depende de:** P2.3, P2.10, P2.14 e P2.15
- **Repositórios:** Insper-RISC-V
- **Pronto quando (P2.11):** ALMs, blocos e Fmax registrados

### 4.13. Passo 2.12: Codificador `N-Trace`

O segundo protocolo<sup>[3](#nota-3)</sup>, sobre a mesma interface e os mesmos componentes. Implementa a transmissão por bytes, os modos `BTM` (uma mensagem por desvio tomado) e `HTM` (um bit de histórico por desvio) e todas as mensagens da norma, com contador de instruções, sincronização, contexto, carimbo de tempo, repetição de desvio e aviso de perda. Ver [TRACE.md](../TRACE.md).

- **Parâmetros:** `DBG_TRACE_FORMAT = NTRACE`, `DBG_TRACE_NTRACE_MODE`; exige `DBG_TRACE_DATA` desligado, `DBG_TRACE_BPRED_BITS = 0` e `DBG_TRACE_JTC_BITS = 0`
- **Depende de:** P2.6
- **Repositórios:** Core, Common-Components, Tools
- **Pronto quando (P2.12):** Nos dois modos, o caminho decodificado pelo código de referência é igual ao executado

### 4.14. Passo 2.13: Otimizações da `N-Trace`

Salto inferível em sequência, retorno implícito com contador ou com pilha de endereço parcial ou inteiro, histórico repetido, corte dos bits altos do endereço e registro de todos os saltos. Cada uma nasce desligada e tem o seu bit de controle. Ver [TRACE.md](../TRACE.md).

- **Parâmetros:** `DBG_TRACE_RETURN_MODE`, `DBG_TRACE_RETURN_STACK`; a `N-Trace` limita a pilha a 32 níveis (expoente até 5)
- **Depende de:** P2.12 e P2.7
- **Repositórios:** Core, Tools
- **Pronto quando (P2.13):** Cada otimização decodifica certo, ligada sozinha e em conjunto

### 4.15. Passo 2.14: Software da `N-Trace`

Configuração, coleta, decodificação e visualização no editor, pela mesma ferramenta do passo 2.10, que escolhe o protocolo pelo `platform.yaml`. Ver [TRACE.md](../TRACE.md).

- **Parâmetros:** `-g` e o `platform.yaml`
- **Depende de:** P2.10 e P2.13
- **Repositórios:** Tools, Infra, VSCode, Insper-RISC-V
- **Pronto quando (P2.14):** Os programas em C, C++ e Rust são reconstruídos até a linha do código, na simulação

### 4.16. Passo 2.15: Conectores de trace nas placas

Placa adaptadora dos cabeçalhos de expansão para o `MIPI20` na DE0-CV e na DE2-115, e do conector `HSMC` para o `Mictor-38` na DE2-115, com os pinos declarados no `platform.yaml`<sup>[4](#nota-4)</sup>. A placa adaptadora é hardware que o usuário compra ou manda fazer. Ver [TRACE.md](../TRACE.md).

- **Parâmetros:** `DBG_TRACE_CONNECTOR`, `DBG_TRACE_PIB_WIDTH`; 8 e 16 bits exigem `MICTOR38`, `nTRST` limita a 1 bit e UART ou gatilhos nos pinos 18 e 20 limitam a 2
- **Depende de:** P2.1, P2.9, P2.10 e P2.14
- **Repositórios:** Platform, Tools, Insper-RISC-V
- **Pronto quando (P2.15):** Os pinos de `MIPI20` e `Mictor-38` estão declarados no `platform.yaml`, o Tools valida as combinações de `DBG_TRACE_CONNECTOR` e `DBG_TRACE_PIB_WIDTH`, a síntese fecha com os pinos atribuídos, e a captura simulada recebe o padrão de calibração e decodifica um trace igual ao executado. A prova física com sonda ou segunda placa é feita na [fase 3.V](03V-PLACAS.md)

## 5. Fechamento da fase (portão F2)

A fase só termina quando o hardware e o software passam. A seguinte é a [fase 3.V](03V-PLACAS.md), que começa depois do F2 e leva o resultado para as placas. Os programas são os de fechamento da fase 1.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | Parada, passo a passo, gatilhos, Debug Module, trace `E-Trace` de instruções e de dados, `N-Trace` e pinos dos conectores de trace | Testes por instrução, testes de arquitetura, comparação com o Spike e simulação |
| C | Os programas da fase 1, depurados e reconstruídos por `E-Trace` e `N-Trace` | Simulação, depurado no GDB |
| C++ | O mesmo programa | Simulação, depurado no GDB |
| Rust | O mesmo programa | Simulação, depurado no `rust-gdb` |

Os três programas dão o mesmo resultado e ficam versionados no repositório de testes, rodando no CI. As regras de cada linguagem estão em [TOOLCHAIN.md](../TOOLCHAIN.md).

## 6. Infra

| O que falta | Opções | Recomendação |
| :--- | :--- | :--- |
| Testes da depuração | `riscv-tests/debug`; OpenOCD e GDB (já nas imagens); modelo de JTAG em cocotb | `riscv-tests/debug` e GDB na simulação; a placa é da fase 3.V |

## 7. Notas

1. <a id="nota-1"></a>[*RISC-V Debug Specification* 1.0](https://docs.riscv.org/reference/debug/_attachments/riscv-debug-specification.pdf), que não faz parte dos dois volumes. CSRs nas seções 4.9 e 5.7, Debug Module no capítulo 3 e transporte no capítulo 6.
2. <a id="nota-2"></a>[*Efficient Trace for RISC-V* 2.1](https://docs.riscv.org/reference/e-trace/_attachments/riscv-trace-spec.pdf), capítulos 13 (pacote de apoio padrão), 14 (retorno implícito) e 15 (dados de acessos múltiplos e *compare-and-swap*).
3. <a id="nota-3"></a>[*RISC-V N-Trace* 1.0](https://docs.riscv.org/reference/nexus-trace/_attachments/RISC-V-N-Trace.pdf).
4. <a id="nota-4"></a>[*RISC-V Trace Connectors* 1.0](https://docs.riscv.org/reference/trace-connectors/_attachments/RISC-V-Trace-Connectors.pdf), capítulos 2 a 4.

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](../LICENSE).
