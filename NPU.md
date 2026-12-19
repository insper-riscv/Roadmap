# Trilha da NPU (periférico de redes neurais)

## 1. O que é

A NPU é um periférico do SoC, ligado pelo parâmetro `SOC_NPU`, que a CPU programa e deixa trabalhando. Ela não é um quarto tipo de núcleo, não é um *hart* (thread de hardware da RISC-V) e não acrescenta instrução à ISA. A RISC-V não tem especificação de NPU, então os registradores e os comandos são deste projeto. A referência de desenho é o Gemmini<sup>[1](#nota-1)</sup>.

A trilha começa depois do portão F4, que entrega o barramento AXI4 e o mestre de DMA. Ela não depende do vetor nem das extensões de matriz. Nenhuma fase depende dela.

## 2. Partes

| Parte | Função |
| :--- | :--- |
| Registradores mapeados | Configuração, partida e estado |
| Fila de comandos | A CPU enfileira vários comandos e não espera entre eles |
| Memória local | Guarda os blocos de pesos, ativações e saídas |
| DMA | Copia entre a memória do sistema e a memória local |
| Grade de MACs | Grade sistólica de multiplicação e acumulação (MAC), a mesma da TPU |
| Operações de rede neural | Ativações, *pooling* e reescala de `int8` |
| Interrupção | Avisa o fim da fila e os erros |

```text
CPU --(registradores e fila)--> NPU --(interrupção)--> CPU
                                 |
memória <--(AXI4, DMA, IOMMU)--> memória local <--> grade de MACs --> ativação, pooling e reescala
```

## 3. Grade compartilhada

A TPU, os tensores da GPU e a NPU pedem a mesma multiplicação de matrizes em grade sistólica. Ela é um módulo só, em Common-Components, com o lado da grade e a largura dos operandos por generic, e cada usuário traz o seu controle e a sua memória. Quem chegar primeiro ao passo que o pede o constrói (passos NPU.1, 12.1 e G.11). Todos os blocos devem manter compatibilidade com [ASIC.md](ASIC.md).

## 4. Parâmetros

Os nomes dos tamanhos e os seus valores são uma proposta.

| Parâmetro | Valores | Significado |
| :--- | :--- | :--- |
| `SOC_NPU` | `FALSE`, `TRUE` | Liga a NPU. Desligada, o SoC não ganha área |
| `NPU_DIM` | 4 ou 8 | Lado $n$ da grade, com até $n^2$ multiplicações de `int8` por ciclo |
| `NPU_MEM_KB` | potência de 2 | Memória local |
| `NPU_QUEUE_DEPTH` | potência de 2 | Comandos na fila |

| Escolha | Exige | Motivo |
| :--- | :--- | :--- |
| `SOC_NPU` | `MEM_BUS = AXI4` e `SOC_DMA` | A NPU busca os dados sozinha, em rajadas |
| `SOC_NPU` | `PRIV_M_INTERRUPTS` | O fim da fila chega por interrupção |
| `NPU_DIM`, `NPU_MEM_KB`, `NPU_QUEUE_DEPTH` | `SOC_NPU` | Sem a NPU não há o que dimensionar |
| Grade e memória escolhidas | Caber na placa declarada | Multiplicadores e blocos de memória são contados antes da síntese |

Cada exigência é verificada no pacote de configuração e no Tools.

## 5. Placas<sup>[2](#nota-2)</sup>

| Placa | O que há | Para a NPU |
| :--- | :--- | :--- |
| DE2-115 | 114 480 elementos lógicos, 432 blocos M9K, SDRAM de 32 bits e 266 multiplicadores 18x18 (inferido) | É a placa da trilha, com uma grade pequena de `int8` |
| DE0-CV | SDRAM de 16 bits, e o SoC já usa de 76 % a 94 % dos blocos M10K | Fora da primeira versão |

A estimativa é de um multiplicador 18x18 por MAC de `int8`, ou seja, até 16 multiplicadores com `NPU_DIM` 4 e 64 com 8. O passo NPU.7 mede o valor real, e a banda da SDRAM limita o ganho.

## 6. Software

O software é a maior parte da trilha.

| Camada | Passo | O que faz |
| :--- | :--- | :--- |
| Modelo de referência | NPU.0 | Diz o resultado certo de cada comando, porque o Spike não cobre a NPU |
| Conversão de modelo | NPU.5 | Lê ONNX ou TensorFlow Lite<sup>[3](#nota-3)</sup>, gera os comandos e fatia os dados |
| Driver sem sistema operacional | NPU.6 | Interfaces de C, C++ e Rust sobre os registradores |
| Driver de Linux | NPU.8 e NPU.9 | Árvore de dispositivos, interrupção, DMA e IOMMU |

## 7. Passos e portões

O portão `PNPU.N` é o critério de pronto do passo NPU.N. Uma decisão citada por número é uma escolha que o usuário aprova antes do passo; a lista está em [FASES-E-PORTOES.md](FASES-E-PORTOES.md).

### 7.1. Passo NPU.0: Contrato e modelo de referência

Fixa o mapa de registradores, o formato dos comandos, as operações e as regras de arredondamento do `int8`, e escreve em Python o modelo que diz o resultado certo de cada comando.

- **Parâmetros:** `SOC_NPU`; formato de modelo da decisão 6
- **Depende de:** F4, decisões 5 e 6
- **Repositórios:** NPU, Tools
- **Pronto quando (PNPU.0):** Contrato aprovado, e o modelo dá o mesmo resultado, bit a bit, que o interpretador de referência do formato nas redes de teste

### 7.2. Passo NPU.1: Grade compartilhada de MACs

A grade sistólica de `int8` com acumulador de 32 bits, com os pesos parados na grade. É um módulo só, usado pela NPU, pela TPU e pelos tensores da GPU. Se a TPU já o construiu, o passo só o liga e testa aqui.

- **Parâmetros:** `NPU_DIM`, `MUL_IMPL`
- **Depende de:** PNPU.0 e P1.4
- **Repositórios:** Common-Components
- **Pronto quando (PNPU.1):** Blocos aleatórios iguais aos do modelo, e prova formal do elemento de processamento

### 7.3. Passo NPU.2: Periférico no SoC

Registradores mapeados, memória local, fila de comandos e interrupção.

- **Parâmetros:** `SOC_NPU`, `NPU_MEM_KB`, `NPU_QUEUE_DEPTH`; janela e linha de interrupção no `platform.yaml`
- **Depende de:** PNPU.0
- **Repositórios:** NPU, Platform, Tools, Insper-RISC-V
- **Pronto quando (PNPU.2):** A CPU enfileira um comando e recebe a interrupção, e sem `SOC_NPU` o SoC é o de antes

### 7.4. Passo NPU.3: DMA e produto de matrizes

Liga o mestre de DMA do passo 4.3 e a grade ao periférico, e a fila passa a executar o produto de matrizes em blocos.

- **Parâmetros:** `NPU_DIM`, `NPU_MEM_KB`
- **Depende de:** PNPU.1 e PNPU.2
- **Repositórios:** NPU, Peripherals, Platform
- **Pronto quando (PNPU.3):** Na placa, um produto maior que a memória local confere com o modelo

### 7.5. Passo NPU.4: Operações de rede neural

Ativações, *pooling* e reescala de `int8` sobre a saída da grade.

- **Parâmetros:** um comando por operação
- **Depende de:** PNPU.3
- **Repositórios:** NPU
- **Pronto quando (PNPU.4):** Cada operação confere com o modelo, bit a bit, inclusive nos limites de saturação

### 7.6. Passo NPU.5: Conversão de modelos

Uma ferramenta converte o modelo de rede em fila de comandos, fatia os dados no tamanho da memória local e recusa a operação que a NPU não tem.

- **Parâmetros:** o formato da decisão 6 e os `NPU_` da plataforma
- **Depende de:** PNPU.4
- **Repositórios:** Tools
- **Pronto quando (PNPU.5):** Uma rede de teste convertida roda na simulação e na placa com a saída igual à do modelo

### 7.7. Passo NPU.6: Driver sem sistema operacional

Biblioteca para programas *bare-metal*, com as interfaces de C, C++ e Rust.

- **Parâmetros:** o mapa do `platform.yaml`
- **Depende de:** PNPU.5
- **Repositórios:** NPU, Insper-RISC-V, Tests
- **Pronto quando (PNPU.6):** Os programas em C, C++ e Rust rodam a rede de teste na placa, com o mesmo resultado

### 7.8. Passo NPU.7: Síntese e placa

Mede a área e a frequência na DE2-115, para cada tamanho de grade e de memória.

- **Parâmetros:** meta de 100 MHz
- **Depende de:** PNPU.6
- **Repositórios:** Insper-RISC-V
- **Pronto quando (PNPU.7):** ALMs, blocos de memória, multiplicadores e Fmax registrados por configuração

### 7.9. Passo NPU.8: Driver de Linux

Driver do kernel, com o nó da NPU na árvore de dispositivos, a interrupção e o DMA com as operações de cache.

- **Parâmetros:** nó da árvore de dispositivos gerado do `platform.yaml`
- **Depende de:** PNPU.7
- **Repositórios:** Tools, Insper-RISC-V
- **Pronto quando (PNPU.8):** Um programa de usuário no Linux roda a rede de teste na placa

### 7.10. Passo NPU.9: NPU atrás da IOMMU

Dá à NPU um `device_id` e faz o driver de Linux usar as tabelas da IOMMU.

- **Parâmetros:** `SOC_NPU` com `SOC_IOMMU`
- **Depende de:** PNPU.8 e P9.6
- **Repositórios:** NPU, Platform, Tools, Insper-RISC-V
- **Pronto quando (PNPU.9):** A NPU só alcança a memória que o driver mapeou, um acesso fora dela chega à fila de falhas, e o programa em Rust roda a rede sobre o Linux de 64 bits

O passo NPU.9 só existe com IOMMU e não entra no portão FNPU.

## 8. Fechamento da trilha (portão FNPU)

A trilha fecha quando o hardware e o software passam. Não há instrução nova, e a referência é o modelo do passo NPU.0.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | Fila, DMA, grade, cada operação e a interrupção | Testes por comando e comparação com o modelo de referência, na simulação e na placa |
| C | Uma rede de teste convertida, sem sistema operacional e no Linux | Placa, depurado no GDB |
| C++ | O mesmo programa | Placa, depurado no GDB |
| Rust | O mesmo programa, sem sistema operacional | Placa, depurado no `rust-gdb` |

Os três programas dão o mesmo resultado e ficam versionados no repositório de testes. O CI os compila e roda a simulação. O Linux em RV32 não tem alvo Rust estável, e o Rust sobre Linux é cobrado no portão PNPU.9, no Linux de 64 bits. As regras de cada linguagem estão em [TOOLCHAIN.md](TOOLCHAIN.md).

## 9. Infra

| O que falta | Opções | Recomendação |
| :--- | :--- | :--- |
| Referência numérica | Modelo próprio em Python; interpretador do TensorFlow Lite; ONNX Runtime | Modelo próprio conferido contra o interpretador do formato escolhido |
| Bibliotecas de conversão nas imagens | `onnx`; `tflite`; leitor próprio | A do formato da decisão 6 |
| Simulação do DMA em AXI4 | `cocotbext-axi` | `cocotbext-axi` |

## 10. Notas

1. <a id="nota-1"></a>Gemmini, gerador de arranjo sistólico para RISC-V (<https://github.com/ucb-bar/gemmini>, commit `27e74cd`, artigo DAC 2021 <https://arxiv.org/abs/1911.09925>). Ver [REFERENCIAS.md](REFERENCIAS.md).
2. <a id="nota-2"></a>Terasic, [*DE2-115 User Manual*](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=139&No=502), capítulo 2 (114 480 elementos lógicos, 432 blocos M9K e 128 MB de SDRAM em 32 bits), e [*DE0-CV User Manual*](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=139&No=921), capítulo 1 (64 MB de SDRAM em 16 bits). Ver [REFERENCIAS.md](REFERENCIAS.md).
3. <a id="nota-3"></a>Formato ONNX, operadores e quantização: <https://onnx.ai/onnx/operators/>. TensorFlow Lite, especificação de quantização em 8 bits: <https://ai.google.dev/edge/litert/models/quantization_spec>.

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
