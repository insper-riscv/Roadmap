# Núcleo configurável

## 1. O parâmetro

Uma *lane* é o hardware que executa uma thread, e um *warp* é o grupo de threads que compartilha o PC (execução SIMT, uma instrução para várias threads). A grade sistólica é uma malha de elementos de processamento em que os dados passam de vizinho em vizinho a cada ciclo. Um *hart* é uma thread de hardware da RISC-V, com PC e registradores próprios.

`CORE_KIND` escolhe o tipo na elaboração: `CPU` (padrão), `GPU` ou `TPU`. Cada instância tem um tipo só. Um SoC com os três tem três instâncias, com a CPU como hospedeira.

| Parâmetro | Vale em | Significado | Padrão |
| :--- | :--- | :--- | :--- |
| `CORE_KIND` | todos | Tipo da instância | `CPU` |
| `NUM_LANES` | `GPU` | Lanes por warp | 4 |
| `NUM_WARPS` | `GPU` | Warps | 1 |
| `TPU_DIM` | `TPU` | Lado do arranjo sistólico | 4 |
| `VLEN` | `CPU` e `TPU` | Bits de cada registrador vetorial | 128 |

Com `CORE_KIND` igual a `CPU`, o circuito e o timing são os do núcleo atual. Nenhum bloco de GPU ou de TPU é instanciado.

## 2. Blocos

| Bloco | CPU | GPU | TPU |
| :--- | :--- | :--- | :--- |
| Busca e decode | 1 | 1 | 1 |
| Banco de registradores | 1 | um por lane e por warp | 1 |
| ULA | 1 | uma por lane | 1 |
| Multiplicação e divisão | 1 | uma por lane | 1 |
| Máscara, pilha de divergência, barreira | não | sim | não |
| Ponto flutuante e vetores (`F`, `D`, `V`) | opcional | não | sim |
| Grade sistólica e registradores de matriz | não | não | sim |

A TPU contém uma CPU inteira, então roda o código escalar que prepara os dados. Ela é a CPU com o `V` e pelo menos uma extensão de matriz.

## 3. Instruções próprias<sup>[1](#nota-1)</sup>

| Tipo | Espaço de opcode |
| :--- | :--- |
| `CPU` | Só o RISC-V padrão |
| `GPU` | `custom-0` (`0x0B`) |
| `TPU` | Opcodes das extensões `V` e de matriz da RISC-V |

Uma instrução de um tipo que a instância não tem gera instrução ilegal. A [NPU](NPU.md) não é um tipo de núcleo, e sim um periférico (`SOC_NPU`) sem instruções próprias.

## 4. Ligação com o SoC

A TPU é um hart. A GPU é um periférico da CPU hospedeira, que carrega o programa e os dados, dá a partida por registradores mapeados e espera o fim por leitura ou por interrupção. Os três usam os mesmos contratos de memória. A descrição de vários núcleos no `platform.yaml` está em [08-VARIOS-HARTS.md](08-VARIOS-HARTS.md).

## 5. Referência: NEORV32<sup>[2](#nota-2)</sup>

O [NEORV32](https://github.com/stnolting/neorv32) é um SoC RISC-V de 32 bits, em VHDL independente de plataforma, configurado por generics. Licença BSD de 3 cláusulas. É a referência mais próxima de como expor a configuração do núcleo, por ser na mesma linguagem. A análise completa das referências (NEORV32, Vortex e Gemmini) está em [REFERENCIAS.md](REFERENCIAS.md).

| No NEORV32 | Neste plano |
| :--- | :--- |
| Um generic por extensão, com prefixo `RISCV_ISA_` | Constantes com prefixo `ISA_` |
| `CPU_FAST_MUL_EN` usa DSP no multiplicador e `CPU_FAST_MUL_REGS` escolhe os estágios | `MUL_IMPL` e `MUL_STAGES` |
| `DUAL_CORE_EN` gera dois núcleos SMP | Seção `cores`, com quantidade livre por tipo |
| Extensões `U`, `Zaamo` e `Zalrsc` | `U` na fase 1; `Zaamo` e `Zalrsc` na fase 2 |
| Ponto flutuante nos registradores inteiros (`Zfinx`) | `F`, `D`, `Q` e família `Zfinx` na fase 6 |
| Depurador no chip (`OCD_EN`) e porta de trace | Depurador no chip e trace completo entram na fase 1 |

O projeto não tem vetor nem RV64, e o Linux que roda nele é sem MMU. Os tipos GPU e TPU não têm equivalente ali.

## 6. Notas

1. <a id="nota-1"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, capítulo 36 (mapa de opcodes, com o espaço `custom`).
2. <a id="nota-2"></a>[NEORV32](https://github.com/stnolting/neorv32) (commit `e0059a4`), [Vortex](https://github.com/vortexgpgpu/vortex) (commit `aeb3e32`) e [Gemmini](https://github.com/ucb-bar/gemmini) (commit `27e74cd`). Ver [REFERENCIAS.md](REFERENCIAS.md).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
