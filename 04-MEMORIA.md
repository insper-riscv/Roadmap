# Fase 4: barramento e caches

## 1. O caminho de um acesso

```text
núcleo          MMU                 L1              AXI4            destino
endereço  --->  traduz e confere --> L1I / L1D ---> interconector --> SDRAM, FLASH, periféricos
virtual         permissão            (físico)
```

Esta fase cuida do que fica depois do endereço físico: caches, barramento e ordem dos acessos. A MMU, que fica antes, é da [fase 2](02-ATOMICAS-E-PRIVILEGIO.md). Sem MMU, o endereço do programa já é o físico. A IOMMU, que faz a tradução para os dispositivos que acessam a memória sozinhos (DMA), é da fase 9, porque usa as mesmas tabelas de página.

## 2. AXI4<sup>[1](#nota-1)</sup>

### 2.1. Para que serve

É o barramento padrão da indústria para ligar núcleo, memória e periféricos. Usar o padrão permite reaproveitar controladores de terceiros e levar o núcleo a outros SoCs.

### 2.2. Canais

| Canal | Direção | Leva |
| :--- | :--- | :--- |
| `AR` | mestre para escravo | Endereço de leitura |
| `R` | escravo para mestre | Dados lidos e resposta |
| `AW` | mestre para escravo | Endereço de escrita |
| `W` | mestre para escravo | Dados a escrever |
| `B` | escravo para mestre | Resposta da escrita |

Cada canal transfere quando `valid` e `ready` estão altos no mesmo ciclo. Um endereço pode pedir uma rajada (*burst*), o que serve para uma linha de cache.

| Variante | Rajada | Uso aqui |
| :--- | :--- | :--- |
| AXI4 | sim | Caches e memória |
| AXI4-Lite | não | Registradores de periféricos |

### 2.3. O que o projeto já tem

| Peça | O que faz | Limite |
| :--- | :--- | :--- |
| Ponte mestre (Memory) | Leva a porta de dados do núcleo ao AXI4 | Uma transação por vez, sem acesso exclusivo |
| Ponte escrava (Memory) | Põe uma memória atrás do AXI4 | Rajada incremental de 32 bits |
| Roteador (Platform) | Um mestre para dois escravos | Sem IDs |
| Escravo de periféricos (Platform) | Põe a janela de periféricos atrás do AXI4 | Um beat de 4 bytes |

O SoC usa hoje o barramento próprio do interconector, e o caminho AXI4 não foi encontrado instanciado nele. O cabeçalho do interconector AXI e o da cache de dados citam AXI4-Lite, enquanto as pontes tratam rajadas. O passo 4.0 confere o que cada módulo implementa.

### 2.4. O que falta

- Caminho de busca de instruções em AXI4.
- Interconector com vários mestres: busca, dados, percorredor da tabela, DMA e, na fase 8, vários harts (threads de hardware, cada uma com o seu PC e os seus registradores).
- IDs, para mais de uma transação em andamento.
- Acesso exclusivo (`AxLOCK`) com monitor no lado do escravo, para `LR` e `SC`.

## 3. O que as atômicas pedem do barramento<sup>[2](#nota-2)</sup>

A `A` existe desde o passo 2.0, no barramento nativo. O AXI4 não tem operações atômicas, então `LR` e `SC` passam ao acesso exclusivo. As instruções `AMO` são feitas na L1D, que segura a linha enquanto lê, calcula e escreve. Endereços sem cache precisam de um tratamento no interconector.

O AXI4 também não mantém coerência entre caches. Isso fica com a fase 8.

## 4. Ordem dos acessos (RVWMO e `Ztso`)<sup>[3](#nota-3)</sup>

O RVWMO (*RISC-V Weak Memory Ordering*) é o modelo base de consistência de memória quando `ISA_ZTSO` está desligada (`false`). Ele diz em que ordem um hart pode **ver** os loads e stores de outro: o hardware pode reordenar acessos a endereços diferentes, desde que respeite as regras abaixo. A AXI4 e a MMU não definem isso.

| O que ordena | Efeito |
| :--- | :--- |
| Mesmo endereço | Um hart vê os seus próprios acessos na ordem do programa, no que a norma exige para endereços sobrepostos |
| Dependências | Um acesso cujo endereço, dado ou execução depende de um load anterior respeita esse load |
| `fence pred, succ` | Os acessos anteriores dos tipos em `pred` são vistos antes dos posteriores dos tipos em `succ` (memória e entrada e saída) |
| `fence.tso` | Ordena tudo, menos um store seguido de um load |
| Bits `aq` e `rl` | Atômicas que funcionam como entrada e saída de uma seção crítica |

`fence.i` não faz parte disso. Ele sincroniza a busca de instruções com as escritas do próprio hart.

### 4.1. O que o núcleo faz hoje

O núcleo aceita o `fence` e o `fence.tso` como instruções legais e não executa nada com eles. Com um hart, em ordem e uma transação por vez, isso basta, porque os acessos já saem na ordem do programa (satisfazendo inclusive o `Ztso` em um hart).

### 4.2. Quando o `fence` passa a ter trabalho e modo `Ztso` (`ISA_ZTSO`)

| Mudança no plano | Por que reordena | O `fence` precisa |
| :--- | :--- | :--- |
| AXI4 com várias transações em andamento (6.1) | Respostas voltam fora de ordem | Esperar as transações pendentes |
| Buffer de escrita ou cache com escrita atrasada | O store fica visível depois | Esvaziar o buffer |
| Periféricos com efeito colateral | A ordem importa para o dispositivo | Respeitar os bits de entrada e saída |
| Vários harts (fase 8) | Cada um observa os outros | Junto com a coerência das caches |

A extensão **`Ztso`** (`ISA_ZTSO`) é obrigatória no roteiro e não é opcional: quando `ISA_ZTSO = false` o núcleo opera em **RVWMO**, e quando `ISA_ZTSO = true` o hardware garante a ordem total de stores (todo load vale como `acquire`, todo store vale como `release` e toda `AMO` vale como `acquire` e `release`, restando apenas a reordenação de um load que passa à frente de um store anterior para outro endereço). Nos três perfis da [fase 1](01-FASE1-MC200-DEPURACAO.md) (`RVI20U32`, `MC100-32` e `MC200-32`), `ISA_ZTSO` deve ficar ligada (`true`), garantindo compatibilidade tanto em um hart quanto ao evoluir para múltiplos harts.

| Constante | Valor `false` | Valor `true` |
| :--- | :--- | :--- |
| `ISA_ZTSO` | Modelo `RVWMO` | Modelo `Ztso` (obrigatório nos 3 perfis da fase 1) |

Um programa escrito para `RVWMO` roda igual num hart com `Ztso`; o contrário não vale, por isso o compilador marca o binário `Ztso`. Com vários harts (fase 8), o critério são os testes *litmus* do RISC-V nos dois modos (`RVWMO` e `Ztso`).

## 5. Operações de gerência de cache (CMO)<sup>[4](#nota-4)</sup>

São instruções para o software agir sobre um bloco de cache. O nome CMO reúne três extensões.

| Extensão | Constante | Instruções | Para que serve |
| :--- | :--- | :--- | :--- |
| `Zicbom` | `ISA_ZICBOM` | `cbo.clean`, `cbo.flush`, `cbo.inval` | Escrever o bloco sujo na memória, escrever e descartar, ou só descartar. Necessária quando um DMA não vê as caches |
| `Zicboz` | `ISA_ZICBOZ` | `cbo.zero` | Zerar um bloco inteiro de uma vez, como o kernel faz com páginas novas |
| `Zicbop` | `ISA_ZICBOP` | `prefetch.i`, `prefetch.r`, `prefetch.w` | Dica para trazer o bloco antes do uso |

O bloco dessas instruções é a linha da L1 (seção 5.1). O software lê o tamanho na árvore de dispositivos.

Sem cache, `Zicbom` e `Zicbop` não têm o que fazer, e o `cbo.zero` continua precisando escrever os zeros. Com modo supervisor, os CSRs `menvcfg` e `senvcfg` dizem se o modo de menor privilégio pode executar essas instruções, então elas exigem `ISA_ZICSR`.

**Estado atual:** a escrita das linhas sujas é pedida por um registrador no interconector, que esvazia a cache inteira. O `Zicbom` permite fazer isso bloco a bloco.

### 5.1. Linha da L1

O perfil RVA23 exige blocos de 64 bytes (`Zic64b`), então a linha da L1 passa a ser um parâmetro.

| Constante | Significado | Padrão |
| :--- | :--- | :--- |
| `MEM_L1_LINE_BYTES` | Bytes por linha: 16, 32 ou 64 | 64 |
| `ISA_ZIC64B` | Declara blocos de 64 bytes e exige `MEM_L1_LINE_BYTES` igual a 64 | `false` |

| Parte | Estado atual | Mudança |
| :--- | :--- | :--- |
| L1I e L1D | Mapeamento direto, com linhas de 16 bytes | Índice, tag e contador de palavras seguem o tamanho da linha |
| Barramento | As pontes aceleram só a rajada de 4 beats | Uma linha de 64 bytes é uma rajada de 16 beats de 32 bits |
| SDRAM | O acesso de linha tem 128 bits | Precisa crescer ou virar vários acessos |
| Cache de tamanho mínimo (4 096 bits) | 32 linhas | 8 linhas, com linhas de 64 bytes |

Uma linha maior aumenta a penalidade de cada falta e aproveita melhor acessos em sequência. O passo mede as três larguras antes de fixar o padrão.

### 5.2. Espaço para L2 e L3

A fase não cria L2 nem L3, que entram como entregas obrigatórias na [fase 8](08-VARIOS-HARTS.md) (com L3 validada em simulação quando não couber nos blocos de memória da FPGA, além do fluxo ASIC). Esta fase deixa o caminho pronto para novas caches entrarem entre a L1 e o interconector sem mudar o núcleo.

| Preparação | Motivo |
| :--- | :--- |
| A L1 fala AXI4 como mestre, e o nível de baixo como escravo | A L2 entra no meio com as duas faces |
| Linha de 64 bytes como rajada | Os níveis trocam blocos do mesmo tamanho |
| Atributos de cache e IDs levados até o interconector | A L2 decide o que guardar e atende várias transações |
| `cbo.*` e `fence` propagados para baixo | A operação precisa alcançar todos os níveis |

## 6. Largura dos dados

`MEM_DATA_BITS` é a largura de dados do barramento, separada da largura do endereço (`ADDR_BITS`) e do `XLEN`. O nome é uma proposta, e o contrato do passo 4.0 o fecha antes do RV64, da GPU, da NPU e do vetor.

| Valor | Efeito | Situação |
| :--- | :--- | :--- |
| 16 | A busca de uma instrução de 32 bits vira dois acessos, e os periféricos de 32 bits pedem adaptador | Do plano |
| 32 | A largura de hoje, o padrão | Do plano |
| 64 | Um load ou store de 64 bits em um acesso | Do plano |
| 128, 256 ou 512 | Para os perfis de servidor e de inteligência artificial; o AXI4 as aceita | Proposta |

| Escolha | Exige | Motivo |
| :--- | :--- | :--- |
| `MEM_DATA_BITS` acima de 64 | `MEM_BUS = AXI4` | O barramento atual é de palavra |
| Linha da L1 | `MEM_L1_LINE_BYTES * 8` maior ou igual a `MEM_DATA_BITS` | A linha é ao menos um beat |

Cada exigência é verificada no pacote de configuração e no Tools. Os limites do endereço estão em [01-FASE1-MC200-DEPURACAO.md](01-FASE1-MC200-DEPURACAO.md), seção 2.3.

## 7. Parâmetros

| Parâmetro | Exige | Significado |
| :--- | :--- | :--- |
| `MEM_BUS` | nenhum | `NATIVE` (o barramento atual) ou `AXI4` |

Os parâmetros da linha da L1 e das operações de cache estão nas seções 5 e 5.1. O `SOC_DMA` é do passo 4.3. As verificações ficam no pacote de configuração e no Tools.

## 8. Valores

### 8.1. AXI4

| Sinal | Valores |
| :--- | :--- |
| `AxBURST` | 0 `FIXED`, 1 `INCR`, 2 `WRAP` |
| `RESP` | 0 `OKAY`, 1 `EXOKAY`, 2 `SLVERR`, 3 `DECERR` |

### 8.2. Regras do AXI4

- O AXI4-Lite não tem acesso exclusivo nem `EXOKAY`, e todo acesso é de um beat.
- Uma rajada não cruza 4 KiB, `WRAP` só com 2, 4, 8 ou 16 beats, e `AxBURST` = 3 é reservado.
- Um acesso exclusivo tem no máximo 128 bytes.

## 9. Passos e portões

O portão `PN.M` é o critério de pronto do passo N.M. Uma decisão citada por número é uma escolha que o usuário aprova antes do passo; a lista está em [FASES-E-PORTOES.md](FASES-E-PORTOES.md). O ACT4 é a suíte oficial de testes de arquitetura validada contra o Sail (`sail_riscv_sim`) no `Certification` (em teste unitário por extensão nova e integrado com todas ligadas), e o Spike atua na regressão rápida de programas e na comparação de trace. Toda extensão nova também deve passar em `riscv-tools asic check`.

### 9.1. Passo 4.0: Contrato do barramento

Levanta o AXI4 que já existe e escreve o contrato, com a largura de dados por parâmetro, os bits de proteção de erro (`ECC`), os sinais de proteção de acesso e o acesso exclusivo.

- **Parâmetros:** `MEM_DATA_BITS` (nome proposto), com o `XLEN` como padrão; `ADDR_BITS`
- **Depende de:** F3
- **Repositórios:** Memory, Platform
- **Pronto quando (P4.0):** Contrato aprovado, com os valores de `MEM_DATA_BITS`, o `ECC`, os bits de proteção e o acesso exclusivo descritos

### 9.2. Passo 4.1: AXI4

Busca, dados e periféricos, vários mestres, acesso exclusivo para o `LR` e o `SC` do passo 2.0, `fence` que espera e a preparação para L2.

- **Parâmetros:** `MEM_BUS = NATIVE` ou `AXI4`
- **Depende de:** P4.0
- **Repositórios:** Core, Memory, Platform, Tools
- **Pronto quando (P4.1):** Mesmos testes nos dois barramentos, inclusive os de atômicas

### 9.3. Passo 4.2: Linha da L1

Linha configurável.

- **Parâmetros:** `MEM_L1_LINE_BYTES = 16`, `32` ou `64`; `ISA_ZIC64B`
- **Depende de:** P4.1
- **Repositórios:** Memory, Platform, Tools
- **Pronto quando (P4.2):** Com 16 o resultado é o anterior; 32 e 64 passam

### 9.4. Passo 4.3: Mestre de DMA

Um mestre do barramento que copia blocos sem o núcleo, programado por registradores mapeados e com interrupção ao fim. O destino do trace na memória do sistema (`SMEM`) é o segundo mestre. A GPU e a NPU reaproveitam este bloco, e a IOMMU o protege na fase 9.

- **Parâmetros:** `SOC_DMA`, que exige `MEM_BUS = AXI4`; `DBG_TRACE_SINK = SMEM`, que exige a área no mapa e `MEM_BUS = AXI4`
- **Depende de:** P4.1
- **Repositórios:** Core, Peripherals, Memory, Platform, Tools
- **Pronto quando (P4.3):** Uma cópia por DMA confere byte a byte, com o núcleo acessando a memória ao mesmo tempo, o trace em `SMEM` decodifica certo, e desligado o SoC é o de antes

### 9.5. Passo 4.4: CMO

Operações de bloco de cache, certificadas em perfil mínimo (unitário) e integrado no `Certification` (ACT4 sobre Sail).

- **Parâmetros:** `ISA_ZICBOM`, `ISA_ZICBOZ`, `ISA_ZICBOP`
- **Depende de:** P4.2 e P4.3
- **Repositórios:** Core, Memory, Tools, Certification
- **Pronto quando (P4.4):** um teste com DMA vê a memória certa, sem as operações de cache o mesmo teste falha, e `Zicbom`, `Zicboz` e `Zicbop` passam no ACT4 (Sail) em perfil mínimo e integrado

### 9.6. Passo 4.5: Ordem de memória (`RVWMO` e `Ztso`)

Implementa `RVWMO` (com `ISA_ZTSO = false`) e `Ztso` (com `ISA_ZTSO = true`, exigido nos três perfis da fase 1) sobre o barramento AXI4, garantindo que com `ISA_ZTSO = true` stores saiam em ordem, loads terminem em ordem do programa e barreiras funcionem nos dois modos.

- **Parâmetros:** `ISA_ZTSO` (`false` para `RVWMO`, `true` para `Ztso`)
- **Depende de:** P4.1
- **Repositórios:** Core, Memory, Tools, Certification
- **Pronto quando (P4.5):** o `fence` e o `fence.tso` esperam as transações pendentes, `ISA_ZTSO` alterna corretamente entre `RVWMO` e `Ztso` sem regressão nos perfis da fase 1, e os testes de ordenação de um hart passam (a ordem entre harts nos dois modos é provada no passo 8.3)

### 9.7. Passo 4.6: Larguras de dados e de endereço

Implementa as larguras do contrato nas pontes, nas caches, no árbitro e nos periféricos, com o adaptador para os periféricos de 32 bits e a busca de instrução em dois acessos quando o barramento tem 16 bits.

- **Parâmetros:** `MEM_DATA_BITS = 16`, `32` ou `64`, e, como proposta, `128`, `256` ou `512`; `ADDR_BITS`
- **Depende de:** P4.1 e P4.2
- **Repositórios:** Common-Components, Core, Memory, Peripherals, Platform, Tools, Tests, Certification
- **Pronto quando (P4.6):** Simulação, ACT4 e provas formais passam em 16, 32 e 64 bits de dados e em mais de uma largura de endereço, uma largura proposta acima de 64 passa na simulação, e com 32 o resultado é o anterior

### 9.8. Passo 4.7: Síntese e placa<sup>[5](#nota-5)</sup>

Mede o barramento e as caches.

- **Parâmetros:** meta de 100 MHz
- **Depende de:** P4.4, P4.5 e P4.6
- **Repositórios:** Insper-RISC-V
- **Pronto quando (P4.7):** ALMs, blocos e Fmax registrados nos dois barramentos, com 16, 32 e 64 bits de dados

## 10. Fechamento da fase (portão F4)

A fase só termina quando o hardware e o software passam. A seguinte começa depois do F4.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | `fence`, `fence.tso`, `Ztso` (`ISA_ZTSO`), `cbo.*` e `prefetch.*`, com caches ligadas, e o DMA | Testes por instrução, ACT4 (Sail, unitário e integrado por extensão), comparação com o Spike, `asic check`, simulação e placa |
| C | Cópia com DMA usando as operações de cache e barreiras | Simulação e placa, depurado no GDB |
| C++ | O mesmo programa | Simulação e placa, depurado no GDB |
| Rust | O mesmo programa | Simulação e placa, depurado no `rust-gdb` |

Os três programas dão o mesmo resultado e ficam versionados no repositório de testes, rodando no CI. As regras de cada linguagem estão em [TOOLCHAIN.md](TOOLCHAIN.md).

## 11. Infra

| O que falta | Opções | Recomendação |
| :--- | :--- | :--- |
| Verificar o AXI4 | `cocotbext-axi` (modelos de mestre e escravo); propriedades próprias em SBY | As duas: testes com `cocotbext-axi` e prova das pontes |
| Testes de modelo de memória | `herdtools7` (`herd7` e `litmus7`) com os testes *litmus* do RISC-V | `herdtools7` |

## 12. Notas

1. <a id="nota-1"></a>Arm, *AMBA AXI Protocol Specification*, documento IHI 0022: <https://developer.arm.com/documentation/ihi0022/latest>.
2. <a id="nota-2"></a>[Manual RISC-V, volume II (privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-privileged.pdf), edição 20260120, seção 3.6 (atributos físicos de memória, inclusive atomicidade, coerência e cache).
3. <a id="nota-3"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, capítulos 18 (RVWMO) e 19 (`Ztso`). Para estudar, o apêndice A (explicação das regras e testes *litmus*) e o apêndice B (modelos formais em Alloy e Herd, e um operacional).
4. <a id="nota-4"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, capítulo 20 (`CMO`).
5. <a id="nota-5"></a>ISSI, [*IS42S16320F SDRAM Datasheet*](https://www.issi.com/WW/pdf/42-45R-S86400F_16320F_32160F.pdf), e manuais Terasic [DE0-CV](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=139&No=921) e [DE2-115](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=139&No=502). Ver [REFERENCIAS.md](REFERENCIAS.md).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
