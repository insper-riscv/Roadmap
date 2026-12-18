# Fase 3: M, C e A em RV32

## 1. O que entra

São as extensões baratas que o firmware e o Linux pedem. A `M` ganha a escolha do circuito por parâmetro, a `C` entra com as instruções de inteiros e a `A` entra sobre o barramento atual. As formas de 64 bits são da fase 7, e a fase vem antes da MMU para que ela já nasça tratando uma instrução partida entre duas páginas.

## 2. M: o que a ISA oferece e como é feito<sup>[1](#nota-1)</sup>

`ISA_M` e `ISA_ZMMUL` continuam dizendo quais instruções existem, porque deles saem o `misa`, o nome do perfil e os testes. A escolha do circuito ganha parâmetros próprios, separados para multiplicar e dividir, já que a `Zmmul` não tem divisor.

| Parâmetro | Valores | Padrão |
| :--- | :--- | :--- |
| `MUL_IMPL` | `FPGA_DSP`, `ASIC_ITER`, `ASIC_TREE`, `ASIC_SYNTH` | `FPGA_DSP` |
| `MUL_RADIX` | 2, 4 | 2 |
| `MUL_STAGES` | 1 a 4 | 2 |
| `DIV_IMPL` | `ITER` | `ITER` |
| `DIV_RADIX` | 2, 4 | 2 |

### 2.1. Variantes<sup>[2](#nota-2)</sup>

`FPGA_DSP` só vale em FPGA. As variantes `ASIC_` são RTL portável, pensadas para ASIC, e também simulam e sintetizam em FPGA, o que permite testá-las sem fluxo de ASIC.

| Variante | Circuito | Latência do operador | Área | Usa |
| :--- | :--- | :--- | :--- | :--- |
| `FPGA_DSP` | `*` mapeado nos blocos DSP | 3 ciclos | DSP, pouca lógica | nenhum dos dois |
| `ASIC_ITER`, radix 2 | Booth sequencial, 1 bit por ciclo | 33 ciclos | muito pequena | `MUL_RADIX` |
| `ASIC_ITER`, radix 4 | Booth sequencial, 2 bits por ciclo | cerca de 17 ciclos | pequena | `MUL_RADIX` |
| `ASIC_TREE` | Booth, árvore Wallace/Dadda e somador final, em pipeline | `MUL_STAGES` + 1 | grande | os dois |
| `ASIC_SYNTH` | `*` com registradores redistribuídos pela síntese | `MUL_STAGES` + 1 | definida pela ferramenta | `MUL_STAGES` |

As latências das variantes novas são alvo de projeto e precisam ser medidas. `ASIC_SYNTH` é a referência contra a qual a árvore escrita à mão se justifica ou não.

O passo 3.0 liga as duas primeiras, e as demais são do passo 7.10.

### 2.2. Contrato comum

A largura dos operandos é um generic, para os 32 bits da `M` e os 8 bits dos elementos de processamento (PE) da grade da TPU. Toda variante tem as mesmas portas: início, aborto, operandos, produto com o dobro da largura, ocupado e término. Assim a unidade de multiplicação e divisão troca uma por outra por `generate`, e a fusão de pares (`MULH` seguido de `MUL`) continua igual.

### 2.3. Onde o parâmetro mora

As constantes ficam no pacote de configuração do Common-Components, ao lado de `ISA_M`, e um perfil as escolhe. Combinação inválida (por exemplo, `MUL_RADIX` 4 com `FPGA_DSP`) para a elaboração com mensagem. Um fluxo de ASIC recusa `FPGA_DSP`.

### 2.4. Escolha por tipo de núcleo

| Uso | Escolha |
| :--- | :--- |
| CPU na FPGA | `FPGA_DSP` |
| TPU na FPGA | `FPGA_DSP` com 8 bits |
| GPU na FPGA, poucas lanes | `FPGA_DSP` por lane |
| GPU na FPGA, sem DSP sobrando | `ASIC_ITER` radix 4 |
| GPU em ASIC, área apertada | `ASIC_ITER` radix 4 |
| GPU em ASIC, desempenho | `ASIC_TREE` |

### 2.5. Ideias do Vortex

O Vortex é uma GPU RISC-V de código aberto.

- Estender os operandos para 33 bits, com o sinal conforme a instrução, dispensa os dois somadores que hoje corrigem `MULHSU` e `MULHU`.
- Em 64 bits, o mesmo multiplicador de 33x33 pode ser usado em 3 ou 4 passagens, sem multiplicador de 64x64.

### 2.6. Valores

| Campo | Valor |
| :--- | :--- |
| `funct7` das instruções `M` | `0000001` |
| `funct3` | 0 `MUL`, 1 `MULH`, 2 `MULHSU`, 3 `MULHU`, 4 `DIV`, 5 `DIVU`, 6 `REM`, 7 `REMU` |
| Divisão por zero | quociente com todos os bits em 1; resto igual ao dividendo |
| Estouro com sinal | quociente igual ao dividendo; resto 0 |

## 3. Instruções comprimidas<sup>[3](#nota-3)</sup>

A extensão `C` acrescenta instruções de 16 bits, cada uma equivalente a uma de 32. O programa fica menor e a memória de instruções rende mais.

| Constante | Liga | Significado |
| :--- | :--- | :--- |
| `ISA_C` | `ISA_ZCA` | Extensão `C` |
| `ISA_ZCA` | nenhuma | As instruções comprimidas de inteiros |

Cada ligação tem verificação no pacote de configuração e no Tools. As partes comprimidas de ponto flutuante dependem de `F` e `D` e entram com elas, na fase 8.

### 3.1. Demais extensões<sup>[4](#nota-4)</sup>

| Extensão | Constante | O que faz | Exige |
| :--- | :--- | :--- | :--- |
| `Zcb` | `ISA_ZCB` | Mais formas curtas de load, store e aritmética | `ISA_ZCA`; algumas instruções só existem com `M`, `Zba` ou `Zbb` |
| `Zcmp` | `ISA_ZCMP` | `push`, `pop` e movimentos em par | `ISA_ZCA`, sem `Zcd` |
| `Zcmt` | `ISA_ZCMT` | Salto por tabela | `ISA_ZCA` e `ISA_ZICSR`, sem `Zcd` |
| `Zce` | `ISA_ZCE` | Grupo para microcontroladores: `Zca`, `Zcb`, `Zcmp`, `Zcmt` e, em RV32 com `F`, `Zcf` | o que os membros exigem |
| `Zcmop` | `ISA_ZCMOP` | Operações reservadas comprimidas | `ISA_ZCA` |
| `Zilsd` | `ISA_ZILSD` | Load e store de um par de registradores, só em RV32 | nenhuma |
| `Zclsd` | `ISA_ZCLSD` | As formas comprimidas do `Zilsd` | `ISA_ZILSD` e `ISA_ZCA`, sem `Zcf` |

`Zcmp` e `Zcmt` reaproveitam codificações do `Zcd`. Por isso não convivem com o `C` junto do `D`, e o Tools e a elaboração recusam a combinação. O mesmo vale para `Zclsd` com `Zcf`.

As extensões `Zcb` e `Zcmop` são dos passos 9.9 e 9.10. `Zcmp`, `Zcmt`, `Zce`, `Zilsd` e `Zclsd` são [metas opcionais](../METAS-OPCIONAIS.md).

### 3.2. O que muda no núcleo

| Parte | Mudança |
| :--- | :--- |
| Descompressor | Converte a instrução de 16 bits na de 32 antes do decode |
| Busca | O PC anda de 2 ou de 4, e uma instrução de 32 bits pode ficar partida entre duas palavras |
| Desvios | Alvos alinhados a 2 bytes, e a exceção de instrução desalinhada deixa de existir |
| Cache de instruções | Uma instrução partida pode cruzar duas linhas |
| Trace, contadores e provas | Precisam distinguir o tamanho da instrução |

O trace e a depuração da fase 2 passam a distinguir o tamanho da instrução.

## 4. Atômicas<sup>[5](#nota-5)</sup><sup>[6](#nota-6)</sup>

A extensão `A` é a soma de `Zaamo` e `Zalrsc`. As demais são extensões à parte.

| Extensão | Constante | O que faz | Exige |
| :--- | :--- | :--- | :--- |
| `A` | `ISA_A` | Liga `Zaamo` e `Zalrsc` | nenhuma |
| `Zaamo` | `ISA_ZAAMO` | Operações atômicas (`AMO`) de leitura, cálculo e escrita, como `amoadd` e `amoswap` | nenhuma |
| `Zalrsc` | `ISA_ZALRSC` | O par `LR` e `SC` | nenhuma |
| `Zacas` | `ISA_ZACAS` | *Compare-and-swap* atômico | `ISA_ZAAMO` |
| `Zabha` | `ISA_ZABHA` | Atômicas em byte e meia palavra | `ISA_ZAAMO` |
| `Zawrs` | `ISA_ZAWRS` | O hart (thread de hardware) dorme até alguém escrever no endereço reservado, em vez de ficar em laço | `ISA_ZALRSC` |
| `Zalasr` | `ISA_ZALASR` | `load-acquire` e `store-release`, ordenação mais fina que o `fence` | nenhuma |
| `Zama16b` | `ISA_ZAMA16B` | Garante atomicidade de acesso desalinhado que não cruza 16 bytes | `ISA_ZICCLSM` |

`Zacas` e `Zabha` ligam `ISA_ZAAMO`, e `Zawrs` liga `ISA_ZALRSC`. Cada dependência tem verificação no pacote de configuração e no Tools.

O passo 3.5 faz `Zaamo` e `Zalrsc` em RV32, o passo 7.8 as leva a 64 bits e os passos 9.11 a 9.15 fazem as demais.

### 4.1. Pontos de atenção<sup>[7](#nota-7)</sup>

- No barramento nativo, com um hart, a `AMO` segura o caminho de dados enquanto lê, calcula e escreve.
- O `LR` marca uma reserva, e o `SC` só escreve se ela continuar válida.
- No AXI4, que não tem operações atômicas, `LR` e `SC` usam o acesso exclusivo, e as `AMO` são feitas na L1D. Endereços sem cache são tratados no interconector.

### 4.2. Codificação

| Instrução | `funct5` |
| :--- | :--- |
| `lr` | `00010` |
| `sc` | `00011` |
| `amoswap` | `00001` |
| `amoadd` | `00000` |
| `amoxor` | `00100` |
| `amoand` | `01100` |
| `amoor` | `01000` |
| `amomin`, `amomax` | `10000`, `10100` |
| `amominu`, `amomaxu` | `11000`, `11100` |
| `amocas` | `00101` |

O opcode é `0101111`, e `funct3` diz a largura: 0 byte, 1 meia palavra, 2 palavra, 3 dupla, 4 quádrupla.

| Instrução | Codificação | Regra |
| :--- | :--- | :--- |
| `load-acquire` (`Zalasr`) | `funct5` `00110`, opcode das atômicas | `aq` obrigatório, `rs2` = 0 |
| `store-release` (`Zalasr`) | `funct5` `00111`, opcode das atômicas | `rl` obrigatório, `rd` = 0 |
| `wrs.nto` (`Zawrs`) | `funct12` `0x00D`, opcode `SYSTEM` | |
| `wrs.sto` (`Zawrs`) | `funct12` `0x01D`, opcode `SYSTEM` | |

### 4.3. Restrições

- Byte e meia palavra só existem nas `AMO` e no `amocas`, com `Zabha`. `LR` e `SC` só têm palavra e dupla, e a dupla só em RV64.
- A largura quádrupla é só do `amocas.q`, em RV64.
- No `amocas.d` em RV32 e no `amocas.q` em RV64, `rd` e `rs2` são pares. Número ímpar é reservado.
- O `Zama16b` cobre também as `AMO` desalinhadas dentro de 16 bytes, que deixam de dar trap. O `Zicclsm` só trata loads e stores, e `LR` e `SC` desalinhados continuam dando exceção.
- O acesso exclusivo pede AXI4 completo. O AXI4-Lite não o tem, então `LR` e `SC` não funcionam através de um bloco só AXI4-Lite.

## 5. Passos e portões

O passo 3.0 vem primeiro e se prova em simulação. Depois dele vem a [fase 3.V](03V-PLACAS.md), a validação nas placas, e só então os passos 3.1 a 3.6.

O portão `PN.M` é o critério de pronto do passo N.M. Uma decisão citada por número é uma escolha que o usuário aprova antes do passo; a lista está em [FASES-E-PORTOES.md](../FASES-E-PORTOES.md). O Spike é o simulador de referência da RISC-V, e o ACT4 é a suíte oficial de testes de arquitetura.

### 5.1. Passo 3.0: Parâmetro do multiplicador

Liga `MUL_IMPL` aos dois circuitos que já existem, em RV32.

- **Parâmetros:** `MUL_IMPL = FPGA_DSP` ou `ASIC_ITER` com `MUL_RADIX = 2`
- **Depende de:** F2
- **Repositórios:** Common-Components, Tools, Core
- **Pronto quando (P3.0):** ACT4 passa nas duas, e o padrão sintetiza igual

### 5.2. Passo 3.1: Descompressor

Constantes, verificações e conversão de 16 para 32 bits.

- **Parâmetros:** `ISA_C`, `ISA_ZCA`
- **Depende de:** FV
- **Repositórios:** Common-Components, Tools, Core
- **Pronto quando (P3.1):** Cada instrução vira a de 32 bits certa, conferida com o Spike

### 5.3. Passo 3.2: Busca de 2 bytes

PC de 2 em 2 e instrução partida entre palavras.

- **Parâmetros:** `IALIGN = 16`
- **Depende de:** P3.1
- **Repositórios:** Core, Memory
- **Pronto quando (P3.2):** Funciona com latência variável e cache

### 5.4. Passo 3.3: Desvios, traps e trace

Alvos de 2 bytes, contadores, RVFI e traces `E-Trace` e `N-Trace`.

- **Parâmetros:** sem causa 0 de desalinhamento
- **Depende de:** P3.2
- **Repositórios:** Core
- **Pronto quando (P3.3):** Provas passam, o GDB para numa instrução de 16 bits, o trace decodifica o caminho com instruções de 16 bits, e sem `C` o núcleo é o de antes

### 5.5. Passo 3.4: Conformidade e compilador

ACT4 e `-march` com `c`.

- **Parâmetros:** `-march=...c`
- **Depende de:** P3.3
- **Repositórios:** Tools, Certification, FreeRTOS
- **Pronto quando (P3.4):** Um programa compilado com `C` roda, e o FreeRTOS compilado com `C` passa na sua suíte

### 5.6. Passo 3.5: A em RV32

A extensão `A` sobre o barramento nativo, com um hart. A interface entre o núcleo e a memória já leva o pedido de acesso exclusivo e a sua resposta, que o passo 6.1 liga ao AXI4 e a fase 10 usa entre harts.

- **Parâmetros:** `ISA_A`, `ISA_ZAAMO`, `ISA_ZALRSC`
- **Depende de:** FV
- **Repositórios:** Common-Components, Tools, Core, Memory, Platform
- **Pronto quando (P3.5):** Testes passam, o trace de dados mostra as atômicas, e sem `A` o núcleo é o de antes

### 5.7. Passo 3.6: Síntese e placa

Mede o efeito na busca, no multiplicador e nas atômicas.

- **Parâmetros:** meta de 100 MHz
- **Depende de:** P3.0, P3.4 e P3.5
- **Repositórios:** Insper-RISC-V
- **Pronto quando (P3.6):** ALMs, blocos e Fmax registrados

## 6. Fechamento da fase (portão F3)

A fase só termina quando o hardware e o software passam. A seguinte começa depois do F3.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | As 8 instruções `M` nas duas variantes, cada forma comprimida de inteiros, `LR`, `SC` e cada `AMO` | Testes por instrução, testes de arquitetura, comparação com o Spike, simulação e placa |
| C | Produto de matrizes, contador com os tipos atômicos da linguagem (`stdatomic.h`, `std::atomic`, `core::sync::atomic`) e o mesmo programa com e sem compressão | Simulação e placa, depurado no GDB |
| C++ | O mesmo programa | Simulação e placa, depurado no GDB |
| Rust | O mesmo programa | Simulação e placa, depurado no `rust-gdb` |

Os três programas dão o mesmo resultado e ficam versionados no repositório de testes, rodando no CI. As regras de cada linguagem estão em [TOOLCHAIN.md](../TOOLCHAIN.md).

## 7. Infra

| O que falta | Opções | Recomendação |
| :--- | :--- | :--- |
| Prova de multiplicadores largos, que os solvers SMT demoram a fechar | SBY com Bitwuzla ou Yices (já instalados); `eqy`, equivalência contra o produto de referência; prova em largura reduzida | Largura reduzida e testes dirigidos |
| Bibliotecas com `C` | Variantes já presentes no GCC | As que já existem |
| Referência para as atômicas | Spike e Sail atualizados | Spike |

## 8. Notas

1. <a id="nota-1"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, capítulo 12 (`M` e `Zmmul`), seções 12.1 (multiplicação e fusão) e 12.2 (divisão).
2. <a id="nota-2"></a>Branch Education, vídeo *How do AI Processors Work?*. A partir de 14:56 mostra os tipos de multiplicador: <https://youtu.be/vDwLVl_A_Sk?t=896>.
3. <a id="nota-3"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, capítulos 28 (`C`) e 29 (`Zc*`).
4. <a id="nota-4"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, capítulos 29 (`Zc*`), 10 (`Zcmop`) e 35 (`Zilsd` e `Zclsd`).
5. <a id="nota-5"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, capítulos 13 (`A`, com `Zalrsc` e `Zaamo`), 14 (`Zawrs`), 15 (`Zacas`), 16 (`Zabha`) e 17 (`Zalasr`). A justificativa de projeto de `Zacas` e `Zabha` está no apêndice F, seções F.3 e F.4.
6. <a id="nota-6"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, capítulo 18 (modelo de consistência RVWMO).
7. <a id="nota-7"></a>[Manual RISC-V, volume II (privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-privileged.pdf), edição 20260120, seção 3.6 (atributos físicos de memória, inclusive atomicidade, coerência e cache).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](../LICENSE).
