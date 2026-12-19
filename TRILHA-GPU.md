# Trilha da GPU (SIMT)

## 1. Quando começa

A GPU é uma trilha própria, que corre em paralelo com as fases. Ela começa depois do portão F4, que entrega o barramento AXI4 e o mestre de DMA, com a `M` da fase 1 pronta. Nenhuma fase depende dela.

## 2. Modelo de execução<sup>[1](#nota-1)</sup>

| Termo | Significado |
| :--- | :--- |
| Thread | Um contexto com registradores próprios |
| Lane | O hardware que executa uma thread: ULA, multiplicador, divisor e porta de dados |
| Warp | Grupo de threads que compartilha o PC e uma máscara de threads ativas |
| Máscara | Um bit por lane; a lane desligada não grava registrador nem acessa memória |
| Divergência | Lanes de um mesmo warp que precisam seguir caminhos diferentes de um desvio |

A primeira versão tem um warp e 4 lanes. O número de lanes (`NUM_LANES`) e o de warps (`NUM_WARPS`) são os parâmetros do núcleo configurável.

## 3. Tipos de unidade

Uma GPU moderna junta vários tipos. Eles não são alternativas excludentes: a escolha tem um modelo de execução e acrescenta o que se quiser.

| Tipo | O que faz | Parâmetro | Onde é feito |
| :--- | :--- | :--- | :--- |
| SIMT | Uma instrução para um grupo de threads (*warp*), cada uma com registradores e endereço próprios, com divergência | `GPU_MODEL = SIMT` | passos G.0 a G.5 |
| SIMD | Uma instrução sobre um vetor inteiro, com um só banco de registradores vetoriais e sem threads | `GPU_MODEL = SIMD` | passo G.10, sobre o `V` |
| Escalar (caminho uniforme) | Executa uma vez o que é igual para todas as threads: controle, contadores de laço e endereço base | `GPU_SCALAR = true` | passo G.6 |
| Matricial (tensores) | Multiplica e acumula blocos de matrizes numa grade sistólica | `GPU_TENSOR = true` | passo G.11, sobre a grade compartilhada |
| Renderização | O caminho gráfico, de triângulos a pixels | `GPU_RENDER = NONE`, `IMR`, `TBR` ou `TBDR` | passos G.7 a G.9 |

A NVIDIA agrupa 32 threads por *warp*, e a AMD usa 32 ou 64 por *wavefront*. Aqui os dois tamanhos são parâmetros, e os primeiros valores são pequenos, para caber nas placas.

| Escolha | Exige | Motivo |
| :--- | :--- | :--- |
| `GPU_MODEL = SIMD` | `ISA_ZVE32X` | O SIMD usa as instruções vetoriais da RISC-V |
| `GPU_SCALAR` | `GPU_MODEL = SIMT` | Só há valor repetido entre threads no SIMT |
| `GPU_TENSOR` | Uma extensão de matriz (`ISA_ZVVM`, `ISA_ZVT` ou `ISA_ZTT`) | Mesmas instruções da TPU |
| `GPU_RENDER` diferente de `NONE` | Um periférico de vídeo na plataforma | A imagem precisa sair |

Cada exigência tem verificação no pacote de configuração e no Tools.

## 4. Pipeline

| Estágio | Quantidade | O que muda em relação ao núcleo escalar |
| :--- | :--- | :--- |
| Busca | 1 | Escolhe o warp e usa o PC dele |
| Decode | 1 | Reconhece as instruções de controle de warp |
| Registradores | um banco por lane e por warp | Todos recebem o mesmo `rs1`, `rs2` e `rd` |
| Execução | uma por lane | O stall de qualquer lane para o warp inteiro |
| Memória | 1, arbitrada | Atende as lanes ativas uma por vez |
| Writeback | uma por lane | Filtrado pela máscara |

A ULA, o banco de registradores, os decodificadores e a unidade de multiplicação e divisão vêm do Core sem cópia.

O PC é um só por warp. Um desvio em que as lanes ativas discordam só é legal depois de um `split` (seção 6).

## 5. Instruções<sup>[2](#nota-2)</sup>

As instruções de controle usam o opcode `custom-0` (`0x0B`), tipo R, `funct7` zero, com a mesma codificação do Vortex, uma GPU RISC-V de código aberto.

| Instrução | `funct3` | Efeito |
| :--- | :--- | :--- |
| `tmc` | 0 | Define a máscara; máscara zero encerra o warp |
| `wspawn` | 1 | Ativa warps a partir de um endereço |
| `split` | 2 | Separa as lanes pelo predicado e devolve o ponteiro da pilha |
| `join` | 3 | Volta ao caminho pendente ou restaura a máscara |
| `bar` | 4 | Segura o warp até chegarem todos os participantes |

Cada lane descobre quem é por CSRs somente de leitura:

| CSR | Endereço |
| :--- | :--- |
| ID da thread | `0xCC0` |
| ID do warp | `0xCC1` |
| Número de threads por warp | `0xFC0` |
| Número de warps | `0xFC1` |

| Instrução | `rs1` | `rs2` | `rd` |
| :--- | :--- | :--- | :--- |
| `tmc` | máscara | | |
| `wspawn` | número de warps | endereço inicial | |
| `split` | predicado | o campo vale `x1` para negar o predicado | ponteiro da pilha |
| `join` | ponteiro devolvido pelo `split` | | |
| `bar` | identificador | número de warps | |

No `join`, o ponteiro é o que diz ao hardware se houve divergência. Os CSRs `0xFC0` e `0xFC1` caem na faixa de máquina: lidos em modo usuário ou supervisor geram instrução ilegal.

## 6. Divergência

Cada warp tem uma pilha de reconvergência (IPDOM, o ponto em que os dois caminhos de um desvio se encontram de novo) com `NUM_LANES - 1` entradas.

1. `split` compara o predicado das lanes ativas.
2. Se todas concordam, nada é empilhado.
3. Se discordam, empilha a máscara original e o PC do caminho pendente, e segue só com as lanes do primeiro caminho.
4. O primeiro `join` troca para as lanes restantes, no PC pendente.
5. O segundo `join` restaura a máscara original.

O compilador comum não insere `split` e `join`. O programa os escreve com funções intrínsecas em C.

No Vortex, o lado com menos lanes roda primeiro, e o caminho pendente retoma na instrução seguinte ao `split`. A pilha tem no mínimo uma entrada, mesmo com `NUM_LANES` = 1.

## 7. Memória

| Região | Quem acessa | Primeira versão |
| :--- | :--- | :--- |
| Instruções | A busca | Memória interna carregada pelo hospedeiro |
| Dados locais | As lanes | Um bloco interno, uma lane por ciclo |
| Registradores de controle | O hospedeiro | Endereço inicial, partida e fim |

Atender uma lane por vez é simples e limita o ganho: um laço dominado por `load` e `store` anda na velocidade de um núcleo escalar. A evolução é dividir a memória local em um banco por lane, e só depois pensar em cache.

## 8. Ligação com o SoC

A GPU é um periférico. O núcleo atual escreve o programa e os dados nas memórias dela, dá a partida por registradores mapeados e espera o fim por leitura ou por interrupção.

## 9. Unidade escalar

No SIMT, muitos valores são iguais em todas as threads do *warp*. A unidade escalar os calcula uma vez, num banco de registradores único, e deixa as lanes para o que difere. A RISC-V não padroniza isso, então a marcação das instruções uniformes é própria, no `custom-0`, e o compilador ou o programa a escolhe.

## 10. Renderização

O pipeline gráfico transforma triângulos em pixels: vértices, rasterização, pixels, profundidade, textura e mistura. Vértices e pixels são calculados pelas lanes, e o resto são unidades fixas.

| Modo | Como processa a tela | Ganho e custo |
| :--- | :--- | :--- |
| `IMR` (*immediate mode*) | Cada triângulo vai até a memória de imagem assim que chega | Mais simples; gasta banda de memória |
| `TBR` (*tile-based*) | Divide a tela em blocos e desenha um bloco por vez numa memória interna | Economiza banda; precisa guardar a geometria antes |
| `TBDR` (*tile-based deferred*) | Como o `TBR`, e resolve o que é visível antes de calcular a cor | Não calcula pixel escondido; hardware a mais |

Desktop costuma usar `IMR`, com alguma divisão em blocos nos modelos recentes, e dispositivos móveis usam `TBR` ou `TBDR`. Como a banda de memória é o limite nas placas do projeto, o `TBR` é o alvo que mais rende.

A primeira versão usa ponto fixo, porque as lanes não têm ponto flutuante. As placas DE0-CV e DE2-115 têm saída VGA.

## 11. Passos e portões

O portão `PG.N` é o critério de pronto do passo G.N. Uma decisão citada por número é uma escolha que o usuário aprova antes do passo; a lista está em [FASES-E-PORTOES.md](FASES-E-PORTOES.md). O Spike é o simulador de referência da RISC-V, e o ACT4 é a suíte oficial de testes de arquitetura.

### 11.1. Passo G.0: Tipo de núcleo e medida da lane

`CORE_KIND` no pacote e área de uma lane em cada placa.

- **Parâmetros:** `CORE_KIND = CPU` ou `GPU`
- **Depende de:** F4, decisão 2
- **Repositórios:** Common-Components, Core, GPU
- **Pronto quando (PG.0):** CPU igual a antes, e `NUM_LANES` de cada placa decidido

### 11.2. Passo G.1: Um warp com N lanes

Máscara, `tmc` e CSRs de identificação.

- **Parâmetros:** `NUM_LANES = 4`, `NUM_WARPS = 1`
- **Depende de:** PG.0, decisão 1
- **Repositórios:** GPU
- **Pronto quando (PG.1):** Com 1 lane passa o ACT4 de `I` e `M`; com 4, soma de vetores correta

### 11.3. Passo G.2: Divergência

`split`, `join` e pilha.

- **Parâmetros:** pilha de `NUM_LANES - 1` entradas
- **Depende de:** PG.1
- **Repositórios:** GPU
- **Pronto quando (PG.2):** `if` e laço divergentes iguais à versão escalar

### 11.4. Passo G.3: Memória local

Árbitro entre lanes.

- **Parâmetros:** uma lane por ciclo
- **Depende de:** PG.2
- **Repositórios:** GPU
- **Pronto quando (PG.3):** Produto de matrizes correto, com ciclos medidos

### 11.5. Passo G.4: Warps e barreira

`wspawn` e `bar`.

- **Parâmetros:** `NUM_WARPS` maior que 1
- **Depende de:** PG.3
- **Repositórios:** GPU
- **Pronto quando (PG.4):** Programa com barreira termina e confere

### 11.6. Passo G.5: Periférico no SoC

Registradores de partida e biblioteca em C.

- **Parâmetros:** janela no `platform.yaml`
- **Depende de:** PG.4
- **Repositórios:** GPU, Platform, Insper-RISC-V
- **Pronto quando (PG.5):** Produto de matrizes na placa, disparado pela CPU

### 11.7. Passo G.6: Unidade escalar

Caminho uniforme ao lado das lanes (seção 8).

- **Parâmetros:** `GPU_SCALAR`
- **Depende de:** PG.3
- **Repositórios:** GPU
- **Pronto quando (PG.6):** Mesmo resultado com e sem a unidade, com ciclos e área medidos

### 11.8. Passo G.7: Renderização imediata<sup>[3](#nota-3)</sup>

Rasterizador, profundidade, textura, mistura e saída de vídeo, em ponto fixo.

- **Parâmetros:** `GPU_RENDER = IMR`
- **Depende de:** PG.5
- **Repositórios:** GPU, Peripherals, Insper-RISC-V
- **Pronto quando (PG.7):** Uma cena de referência igual, pixel a pixel, na simulação e na placa

### 11.9. Passo G.8: Renderização por blocos

Separa a geometria em blocos e desenha cada um em memória interna.

- **Parâmetros:** `GPU_RENDER = TBR`, tamanho do bloco
- **Depende de:** PG.7
- **Repositórios:** GPU
- **Pronto quando (PG.8):** Mesma imagem do passo G.7, com o tráfego de memória medido menor

### 11.10. Passo G.9: Blocos com visibilidade adiada

Resolve a visibilidade antes de calcular a cor.

- **Parâmetros:** `GPU_RENDER = TBDR`
- **Depende de:** PG.8
- **Repositórios:** GPU
- **Pronto quando (PG.9):** Mesma imagem, sem calcular pixel escondido

### 11.11. Passo G.10: GPU em modo SIMD

A GPU usa as instruções vetoriais, com as lanes (cada uma o hardware de execução de um elemento, com a sua ULA) como unidades do vetor, sem threads nem divergência.

- **Parâmetros:** `GPU_MODEL = SIMD`, `NUM_LANES`, `VLEN`
- **Depende de:** PG.5 e P10.7
- **Repositórios:** GPU, Core
- **Pronto quando (PG.10):** Os mesmos programas vetoriais dão o mesmo resultado na CPU e na GPU

### 11.12. Passo G.11: Tensores dentro da GPU

Liga a grade de PEs compartilhada como unidade de execução da GPU.

- **Parâmetros:** `GPU_TENSOR`, `TPU_DIM`
- **Depende de:** PG.5 e P12.5
- **Repositórios:** GPU, TPU
- **Pronto quando (PG.11):** Produto de matrizes na GPU igual ao da TPU, com ciclos medidos

### 11.13. Passo G.12: Aceleradores juntos

CPU, TPU e GPU.

- **Parâmetros:** lista `cores`
- **Depende de:** PG.5, P8.2 e P12.5
- **Repositórios:** Insper-RISC-V
- **Pronto quando (PG.12):** Gera, sintetiza e roda

Os passos G.7 a G.12 completam o caminho gráfico (incluindo `TBDR` no passo G.9), o modo SIMD e os tensores após o portão FG. Todos os blocos da GPU devem seguir as regras de compatibilidade ASIC de [ASIC.md](ASIC.md).

## 12. Fechamento da trilha (portão FG)

A trilha fecha quando o hardware e o software passam. O *kernel* usa intrínsecos em C e C++ e `asm!` em Rust.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | `tmc`, `split`, `join`, `wspawn`, `bar` e a unidade escalar | Testes por instrução, testes de arquitetura, comparação com o Spike, simulação e placa |
| C | Um programa na CPU que carrega, dispara e confere um *kernel* na GPU | Simulação e placa, depurado no GDB |
| C++ | O mesmo programa | Simulação e placa, depurado no GDB |
| Rust | O mesmo programa | Simulação e placa, depurado no `rust-gdb` |

Os três programas dão o mesmo resultado e ficam versionados no repositório de testes, rodando no CI. As regras de cada linguagem estão em [TOOLCHAIN.md](TOOLCHAIN.md).

## 13. Infra

| O que falta | Opções | Recomendação |
| :--- | :--- | :--- |
| Simulador de referência, porque as instruções ficam fora do Spike | Modelo próprio em Python; extensão do Spike para `custom-0`; SimX do Vortex, só como comparação de comportamento | Modelo em Python |
| Compilar os programas da GPU | GCC atual com `.insn` e biblioteca própria; toolchain LLVM do Vortex | GCC com `.insn` |

## 14. Notas

1. <a id="nota-1"></a>Vortex, GPGPU RISC-V (<https://github.com/vortexgpgpu/vortex>, commit `aeb3e32`), documento de microarquitetura (<https://github.com/vortexgpgpu/vortex/blob/master/docs/designs/microarchitecture.md>) e artigo MICRO 2021 (<https://doi.org/10.1145/3466752.3480128>). Ver [REFERENCIAS.md](REFERENCIAS.md).
2. <a id="nota-2"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, capítulo 36 (mapa de opcodes, com o espaço `custom`).
3. <a id="nota-3"></a>Manuais Terasic [DE0-CV](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=139&No=921) e [DE2-115](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=139&No=502) (saída VGA e SDRAM). Ver [REFERENCIAS.md](REFERENCIAS.md).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
