# Fase 8: ponto flutuante (F e D)

## 1. O que entra<sup>[1](#nota-1)</sup>

Esta fase faz o `F`, o `D` e as suas formas comprimidas, em RV32 e RV64. As demais extensões da tabela entram nos passos 9.16 (`Zfhmin` e `Zfh`), 9.17 (`Zfa`) e 12.5 (`Zfbfmin`), e o `Q` e a família `Zfinx` são [metas opcionais](METAS-OPCIONAIS.md).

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

O multiplicador das mantissas segue a mesma escolha da fase 3, com um parâmetro `FPU_IMPL` para FPGA com DSP ou para ASIC. A unidade é escrita em VHDL e conferida contra o Berkeley SoftFloat.

A precisão quádrupla pede mantissas de 113 bits e registradores de 128. É a parte mais cara, e o mais provável é que não caiba na DE0-CV.

## 3. Comprimidas de ponto flutuante

A fase 3 entrega o `C` de inteiros. Com o `F` e o `D` prontos entram o `Zcf` (só RV32, exige `F`) e o `Zcd` (exige `D`), ligados por `ISA_C` junto deles.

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

O portão `PN.M` é o critério de pronto do passo N.M. Uma decisão citada por número é uma escolha que o usuário aprova antes do passo; a lista está em [FASES-E-PORTOES.md](FASES-E-PORTOES.md). O Spike é o simulador de referência da RISC-V, e o ACT4 é a suíte oficial de testes de arquitetura.

### 5.1. Passo 8.0: F

Registradores, `fcsr` e operações de 32 bits.

- **Parâmetros:** `ISA_F`, `FPU_IMPL`
- **Depende de:** F7, decisão 8
- **Repositórios:** Common-Components, Tools, Core
- **Pronto quando (P8.0):** Testes de `F`, o GDB lê os registradores `f`, e sem `F` o núcleo é o de antes

### 5.2. Passo 8.1: D

Registradores e operações de 64 bits.

- **Parâmetros:** `ISA_D`
- **Depende de:** P8.0
- **Repositórios:** Core
- **Pronto quando (P8.1):** Testes de `D`

### 5.3. Passo 8.2: Software

Compilador, bibliotecas, boot e o porte do FreeRTOS, que passa a salvar os registradores de ponto flutuante.

- **Parâmetros:** ABI `ilp32f`/`ilp32d`, `lp64f`/`lp64d`
- **Depende de:** P8.1
- **Repositórios:** Tools, Insper-RISC-V, FreeRTOS
- **Pronto quando (P8.2):** Um programa com `float` e `double` roda, e duas tarefas do FreeRTOS usam ponto flutuante sem se corromper

### 5.4. Passo 8.3: Zcf e Zcd

Comprimidas de ponto flutuante.

- **Parâmetros:** `ISA_C` com `F` ou `D`
- **Depende de:** P8.1
- **Repositórios:** Core
- **Pronto quando (P8.3):** Testes com `C` ligado

### 5.5. Passo 8.4: Síntese e placa

Mede por precisão.

- **Parâmetros:** meta de 100 MHz
- **Depende de:** P8.2 e P8.3
- **Repositórios:** Insper-RISC-V
- **Pronto quando (P8.4):** ALMs, blocos, DSP e Fmax registrados

Cada passo começa conferindo quais testes o ACT4 oferece para a extensão.

## 6. Fechamento da fase (portão F8)

A fase só termina quando o hardware e o software passam. A seguinte começa depois do F8. O Rust não tem alvo *bare-metal* de RV32 com `D`. Em RV32 o programa usa o alvo `riscv32imafc`, e o `D` em Rust é provado em RV64 neste mesmo portão.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | Cada operação em cada precisão, com os cinco arredondamentos e as flags | Testes por instrução, testes de arquitetura, comparação com o Spike, simulação e placa |
| C | Funções matemáticas com `float` e `double`, comparando com o computador | Simulação e placa, depurado no GDB |
| C++ | O mesmo programa | Simulação e placa, depurado no GDB |
| Rust | O mesmo programa | Simulação e placa, depurado no `rust-gdb` |

Os três programas dão o mesmo resultado e ficam versionados no repositório de testes, rodando no CI. As regras de cada linguagem estão em [TOOLCHAIN.md](TOOLCHAIN.md).

## 7. Infra

| O que falta | Opções | Recomendação |
| :--- | :--- | :--- |
| Referência numérica | Berkeley SoftFloat e TestFloat; Spike | TestFloat para a unidade e Spike para o núcleo |

## 8. Notas

1. <a id="nota-1"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, capítulos 21 (`F`), 22 (`D`), 23 (`Q`), 24 (`Zfh`), 25 (`BF16`), 26 (`Zfa`) e 27 (`Zfinx`).
2. <a id="nota-2"></a>Norma IEEE 754-2019.

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
