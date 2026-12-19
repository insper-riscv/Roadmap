# Fluxo ASIC (linha principal)

## 1. Quando entra e regra transversal

O fluxo ASIC faz parte da **linha principal** do plano, e não de uma trilha paralela separada. Além dos marcos próprios abaixo, **toda extensão e todo bloco novo de qualquer fase** deve nascer compatível com ASIC (assim como a unidade `M` parametrizável da fase 1): sem primitivas de fabricante fora de `altera/`, com reset em todo registrador de controle, sem latches nem três estados internos, com memórias pelos blocos comuns (`sram_1rw`, `sram_2rw` e `rom_1r`) e com `riscv-tools asic check` verde no CI.

Os passos `S.0` e `S.1` entram logo após o fechamento da fase 1 (`F1`), colocando a imagem com PDK e a síntese com células reais em operação desde RV32. Os passos `S.2` a `S.5` fecham o portão `FS` logo após a fase 4 (`F4`, com o barramento AXI4 e o contrato de memória prontos), liberando a [fase 5](05-RV64.md) com o fluxo completo de macros, layout, equivalência lógica e simulação de netlist ativo no CI para todas as fases seguintes.

## 2. FPGA e ASIC

| Assunto | FPGA | ASIC |
| :--- | :--- | :--- |
| Multiplicador<sup>[1](#nota-1)</sup> | Blocos DSP prontos | Lógica que a síntese gera ou que o RTL descreve |
| Memória | Blocos de RAM com conteúdo inicial | Macros de SRAM sem conteúdo inicial; ROM de máscara quando houver |
| Reset | Registradores partem com valor | Só tem valor o que o reset escreve |
| Relógio | PLL da placa | Relógio externo ou PLL do processo; economia por *clock gating* |
| Pinos | Do encapsulamento da placa | Células de entrada e saída |
| Erro depois de pronto | Reprograma | Não tem conserto |

## 3. O que cada parte precisa respeitar

| Onde | Assunto | Cuidado |
| :--- | :--- | :--- |
| Fase 1 | Nomes, divisão do SoC e `M` | Blocos separados facilitam sintetizar e posicionar cada um; em `M`, `FPGA_DSP` é recusado no alvo ASIC, usando `ASIC_ITER`, `ASIC_TREE` ou `ASIC_SYNTH` |
| Fases 2 e 4 | MMU, barramento e memória | L1 e TLB em macros; o contrato não pode pedir leitura no mesmo ciclo da escrita |
| Fase 5 | RV64 e `M` em 64 bits | Variantes `ASIC_*` e divisor configurável em 64 bits |
| Fase 6 | Ponto flutuante (`F`, `D`, `Q`, `Zfinx`) | `FPU_IMPL` de ASIC; a divisão, a raiz e a mantissa de 113 bits de `Q` dominam a área iterativa |
| Fases 1 e 7 | `B` | Contagem de bits e rotação custam área, medida por extensão |
| Fase 8 | Vários harts, L2 e L3 | L2 e L3 dominam a área e pedem planejamento de layout |
| Fase 10 | Vetores | O banco vetorial é o maior bloco de memória |
| Fase 11 | Criptografia | A `Zkr` precisa de uma fonte de ruído do processo; a `Zkt` pede latência fixa |
| Fase 12 e NPU | TPU e NPU | A grade de elementos de processamento (PE) é a parte que mais ganha com ASIC |
| Trilha da GPU | GPU | Banco de registradores por lane vira muitas SRAMs ou muitos flip-flops |

## 4. Regras de RTL desde já

1. Nenhuma primitiva de fabricante fora da pasta `altera/`.
2. Todo registrador de controle com reset.
3. Nenhum latch e nenhum três estados interno.
4. Memória só pelos blocos comuns, para a troca por macros.
5. Nada que dependa de valor inicial de sinal.

O `riscv-tools asic check` já reprova os itens 1, 3 e boa parte do 4, e informa os bits sem reset.

## 5. Memórias

| Macro | Uso |
| :--- | :--- |
| `sram_1rw` | RAM e caches |
| `sram_2rw` | RAM de duas portas |
| `rom_1r` | Boot, se o processo oferecer ROM |

Sem ROM, o boot vem de uma FLASH externa, o que muda o caminho de partida do núcleo.

## 6. Escolhas que mudam com o alvo

| Parâmetro | Área mínima | Desempenho |
| :--- | :--- | :--- |
| `MUL_IMPL` | `ASIC_ITER` radix 4 | `ASIC_TREE` |
| `DIV_RADIX` | 2 | 4 |
| `MEM_L1_LINE_BYTES` | 16 | 64 |
| `PRIV_MMU` | `NONE` | `SV39` |
| `ADDR_BITS` | a menor largura em que o mapa cabe | até 56 em RV64 |
| `MEM_DATA_BITS` | 16 ou 32 | 64 ou mais |
| `NUM_LANES` e `TPU_DIM` | 1 e 4 | o que a área permitir |

## 7. O que existe hoje

| Parte | O que faz | O que não faz |
| :--- | :--- | :--- |
| `riscv-tools asic generate` | Gera o topo ASIC, o `.sdc` com os dois relógios, a lista de fontes e as macros | Atrasos de entrada e saída |
| `riscv-tools asic check` | Sintetiza no Yosys com o GHDL e reprova latch, três estados, primitiva de fabricante e caixa-preta não declarada | Biblioteca de processo, área, frequência e layout |
| Variante `asic` das memórias | A BOOT_MEMORY, a FLASH e a RAM viram macros `rom_1r`, `sram_1rw` e `sram_2rw`, com modelos de simulação | As macros reais |
| Alvo `asic` do Platform | `new-project` cria um projeto sem placa | |
| PlatformApp | Mostra o relatório da conferência | |

A conferência é estrutural e a simulação é do VHDL, não da netlist. Nenhum workflow dos repositórios roda o `asic check`, e a Infra tem Yosys e GHDL, sem ferramenta de layout nem biblioteca de processo.

## 8. O que a trilha acrescenta

| Parte | Ferramenta |
| :--- | :--- |
| Biblioteca de processo aberta (PDK) | SkyWater `sky130`, GlobalFoundries `gf180mcu` ou IHP `sg13g2` |
| Síntese com células reais | Yosys com o `liberty` do PDK |
| Análise de tempo | OpenSTA |
| Posicionamento e roteamento | OpenROAD, pelo fluxo do LibreLane |
| Verificação de layout | DRC e LVS com KLayout, Magic e Netgen |
| Memórias | Macros do PDK ou do OpenRAM |

A ROM de máscara é o ponto mais incerto, porque os PDKs abertos oferecem SRAM e nem sempre ROM. Sem ela, o boot vem de uma FLASH externa.

## 9. Verificação antes de fabricar

1. Provas formais e testes de arquitetura no RTL.
2. Equivalência lógica entre o RTL e a netlist.
3. Simulação da netlist com os programas de teste.
4. Tempo fechado em todos os cantos do processo.
5. DRC e LVS sem violação.

Estruturas de teste de fabricação (*scan* e autoteste de memória) não estão no plano. Um chip que vá ser fabricado precisa delas.

## 10. Passos e portões

O portão `PS.N` é o critério de pronto do passo S.N. Uma decisão citada por número é uma escolha que o usuário aprova antes do passo; a lista está em [FASES-E-PORTOES.md](FASES-E-PORTOES.md). O Spike é o simulador de referência da RISC-V, e o ACT4 é a suíte oficial de testes de arquitetura.

### 10.1. Passo S.0: Imagem com o fluxo

Ferramentas de layout e PDK na Infra.

- **Parâmetros:** PDK escolhido
- **Depende de:** F1, decisão 4
- **Repositórios:** Infra
- **Pronto quando (PS.0):** Um exemplo roda do início ao fim

### 10.2. Passo S.1: Síntese com células

Área e tempo dos circuitos que existem, inclusive as variantes `ASIC_` do multiplicador à medida que entram.

- **Parâmetros:** `MUL_IMPL = ASIC_*`
- **Depende de:** PS.0
- **Repositórios:** Tools
- **Pronto quando (PS.1):** Área e Fmax por configuração

### 10.3. Passo S.2: Macros de memória

Troca os modelos por macros reais.

- **Parâmetros:** `sram_1rw`, `sram_2rw`, `rom_1r`
- **Depende de:** PS.1 e F4
- **Repositórios:** Memory, Tools
- **Pronto quando (PS.2):** Testes de `block_ram` passam

### 10.4. Passo S.3: Layout

Posicionamento, roteamento, DRC e LVS.

- **Parâmetros:** período alvo no `.sdc`
- **Depende de:** PS.2
- **Repositórios:** Tools, Insper-RISC-V
- **Pronto quando (PS.3):** Sem violação e tempo fechado

### 10.5. Passo S.4: Netlist

Simulação e equivalência lógica.

- **Parâmetros:** nenhum
- **Depende de:** PS.3
- **Repositórios:** Tools, Insper-RISC-V
- **Pronto quando (PS.4):** Programas rodam na netlist

### 10.6. Passo S.5: Entrega<sup>[2](#nota-2)</sup>

Comandos, CI e docs.

- **Parâmetros:** nenhum
- **Depende de:** PS.4
- **Repositórios:** Tools, Platform, PlatformApp
- **Pronto quando (PS.5):** O CI reprova o que quebrar o fluxo

Fora desta etapa: estruturas de teste (*scan*), células de entrada e saída de um encapsulamento real e a fabricação.

## 11. Fechamento da etapa ASIC (portão FS)<sup>[3](#nota-3)</sup>

A etapa fecha na linha principal após a fase 4 e libera a [fase 5](05-RV64.md) quando o hardware e o software passam sobre a netlist. Não há instrução nova. A netlist não vai para a FPGA, então a prova é em simulação, sem GDB.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | Os programas de fechamento das fases 1 a 4 sobre a netlist e equivalência lógica (`eqy`) | Simulação da netlist e fluxo LibreLane |
| C | Os mesmos programas | Simulação da netlist |
| C++ | O mesmo programa | Simulação da netlist |
| Rust | O mesmo programa | Simulação da netlist |

Os três programas dão o mesmo resultado e ficam versionados no repositório de testes, rodando no CI. A partir da fase 5, toda extensão nova deve manter o fluxo ASIC verde no CI. As regras de cada linguagem estão em [TOOLCHAIN.md](TOOLCHAIN.md).

## 12. Infra

| O que falta | Opções | Recomendação |
| :--- | :--- | :--- |
| Fluxo de layout | LibreLane; OpenROAD-flow-scripts | LibreLane |
| Análise de tempo e verificação | OpenSTA; KLayout, Magic e Netgen para DRC e LVS | Os que o fluxo escolhido trouxer |
| Equivalência lógica | `eqy` (Yosys) | `eqy` |
| Simulação da netlist, que sai em Verilog | Icarus Verilog ou Verilator com cocotb | Icarus Verilog |
| PDK e memórias | `sky130`, `gf180mcu` ou IHP `sg13g2`; macros do PDK ou OpenRAM | `sky130` |
| Onde guardar o PDK, que é grande | Dentro da imagem; volume separado nos runners | Imagem própria para ASIC |

## 13. Notas

1. <a id="nota-1"></a>Vídeo sobre arquiteturas de multiplicador para FPGA e ASIC (a partir de 14:56): <https://youtu.be/vDwLVl_A_Sk?t=896>.
2. <a id="nota-2"></a>Norma [IEEE Std 1685-2022 (*IP-XACT*)](https://standards.ieee.org/ieee/1685/7435/). Ver [REFERENCIAS.md](REFERENCIAS.md).
3. <a id="nota-3"></a>Fluxo aberto de ASIC: Yosys/GHDL, LibreLane, OpenROAD, OpenSTA, `eqy` e PDK SkyWater `sky130`. Ver [REFERENCIAS.md](REFERENCIAS.md).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
