# Roadmap: o futuro do Insper RISC-V

🌐 [Português](README.md) · [English](README.en.md)

## 1. Objetivo

Este repositório descreve para onde o projeto [insper-riscv](https://github.com/insper-riscv) vai e em que ordem. O centro do roteiro é um só núcleo RISC-V que, por parâmetro, é gerado como um de três tipos.

| Tipo | O que é | Para que serve |
| :--- | :--- | :--- |
| `CPU` | O pipeline escalar do Core | Código de controle e programas comuns |
| `GPU` | A mesma frente de busca e decode com várias *lanes* (SIMT) e vários warps | Laços paralelos com desvios e acessos irregulares |
| `TPU` | A CPU com vetores e as extensões de matriz da RISC-V, sobre uma grade sistólica | Multiplicação de matrizes, como em redes neurais |

Os três repartem os mesmos blocos e a mesma escolha do hardware de multiplicação. A NPU não é um quarto tipo de núcleo, e sim um periférico que a CPU programa (`SOC_NPU`). A mesma base serve de um microcontrolador a um servidor, e a plataforma escolhe a largura do endereço.

Uma *lane* é o hardware que executa uma thread, um *warp* é o grupo de threads que compartilha o PC, e SIMT é a execução de uma instrução por várias threads. A grade sistólica é uma malha de elementos de processamento em que os dados passam de vizinho em vizinho a cada ciclo. Um *portão* é o critério que libera o passo ou a fase seguinte, e um *cartão* é a unidade de trabalho entregue a um agente.

## 2. Ordem de leitura

| Documento | Para que serve |
| :--- | :--- |
| [FASES-E-PORTOES.md](FASES-E-PORTOES.md) | Ordem das fases, regras dos portões, recursos, riscos e decisões em aberto |
| [IMPLEMENTACAO.md](IMPLEMENTACAO.md) | Cartões, regras e passos para o orquestrador |
| [00-NUCLEO-CONFIGURAVEL.md](00-NUCLEO-CONFIGURAVEL.md) | Visão: os três tipos de núcleo e o que repartem |

Nos documentos de fase, o número do arquivo é o número da fase, e o `03V` é a fase 3.V, feita no meio da fase 3.

| Fase | Documento | O que entrega |
| :--- | :--- | :--- |
| 1 | [01-RENOMEACAO.md](01-RENOMEACAO.md) | Nomes novos, SoC dividido, extensões em tabela, conferência de perfil e endereço sem mínimo |
| 2 | [02-DEPURACAO.md](02-DEPURACAO.md) | Debug Module, gatilhos, GDB no código, trace `E-Trace` e `N-Trace` e conectores de trace |
| 3 | [03-ISA-RV32.md](03-ISA-RV32.md) | Multiplicador por parâmetro, comprimidas de inteiros e atômicas |
| 3.V | [03V-PLACAS.md](03V-PLACAS.md) | Validação nas placas, logo depois do multiplicador da fase 3 |
| 4 | [04-PRIVILEGIO.md](04-PRIVILEGIO.md) | PMP, supervisor e usuário, `Sv32`, temporizador e PLIC completo |
| 5 | [05-LINUX-RV32.md](05-LINUX-RV32.md) | Firmware SBI, carregador e shell na placa |
| 6 | [06-MEMORIA.md](06-MEMORIA.md) | AXI4, larguras, DMA, operações de cache e ordem de memória |
| 7 | [07-RV64.md](07-RV64.md) | RV64 com `M`, `A` e `C`, e variantes do multiplicador e do divisor |
| 8 | [08-FLOAT.md](08-FLOAT.md) | Ponto flutuante simples e duplo |
| 9 | [09-LINUX-RV64.md](09-LINUX-RV64.md) | Linux de 64 bits, `B`, demais extensões e os perfis `RVA20`, `RVA22` e `RVB23` |
| 10 | [10-VARIOS-HARTS.md](10-VARIOS-HARTS.md) | Vários harts, L2, coerência e testes de ordenação |
| 11 | [11-SEGURANCA-E-VIRTUALIZACAO.md](11-SEGURANCA-E-VIRTUALIZACAO.md) | Integridade de fluxo, extensões de máquina, IOMMU, hipervisor e `AIA` |
| 12 | [12-VETORIAL.md](12-VETORIAL.md) | Extensão vetorial completa |
| 13 | [13-CRIPTO.md](13-CRIPTO.md) | Criptografia escalar e vetorial, e o perfil `RVA23` |
| 14 | [14-TPU.md](14-TPU.md) | Extensões de matriz `Zvvm`, `Zvt*` e `Ztt` |

As trilhas correm em paralelo com as fases, e as metas opcionais ficam fora dos portões.

| Trilha ou meta | Documento | O que entrega |
| :--- | :--- | :--- |
| GPU | [TRILHA-GPU.md](TRILHA-GPU.md) | SIMT, unidade escalar, renderização, SIMD e tensores |
| NPU | [NPU.md](NPU.md) | Periférico `SOC_NPU` de redes neurais |
| Periféricos | [TRILHA-PERIFERICOS.md](TRILHA-PERIFERICOS.md) | *Watchdog*, CAN e LIN |
| Tolerância a falhas | [TOLERANCIA-A-FALHAS.md](TOLERANCIA-A-FALHAS.md) | Redundância, códigos de correção e registro de erros |
| ASIC | [ASIC.md](ASIC.md) | Fluxo de layout, macros e netlist |
| Metas opcionais | [METAS-OPCIONAIS.md](METAS-OPCIONAIS.md) | `Q`, `Zfinx`, `Ztso`, `Zcmp`, `Zcmt`, `Zilsd`, L3 e `Ssqosid` |
| Meta opcional | [SERVIDOR.md](SERVIDOR.md) | Plataforma de servidor |

Consulta: [REFERENCIAS.md](REFERENCIAS.md), com Vortex, Gemmini e as extensões de matriz (o NEORV32 está no documento 00), e [ESTADO.md](ESTADO.md), com o andamento.

As metas de compatibilidade estão em [PERFIS.md](PERFIS.md). O suporte de C, C++, Rust e depuração está em [TOOLCHAIN.md](TOOLCHAIN.md), o controlador de interrupções em [PLIC.md](PLIC.md) e o trace em [TRACE.md](TRACE.md).

## 3. Escopo

| Dentro | Fora |
| :--- | :--- |
| Núcleo em RV32 e RV64, com Linux e hipervisor, e trace de instruções e de dados (`E-Trace` e `N-Trace`) | Treinamento de redes |
| Tensores de 8 bits com acumulação em 32 bits, na TPU, na GPU e na NPU | *Ray tracing* |
| Simulação, DE2-115 e DE0-CV, com um caminho gráfico na GPU | OpenCL e Vulkan |
| CPU como hospedeira da GPU e da TPU | |

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
