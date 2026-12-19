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

Nos documentos de fase, o número do arquivo é o número da fase, e o `01V` é a fase 1.V, logo depois da fase 1. Os rascunhos anteriores das fases 1 a 3.V ficam arquivados em `old/`.

| Fase | Documento | O que entrega |
| :--- | :--- | :--- |
| 1 | [01-FASE1-MC200-DEPURACAO.md](01-FASE1-MC200-DEPURACAO.md) | Base modular, `RVI20U32` (sem `A`/`F`/`D`), `MC100-32`, `MC200-32` (`Zilsd`/`Zclsd` e `Ztso`), depuração e trace completo (`E-Trace`, `N-Trace` e conectores) |
| 1.V | [01V-PLACAS.md](01V-PLACAS.md) | Validação nas placas DE0-CV e DE2-115 (núcleo `MC200-32`, depuração, trace e conectores) |
| 2 | [02-ATOMICAS-E-PRIVILEGIO.md](02-ATOMICAS-E-PRIVILEGIO.md) | Atômicas (`A`), PMA, supervisor, `Sv32`, temporizador `Sstc`, UART 16550 e PLIC completo |
| 3 | [03-LINUX-RV32.md](03-LINUX-RV32.md) | Firmware SBI, carregador e shell na placa |
| 4 | [04-MEMORIA.md](04-MEMORIA.md) | AXI4, larguras, DMA, destino de trace `SMEM`, operações de cache, `RVWMO` e `Ztso` |
| ASIC | [ASIC.md](ASIC.md) | Fluxo ASIC, macros de memória, layout e netlist (`S.0` e `S.1` após F1; `S.2` a `S.5` após F4, fechando `FS`) |
| 5 | [05-RV64.md](05-RV64.md) | RV64 com `M`, `A` e `C`, variantes de 64 bits do multiplicador e do divisor e perfil `RVI20U64` |
| 6 | [06-FLOAT.md](06-FLOAT.md) | Ponto flutuante simples, duplo, quádruplo (`F`, `D`, `Q`) e família `Zfinx` |
| 7 | [07-LINUX-RV64.md](07-LINUX-RV64.md) | Linux de 64 bits, `B` em RV64, demais extensões e todos os perfis `RVA20`, `RVA22` e `RVB23` |
| 8 | [08-VARIOS-HARTS.md](08-VARIOS-HARTS.md) | Vários harts, L2, L3, coerência e testes de ordenação (`RVWMO` e `Ztso`) |
| 9 | [09-SEGURANCA-E-VIRTUALIZACAO.md](09-SEGURANCA-E-VIRTUALIZACAO.md) | Integridade de fluxo, extensões de máquina, `Ssqosid`, SBI completa, IOMMU, hipervisor e `AIA` |
| 10 | [10-VETORIAL.md](10-VETORIAL.md) | Extensão vetorial completa |
| 11 | [11-CRIPTO.md](11-CRIPTO.md) | Criptografia escalar e vetorial, e o perfil `RVA23` |
| 12 | [12-TPU.md](12-TPU.md) | Extensões de matriz `Zvvm`, `Zvt*` e `Ztt` |
| Servidor | [SERVIDOR.md](SERVIDOR.md) | Plataforma de servidor (`SRV.0` a `SRV.14`, após F11) |

As trilhas correm em paralelo com as fases. Não há metas opcionais fora do roteiro, e toda extensão ou bloco novo deve ser compatível com ASIC e certificado no `Certification` (ACT4 contra o Sail) em modo unitário e integrado.

| Trilha | Documento | O que entrega |
| :--- | :--- | :--- |
| GPU | [TRILHA-GPU.md](TRILHA-GPU.md) | SIMT, unidade escalar, renderização (`IMR`, `TBR` e `TBDR`), SIMD e tensores |
| NPU | [NPU.md](NPU.md) | Periférico `SOC_NPU` de redes neurais |
| Periféricos | [TRILHA-PERIFERICOS.md](TRILHA-PERIFERICOS.md) | *Watchdog*, CAN e LIN |
| Tolerância a falhas | [TOLERANCIA-A-FALHAS.md](TOLERANCIA-A-FALHAS.md) | Redundância, códigos de correção e registro de erros |

Consulta: [REFERENCIAS.md](REFERENCIAS.md), com NEORV32, Vortex, Gemmini, as extensões de matriz e os manuais (RISC-V, placas, memórias e normas), e [ESTADO.md](ESTADO.md), com o andamento.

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
