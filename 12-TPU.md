# Fase 12: TPU pelas extensões de matriz da RISC-V

## 1. Ideia

A TPU é a CPU com o `V` da fase 10 mais as extensões de matriz da RISC-V. As instruções são as das especificações, sem instruções próprias de tensor. O que é próprio é o hardware que as executa: uma grade sistólica de elementos de processamento (PE)<sup>[2](#nota-2)</sup>, em que os dados passam de vizinho em vizinho a cada ciclo.

| `TPU_DIM` | Multiplicações por ciclo |
| :--- | :--- |
| 4 | 16 |
| 8 | 64 |
| 16 | 256 |

## 2. As três extensões<sup>[1](#nota-1)</sup>

| Ordem | Extensão | Onde ficam as matrizes | Exige vetor | Constante |
| :--- | :--- | :--- | :--- | :--- |
| 5A | IME (`Zvvm`) | Nos registradores vetoriais | sim | `ISA_ZVVM` |
| 5B | VME (`Zvt*`) | Blocos próprios, alimentados pelos vetores | sim | `ISA_ZVT` |
| 5C | AME (`Ztt`) | Registradores próprios de matriz e de acumulador | não | `ISA_ZTT` |

A ordem vai do menor estado novo para o maior. A grade de PEs é uma só e serve às três.

`ISA_ZVVM` e `ISA_ZVT` ligam `ISA_ZVE32X`. Cada dependência tem verificação no pacote de configuração e no Tools. As dependências do `Ztt` são lidas da especificação no passo 12.0.

## 3. Trabalhar sobre rascunhos

Nenhuma das três está ratificada, e os opcodes podem mudar. O plano as implementa assim mesmo, com a versão fixada.

1. Antes de implementar uma extensão, fixar a versão da especificação (etiqueta ou commit) e registrar em [REFERENCIAS.md](REFERENCIAS.md).
2. Concentrar as codificações num pacote só no VHDL e num módulo só no Tools.
3. A cada versão nova, listar o que mudou e decidir se o núcleo acompanha.
4. Documentar a extensão como experimental enquanto for rascunho.

## 4. Ferramentas e referência

O Spike é o simulador de referência da RISC-V. O suporte do compilador, do montador e do Spike a essas versões precisa ser conferido em cada passo. Onde faltar montador, o programa usa a diretiva `.insn`, que monta uma instrução a partir dos campos. Onde faltar simulador de referência, a comparação é com um modelo em Python escrito a partir da especificação.

## 5. Multiplicador dos PEs

Os PEs usam a mesma família de multiplicadores do núcleo, na largura dos elementos. Em FPGA, um bloco DSP atende mais de um PE de 8 bits.

A grade é um módulo só, em Common-Components, usado também pela [NPU](NPU.md) e pelos tensores da [GPU](TRILHA-GPU.md). Ela é construída por quem chegar primeiro ao passo que a pede.

## 6. Passos e portões

O portão `PN.M` é o critério de pronto do passo N.M. Uma decisão citada por número é uma escolha que o usuário aprova antes do passo; a lista está em [FASES-E-PORTOES.md](FASES-E-PORTOES.md). O ACT4 é a suíte oficial de testes de arquitetura validada contra o Sail (`sail_riscv_sim`) no `Certification` (unitário e integrado onde houver suporte upstream), todo bloco novo deve manter o fluxo ASIC verde no CI, e o Spike e o modelo Python atuam como referência para extensões em rascunho.

### 6.1. Passo 12.0: Fixar versões e medir o PE

Lê as três especificações e fixa a versão de cada uma.

- **Parâmetros:** `CORE_KIND = TPU`, `TPU_DIM = 4`, `8` ou `16`
- **Depende de:** F11, decisões 2 e 3
- **Repositórios:** Common-Components, Core
- **Pronto quando (P12.0):** As versões das especificações em rascunho estão fixadas

### 6.2. Passo 12.1: Grade de PEs

Sem instruções. A grade é o módulo compartilhado com a NPU e com os tensores da GPU. Se a [trilha da NPU](NPU.md) já o construiu, o passo só o liga e testa aqui. Senão, este passo o constrói.

- **Parâmetros:** `TPU_DIM`
- **Depende de:** P12.0, decisões 1 e 5
- **Repositórios:** Common-Components, TPU
- **Pronto quando (P12.1):** Blocos aleatórios iguais à referência; prova do PE

### 6.3. Passo 12.2: Zvvm

Matrizes nos registradores vetoriais.

- **Parâmetros:** `ISA_ZVVM`
- **Depende de:** P12.1
- **Repositórios:** TPU, Core, Tools
- **Pronto quando (P12.2):** Testes e produto de matrizes

### 6.4. Passo 12.3: Zvt

Blocos de matriz próprios.

- **Parâmetros:** `ISA_ZVT`
- **Depende de:** P12.2
- **Repositórios:** TPU, Core, Tools
- **Pronto quando (P12.3):** O mesmo critério

### 6.5. Passo 12.4: Ztt

Unidade acoplada, sem vetor.

- **Parâmetros:** `ISA_ZTT`
- **Depende de:** P12.3
- **Repositórios:** TPU, Core, Tools
- **Pronto quando (P12.4):** O mesmo critério

### 6.6. Passo 12.5: Demonstração

Biblioteca em C e classificador de dígitos.

- **Parâmetros:** nenhum novo
- **Depende de:** P12.4
- **Repositórios:** TPU, Insper-RISC-V
- **Pronto quando (P12.5):** Roda na placa mais rápido que na CPU

Os tensores dentro da GPU e o SoC com CPU, TPU e GPU juntas são dos passos G.11 e G.12.

## 7. Fechamento da fase (portão F12)

A fase só termina quando o hardware e o software passam. A seguinte começa depois do F12. Sem compilador, usa `.insn` e `asm!`.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | Cada instrução de `Zvvm`, `Zvt*` e `Ztt` | Testes por instrução, ACT4/Sail onde coberto, modelo Python/Spike, fluxo ASIC, simulação e placa |
| C | Produto de matrizes e o classificador de dígitos | Simulação e placa, depurado no GDB |
| C++ | O mesmo programa | Simulação e placa, depurado no GDB |
| Rust | O mesmo programa | Simulação e placa, depurado no `rust-gdb` |

Os três programas dão o mesmo resultado e ficam versionados no repositório de testes, rodando no CI. As regras de cada linguagem estão em [TOOLCHAIN.md](TOOLCHAIN.md).

## 8. Infra

| O que falta | Opções | Recomendação |
| :--- | :--- | :--- |
| Montador e simulador das extensões em rascunho | `.insn` no GCC; fork do Spike de cada grupo de trabalho; modelo próprio em Python | `.insn` e modelo em Python |
| Rede neural de demonstração | Treino em PyTorch ou tinygrad e exportação dos pesos para C | PyTorch, fora das imagens do CI |

## 9. Notas

1. <a id="nota-1"></a>Planos de ratificação da RISC-V: AME (<https://riscv.atlassian.net/wiki/spaces/AMEX/pages/55083420/AME+Ratification+Plan>), IME (<https://riscv.atlassian.net/wiki/spaces/IMEX/pages/598867969/IME+Ratification+Plan>) e VME (<https://github.com/riscv/riscv-isa-manual/pull/2997>).
2. <a id="nota-2"></a>Gemmini (<https://github.com/ucb-bar/gemmini>, artigo DAC 2021 <https://arxiv.org/abs/1911.09925>) e artigo da TPU do Google (ISCA 2017, <https://arxiv.org/abs/1704.04760>). Ver [REFERENCIAS.md](REFERENCIAS.md).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
