# Fase 6: ponto flutuante (F, D, Q e Zfinx)

## 1. O que entra<sup>[1](#nota-1)</sup>

Esta fase entrega `F`, `D`, `Q`, a família `Zfinx` (`Zfinx`, `Zdinx`, `Zhinxmin` e `Zhinx`) e as formas comprimidas (`Zcf` e `Zcd`), em RV32 e RV64, todas compatíveis com FPGA e ASIC (`FPU_IMPL`). As demais extensões da tabela entram nos passos 7.16 (`Zfhmin` e `Zfh`), 7.17 (`Zfa`) e 10.5 (`Zfbfmin`). Nenhuma extensão desta tabela fica como opcional.

| Extensão | Constante | O que faz | Exige |
| :--- | :--- | :--- | :--- |
| `F` | `ISA_F` | Precisão simples (32 bits) | `ISA_ZICSR` |
| `D` | `ISA_D` | Precisão dupla (64 bits) | `ISA_F` |
| `Q` | `ISA_Q` | Precisão quádrupla (128 bits) | `ISA_D` |
| `Zfhmin` | `ISA_ZFHMIN` | Meia precisão (16 bits) só para carregar, guardar e converter | `ISA_F` |
| `Zfh` | `ISA_ZFH` | Meia precisão com todas as operações; inclui o `Zfhmin` | `ISA_F` |
| `Zfbfmin` | `ISA_ZFBFMIN` | Conversões do formato `BF16`, usado em redes neurais | `ISA_F` |
| `Zfa` | `ISA_ZFA` | Constantes imediatas, mínimo e máximo, arredondamento para inteiro e comparações silenciosas | `ISA_F` |
| `Zfinx` | `ISA_ZFINX` | Precisão simples nos registradores inteiros | `ISA_ZICSR`, sem `ISA_F` |
| `Zdinx` | `ISA_ZDINX` | Precisão dupla nos registradores inteiros | `ISA_ZFINX` |
| `Zhinxmin` | `ISA_ZHINXMIN` | Meia precisão mínima nos registradores inteiros | `ISA_ZFINX` |
| `Zhinx` | `ISA_ZHINX` | Meia precisão nos registradores inteiros; inclui o `Zhinxmin` | `ISA_ZFINX` |

Cada exigência liga o que está contido e é verificada no pacote de configuração e no Tools. `Zfinx` e `F` não convivem, porque usam as mesmas codificações sobre registradores diferentes, então essa combinação é erro.

## 2. Unidade de ponto flutuante<sup>[2](#nota-2)</sup>

| Parte | Conteúdo |
| :--- | :--- |
| Registradores | 32 de `FLEN` bits (32, 64 ou 128, pela maior precisão ligada), com *NaN boxing*; na família `Zfinx`, os próprios registradores inteiros |
| Estado | `fcsr` (modo de arredondamento e flags); com `F`, `D` e `Q`, o campo `FS` do `mstatus`. Com `Zfinx`, o `FS` e os bits `F`, `D` e `Q` do `misa` são zero |
| Memória | Loads e stores de cada largura, divididos em acessos de 32 bits no barramento |
| Cálculo | Soma, subtração, multiplicação, divisão, raiz, conversões, comparações e classificação |
| Soma com multiplicação | Instruções de três operandos, que pedem uma terceira porta de leitura e mais adiantamento |
| Norma | IEEE 754 com os cinco modos de arredondamento e subnormais |

O multiplicador das mantissas segue a mesma escolha da fase 1, com um parâmetro `FPU_IMPL` para FPGA com DSP ou para ASIC. A unidade é escrita em VHDL e conferida contra o Berkeley SoftFloat.

A precisão quádrupla (`Q`) pede mantissas de 113 bits e registradores de 128 bits. Quando não couber na DE0-CV, `Q` é validada em simulação, no fluxo ASIC e na DE2-115 (se couber). Com `Zdinx` em RV32, um valor de 64 bits ocupa um par de registradores inteiros começando em número par.

## 3. Comprimidas de ponto flutuante

A fase 1 entrega o `C` de inteiros. Com o `F` e o `D` prontos entram o `Zcf` (só RV32, exige `F`) e o `Zcd` (exige `D`), ligados por `ISA_C` junto deles.

## 4. Valores

### 4.1. Modo de arredondamento (`frm`)

| Valor | Modo |
| :--- | :--- |
| 0 | `RNE`, para o par mais próximo |
| 1 | `RTZ`, em direção a zero |
| 2 | `RDN`, para baixo |
| 3 | `RUP`, para cima |
| 4 | `RMM`, mais próximo, afastando de zero |
| 5 e 6 | reservados |
| 7 | `DYN`, usa o `frm` (só no campo da instrução) |

### 4.2. Flags (`fflags`)

| Bit | 4 | 3 | 2 | 1 | 0 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Flag | `NV` | `DZ` | `OF` | `UF` | `NX` |

### 4.3. `mstatus.FS`

| Valor | Estado |
| :--- | :--- |
| 0 | desligado |
| 1 | inicial |
| 2 | limpo |
| 3 | sujo |

## 5. Passos e portões

O portão `PN.M` é o critério de pronto do passo N.M. Uma decisão citada por número é uma escolha que o usuário aprova antes do passo; a lista está em [FASES-E-PORTOES.md](FASES-E-PORTOES.md). O ACT4 é a suíte oficial de testes de arquitetura validada contra o Sail (`sail_riscv_sim`) no `Certification`, e toda extensão nova desta fase (`F`, `D`, `Q`, `Zfinx`, `Zdinx`, `Zhinxmin`, `Zhinx`, `Zcf`, `Zcd`) deve ser certificada em perfil mínimo (teste unitário) e no perfil integrado completo, além de passar em `riscv-tools asic check` e no fluxo ASIC. O Spike e o Berkeley TestFloat atuam como referências adicionais.

### 5.1. Passo 6.0: F

Registradores, `fcsr` e operações de 32 bits, com `FPU_IMPL` suportando FPGA e ASIC.

- **Parâmetros:** `ISA_F`, `FPU_IMPL`
- **Depende de:** F5
- **Repositórios:** Common-Components, Tools, Core, Certification
- **Pronto quando (P6.0):** `F` passa em TestFloat, no ACT4 (Sail, perfil mínimo e integrado) e no fluxo ASIC, o GDB lê os registradores `f`, e sem `F` o núcleo é o de antes

### 5.2. Passo 6.1: D

Registradores e operações de 64 bits, com suporte a FPGA e ASIC.

- **Parâmetros:** `ISA_D`
- **Depende de:** P6.0
- **Repositórios:** Core, Certification
- **Pronto quando (P6.1):** `D` passa em TestFloat, no ACT4 (Sail, perfil mínimo e integrado) e no fluxo ASIC

### 5.3. Passo 6.2: Q (precisão quádrupla)

Registradores de 128 bits, mantissas de 113 bits e operações de precisão quádrupla em RV32 e RV64, compatíveis com ASIC.

- **Parâmetros:** `ISA_Q`
- **Depende de:** P6.1
- **Repositórios:** Core, Memory, Tools, Certification
- **Pronto quando (P6.2):** `Q` passa em TestFloat, no ACT4 (Sail, perfil mínimo e integrado, onde coberto) e contra o Spike em simulação (com `asm` embutido enquanto o GCC não aceitar `-march` com `q`) e no fluxo ASIC

### 5.4. Passo 6.3: `Zfinx` e família

Ponto flutuante nos registradores inteiros (`Zfinx`, `Zdinx`, `Zhinxmin` e `Zhinx`, com a parte de meia precisão integrada ao `Zfhmin`/`Zfh` no passo 7.16), conferindo a exclusão mútua com `F` e `D` no Tools e na elaboração.

- **Parâmetros:** `ISA_ZFINX`, `ISA_ZDINX`, `ISA_ZHINXMIN`, `ISA_ZHINX` (sem `ISA_F`)
- **Depende de:** P6.1
- **Repositórios:** Core, Tools, Certification
- **Pronto quando (P6.3):** os testes de `Zfinx`/`Zdinx` (e meia precisão quando aplicável) passam em TestFloat, no ACT4 (Sail, perfil mínimo e integrado) e contra o Spike, a combinação com `F` é recusada, e o fluxo ASIC passa

### 5.5. Passo 6.4: Software

Compilador, bibliotecas, boot e o porte do FreeRTOS, que passa a salvar os registradores de ponto flutuante.

- **Parâmetros:** ABI `ilp32f`/`ilp32d`, `lp64f`/`lp64d`
- **Depende de:** P6.1
- **Repositórios:** Tools, Insper-RISC-V, FreeRTOS
- **Pronto quando (P6.4):** um programa com `float` e `double` roda, e duas tarefas do FreeRTOS usam ponto flutuante sem se corromper

### 5.6. Passo 6.5: Zcf e Zcd

Comprimidas de ponto flutuante (conferindo a exclusão mútua de `Zcf` com `Zclsd` e de `Zcd` com `Zcmp`/`Zcmt`).

- **Parâmetros:** `ISA_C` com `F` ou `D` (`ISA_ZCF`, `ISA_ZCD`)
- **Depende de:** P6.1
- **Repositórios:** Core, Tools, Certification
- **Pronto quando (P6.5):** `Zcf` e `Zcd` passam no ACT4 (Sail, perfil mínimo e integrado) e no fluxo ASIC, e conflitos com `Zclsd`/`Zcmp`/`Zcmt` são recusados

### 5.7. Passo 6.6: Síntese, ASIC e placa

Mede área e frequência por precisão em FPGA (DE0-CV e DE2-115, onde couber) e no fluxo ASIC (`F`, `D`, `Q` e `Zfinx`).

- **Parâmetros:** meta de 100 MHz
- **Depende de:** P6.2, P6.3, P6.4 e P6.5
- **Repositórios:** Insper-RISC-V
- **Pronto quando (P6.6):** ALMs, blocos, DSP, área ASIC e Fmax registrados por precisão

## 6. Fechamento da fase (portão F6)

A fase só termina quando o hardware e o software passam. A seguinte começa depois do F6. O Rust não tem alvo *bare-metal* de RV32 com `D`. Em RV32 o programa usa o alvo `riscv32imafc`, e o `D` em Rust é provado em RV64 neste mesmo portão. Para `Q`, os testes usam `asm` embutido enquanto o compilador não aceitar `q` no `-march`, validados em simulação quando não couberem na FPGA.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | Cada operação em `F`, `D`, `Q`, `Zfinx`/`Zdinx`, `Zcf` e `Zcd`, com os cinco arredondamentos e as flags | Testes por instrução, ACT4 (Sail, unitário e integrado por extensão), TestFloat, Spike, fluxo ASIC, simulação e placa |
| C | Funções matemáticas com `float`, `double` e casos de `Q`/`Zfinx`, comparando com o computador | Simulação e placa (simulação para `Q` se não couber na FPGA), depurado no GDB |
| C++ | O mesmo programa | Simulação e placa, depurado no GDB |
| Rust | O mesmo programa | Simulação e placa, depurado no `rust-gdb` |

Os três programas dão o mesmo resultado e ficam versionados no repositório de testes, rodando no CI. As regras de cada linguagem estão em [TOOLCHAIN.md](TOOLCHAIN.md).

## 7. Infra

| O que falta | Opções | Recomendação |
| :--- | :--- | :--- |
| Referência numérica | Berkeley SoftFloat e TestFloat; Spike | TestFloat para a unidade e Spike para o núcleo |

## 8. Notas

1. <a id="nota-1"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, capítulos 21 (`F`), 22 (`D`), 23 (`Q`), 24 (`Zfh`), 25 (`BF16`), 26 (`Zfa`), 27 (`Zfinx`) e 29 (`Zcf` e `Zcd`).
2. <a id="nota-2"></a>Norma IEEE 754-2019 e Berkeley SoftFloat/TestFloat. Ver [REFERENCIAS.md](REFERENCIAS.md).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
