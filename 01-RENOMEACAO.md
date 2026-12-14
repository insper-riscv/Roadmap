# Fase 1: nomes mais claros

## 1. Regra dos nomes<sup>[1](#nota-1)</sup>

O prefixo diz o que o nome liga.

| Prefixo | O que é | Exemplo |
| :--- | :--- | :--- |
| `RV` | Base da ISA | `RV64` |
| `ISA_` | Extensão da ISA | `ISA_M` |
| `PRIV_` | Recurso da arquitetura privilegiada | `PRIV_M_INTERRUPTS` |
| `MEM_` | Sistema de memória | `MEM_L1I` |
| `CAP_` | Derivado de outros, ninguém escolhe | `CAP_COUNTERS` |
| `SOC_` | Periférico ou bloco presente no SoC | `SOC_UART` |
| `DBG_` | Depuração | `DBG_TRACE` |
| `OPT_` | Pino ou função opcional de um periférico | `OPT_RW` |

Constantes ficam em maiúsculas e generics em minúsculas (`isa_m`, `soc_uart`).

## 2. Conversão das constantes de configuração

| Nome atual | Nome novo |
| :--- | :--- |
| `IS_64` | `RV64` |
| `IS_E` | `RVE` |
| `HAS_M` | `ISA_M` |
| `HAS_ZMMUL` | `ISA_ZMMUL` |
| `HAS_ZICSR` | `ISA_ZICSR` |
| `HAS_ZICNTR` | `ISA_ZICNTR` |
| `HAS_ZIHPM` | `ISA_ZIHPM` |
| `HAS_SSCOFPMF` | `ISA_SSCOFPMF` |
| `HAS_ZIFENCEI` | `ISA_ZIFENCEI` |
| `HAS_ZICCLSM` | `ISA_ZICCLSM` |
| `HAS_ZICOND` | `ISA_ZICOND` |
| `HAS_ZIMOP` | `ISA_ZIMOP` |
| `HAS_ZIHINTNTL` | `ISA_ZIHINTNTL` |
| `HAS_ZIHINTPAUSE` | `ISA_ZIHINTPAUSE` |
| `HAS_INTERRUPTS` | `PRIV_M_INTERRUPTS` |
| `HAS_ACCESS_FAULTS` | `PRIV_ACCESS_FAULTS` |
| `HAS_ICACHE` | `MEM_L1I` |
| `HAS_DCACHE` | `MEM_L1D` |
| `HAS_ANY_COUNTER` | `CAP_COUNTERS` |

Dois derivados deixam de existir. Os usos de `HAS_MULTIPLICATION` passam a `ISA_ZMMUL` (seção 3), e os de `HAS_SSCOF` passam a `ISA_SSCOFPMF`, porque a elaboração já recusa o `Sscofpmf` sem `Zihpm` e sem interrupções.

## 3. Extensões que ligam outras<sup>[2](#nota-2)</sup>

Como na ISA, escolher uma extensão liga as que ela contém ou exige.

| Escolha | Liga |
| :--- | :--- |
| `ISA_M` | `ISA_ZMMUL` |
| `ISA_ZICNTR` | `ISA_ZICSR` |
| `ISA_ZIHPM` | `ISA_ZICSR` |

O Tools faz essa conta e grava os valores já ligados no pacote de configuração que gera. O pacote padrão do Common-Components é escrito à mão, por isso a verificação de dependências desse pacote (`check_isa`) confere cada uma e falha na elaboração quando um valor falta.

```vhdl
assert not ISA_M or ISA_ZMMUL
    report "M exige Zmmul"
    severity failure;
assert not (ISA_ZICNTR or ISA_ZIHPM) or ISA_ZICSR
    report "Zicntr e Zihpm exigem Zicsr"
    severity failure;
```

O primeiro é novo. O segundo já existe com os nomes atuais.

### 3.1. Dependências que são erro

Estas não ligam nada sozinhas. O Tools recusa a configuração antes de gerar perfil, plataforma ou pacote, e o pacote de configuração falha na elaboração como segunda barreira.

| Escolha | Exige |
| :--- | :--- |
| `PRIV_ACCESS_FAULTS` | `ISA_ZICSR` |
| `PRIV_M_INTERRUPTS` | `ISA_ZICSR` |
| `ISA_SSCOFPMF` | `ISA_ZIHPM` e `PRIV_M_INTERRUPTS` |

O nome do perfil não muda: `rv32im` continua sendo `rv32im`.

## 4. Conversão dos generics

| Onde | Nome atual | Nome novo |
| :--- | :--- | :--- |
| Core | `has_trace` | `dbg_trace` |
| Matriz de perfis | `has_e` | `rve` |
| Matriz de perfis | `has_m`, `has_zicsr` e os demais de extensão | `isa_m`, `isa_zicsr` e assim por diante |
| SoC | `has_icache`, `has_dcache`, `has_dcache_bypass` | `mem_l1i`, `mem_l1d`, `mem_l1d_bypass` |
| SoC | `has_interrupts` | `priv_m_interrupts` |
| SoC | `has_uart`, `has_uart_jtag`, `has_uart_pins` | `soc_uart`, `soc_uart_jtag`, `soc_uart_pins` |
| SoC | `has_timer`, `has_switches`, `has_keys`, `has_display` | `soc_timer`, `soc_switches`, `soc_keys`, `soc_display` |
| SoC | `has_flash_ctrl`, `has_flash_controller` | `soc_flash_ctrl` (conferir antes que são a mesma opção) |
| SoC | `HAS_PERIPHERALS` | `SOC_PERIPHERALS` |
| Peripherals | `has_dp`, `has_rw`, `has_tone`, `has_flow_control` | `opt_dp`, `opt_rw`, `opt_tone`, `opt_flow_control` |

## 5. Conversão das macros do código de boot

| Nome atual | Nome novo |
| :--- | :--- |
| `RV32_HAS_<EXTENSÃO>` | `RV_ISA_<EXTENSÃO>` |
| `RV32_HAS_ACCESS_FAULTS` | `RV_PRIV_ACCESS_FAULTS` |
| `RV32_HAS_INTERRUPTS` | `RV_PRIV_M_INTERRUPTS` |
| `RV32_IS_E` | `RV_RVE` |

O prefixo deixa de dizer 32 para servir também ao RV64.

## 6. O que não muda

- Sinais e variáveis locais, como `has_effect`, `has_exc` e `has_error`.
- Funções auxiliares em Python, como `has_banks`.
- Campos definidos por terceiros, como `has_non_standard_extensions` na configuração do Sail.

## 7. Tamanho

Ocorrências de `HAS_` e `IS_` na `main` em 2026-12-13, contando também as que não mudam.

| Repositório | Ocorrências |
| :--- | ---: |
| Insper-RISC-V | 3449 |
| Certification | 1525 |
| Tools | 762 |
| Core | 633 |
| Tests | 585 |
| Common-Components | 215 |
| Peripherals | 190 |
| Platform | 123 |
| PlatformApp | 44 |

Boa parte está em arquivos gerados, que se regeneram em vez de editar à mão.

## 8. Passos e portões

O portão `PN.M` é o critério de pronto do passo N.M. Uma decisão citada por número é uma escolha que o usuário aprova antes do passo; a lista está em [FASES-E-PORTOES.md](FASES-E-PORTOES.md). O trace RVFI é o registro padrão de cada instrução concluída, usado pelas provas formais, e o ACT4 é a suíte oficial de testes de arquitetura da RISC-V.

As imagens do CI usam sempre a versão mais nova das ferramentas. Por isso o Tools precisa aceitar os dois nomes antes de qualquer RTL mudar.

Os passos 1.1 a 1.12 não mudam o circuito. Qualquer diferença em teste, prova ou síntese é defeito. A única diferença de valores aceita no pacote gerado é a das extensões ligadas da seção 3.

### 8.1. Passo 1.1: Aprovar a tabela de nomes

Revisar as seções 2 a 5. Os PRs do trace RVFI precisam entrar antes da troca no Core.

- **Parâmetros:** nenhum
- **Depende de:** decisão 1
- **Repositórios:** nenhum
- **Pronto quando (P1.1):** O usuário aprovou os nomes, e os PRs do trace entraram

### 8.2. Passo 1.2: Tools aceita os dois nomes

Aceita o nome novo e o antigo na entrada e na geração, liga as extensões da seção 3 e recusa o que a seção 3.1 proíbe.

- **Parâmetros:** nenhum novo
- **Depende de:** P1.1
- **Repositórios:** Tools
- **Pronto quando (P1.2):** O CI de todos os repositórios continua como antes, a não ser pelos valores ligados da seção 3

### 8.3. Passo 1.3: Common-Components declara os nomes novos

Nomes novos com os antigos como `alias`, e o assert da seção 3.

- **Parâmetros:** todos os da seção 2
- **Depende de:** P1.2
- **Repositórios:** Common-Components
- **Pronto quando (P1.3):** Compilação e testes iguais; `ISA_M` sem `ISA_ZMMUL` falha na elaboração

### 8.4. Passo 1.4: Core, Memory e Peripherals

Trocam os nomes e atualizam o submódulo, com os cuidados da seção 8.13.

- **Parâmetros:** os das seções 2 e 4
- **Depende de:** P1.3
- **Repositórios:** Core, Memory, Peripherals
- **Pronto quando (P1.4):** Testes e provas formais com o mesmo resultado

### 8.5. Passo 1.5: Repositórios de cima

Trocam os nomes e regeneram os arquivos gerados.

- **Parâmetros:** os das seções 2, 4 e 5
- **Depende de:** P1.4
- **Repositórios:** Insper-RISC-V, Platform, PlatformApp, Tests, Certification
- **Pronto quando (P1.5):** ACT4 e testes de placa passam

### 8.6. Passo 1.6: Remover os apelidos

Só os nomes novos, com verificador no CI que recusa os antigos.

- **Parâmetros:** nenhum
- **Depende de:** P1.5 e P1.15
- **Repositórios:** todos
- **Pronto quando (P1.6):** Nenhum nome antigo, e síntese da DE0-CV com os mesmos ALMs, blocos e Fmax

### 8.7. Passo 1.7: Dividir o SoC

Separa o `soc.vhd` nos blocos da seção 9.

- **Parâmetros:** portas e generics iguais
- **Depende de:** P1.6
- **Repositórios:** Platform, Insper-RISC-V
- **Pronto quando (P1.7):** Mesmos testes e mesma síntese; qualquer diferença é explicada e aprovada

### 8.8. Passo 1.8: Decodificador mestre

Junta os decodificadores das extensões num bloco só, descrito na seção 10.

- **Parâmetros:** os `ISA_` já existentes, sem constante nova
- **Depende de:** P1.7
- **Repositórios:** Core
- **Pronto quando (P1.8):** mesmos testes e provas, nenhum par de decodificadores reivindica a mesma instrução, e síntese da DE0-CV com os mesmos ALMs, blocos e Fmax; qualquer diferença é explicada e aprovada

### 8.9. Passo 1.9: O que a instrução faz segue pelo pipeline

O *record* do decodificador mestre diz o que a instrução lê, escreve e qual unidade a executa. O hazard, o adiantamento, o mux do resultado, as paradas e os descartes passam a usar o *record*, sem lista de opcodes nem um sinal por extensão.

- **Parâmetros:** nenhum novo
- **Depende de:** P1.8
- **Repositórios:** Core
- **Pronto quando (P1.9):** mesmos testes e provas, e síntese da DE0-CV com os mesmos ALMs, blocos e Fmax; qualquer diferença é explicada e aprovada. Um opcode novo que leia `rs1` sem estar em lista nenhuma recebe o hazard certo

### 8.10. Passo 1.10: CSRs por extensão

Cada extensão traz o seu banco de CSRs na própria pasta, e um bloco mestre junta as leituras. O `misa` passa a ser calculado bit a bit a partir das constantes.

- **Parâmetros:** bits do `misa`: `A` 0, `B` 1, `C` 2, `D` 3, `E` 4, `F` 5, `H` 7, `I` 8, `M` 12, `Q` 16, `S` 18, `U` 20, `V` 21
- **Depende de:** P1.9
- **Repositórios:** Core, Common-Components
- **Pronto quando (P1.10):** mesmos testes e provas, e síntese da DE0-CV com os mesmos ALMs, blocos e Fmax; qualquer diferença é explicada e aprovada. Nenhum endereço de CSR responde em dois bancos

### 8.11. Passo 1.11: Uma tabela de extensões

Uma tabela só, com nome, constante, o que liga, o que exige, pasta, fontes, fragmento de boot e letra do `misa`. Dela saem as listas de fontes, as listas do Tools, o `isa_string`, os `#include` do boot e as verificações de dependência, que continuam no pacote de configuração e no Tools.

- **Parâmetros:** os `ISA_` e `PRIV_` existentes
- **Depende de:** P1.10
- **Repositórios:** Tools, Core, Common-Components, Platform
- **Pronto quando (P1.11):** Os arquivos gerados são iguais aos escritos à mão, o CI recusa arquivo gerado desatualizado, e uma extensão de teste entra mexendo só na sua pasta e na tabela

### 8.12. Passo 1.12: Tabela de periféricos do SoC

As linhas de interrupção e as condições que citam cada periférico passam a sair da tabela de periféricos da plataforma.

- **Parâmetros:** linhas do PLIC vindas do `platform.yaml`
- **Depende de:** P1.7 e P1.11
- **Repositórios:** Platform, Tools, Insper-RISC-V
- **Pronto quando (P1.12):** Mapa e linhas iguais aos de hoje, e um periférico de teste entra sem editar o `soc`

### 8.13. Cuidados nos passos 1.4 e 1.5

| Onde | Cuidado |
| :--- | :--- |
| Core | `formal/config_variant.sh`, `formal/configs.yaml`, `formal/run.py`, `make configs`, `make test`, `profiles` e `check-rv64` passam aos nomes novos no mesmo PR que sobe o Common-Components. Onde se liga `M`, liga-se `Zmmul` |
| Insper-RISC-V | O `benchmarks/embench` lê o pacote procurando `constant HAS_*`. Com os nomes novos ele não acha nenhuma chave e não acusa erro, então precisa mudar junto e falhar quando não achar nada |
| Pacotes gerados | Neles o nome antigo é a constante com valor e o novo copia. Reescrever só o nome novo faz os dois divergirem sem aviso. Quando o RTL passar a ler o novo, o Tools inverte: o novo vira a constante e o antigo vira `alias` |

### 8.14. Passo 1.13: Conferência de perfil e FreeRTOS na suíte

O Tools e a elaboração recebem o nome de um perfil RISC-V e recusam a configuração que não liga tudo o que ele obriga, a começar pelo `RVI20U32` de [PERFIS.md](PERFIS.md). O porte do [FreeRTOS](https://github.com/insper-riscv/FreeRTOS), feito para `rv32im_zicsr`, entra na suíte que roda no CI.

- **Parâmetros:** nome do perfil
- **Depende de:** P1.11 e P1.12
- **Repositórios:** Tools, Core, Common-Components, Tests, FreeRTOS
- **Pronto quando (P1.13):** `RVI20U32` é aceito na plataforma atual, uma configuração sem um item é recusada no Tools e na elaboração com o nome do que falta, e o FreeRTOS passa na suíte

### 8.15. Passo 1.14: Endereço físico sem mínimo fixo

Atualiza a regra atual da largura do endereço físico para a da seção 14, com os pontos de código da seção 14.4.

- **Parâmetros:** `address_bits` no `platform.yaml`, `ADDR_BITS` no pacote, `PRIV_MMU`
- **Depende de:** P1.11 e P1.12
- **Repositórios:** Common-Components, Tools, Core, Memory, Peripherals, Platform, Tests, Certification
- **Pronto quando (P1.14):** sem MMU a plataforma escolhe do que o mapa precisa até `XLEN`, inclusive abaixo de 16 bits com mapa compacto; um acesso acima de `ADDR_BITS` falha e não alcança o endereço cortado; nenhum módulo de RTL nem de software supõe 32 bits de endereço, o que o CI confere rodando a suíte numa largura diferente; simulação, ACT4 e provas formais passam em mais de uma largura; e com 32 o circuito é o de antes

### 8.16. Passo 1.15: Memórias de instruções e de dados pela função

As memórias passam a ter o nome do que guardam. `FLASH`, `ROM` e `RAM` são tecnologias, e ficam só onde se fala do chip ou do tipo de memória, como num controlador de FLASH, numa SDRAM ou em `type:` no `platform.yaml`. Entra antes do passo 1.6, para haver uma única rodada de apelidos.

| Hoje | Passa a ser |
| :--- | :--- |
| `FLASH_BASE` e `RAM_BASE` | `INSTR_BASE` e `DATA_BASE` |
| Constantes com `FLASH_` ou `RAM_` que descrevem a região | As mesmas com `INSTR_` ou `DATA_` |
| Portas `i_flash_*`, `o_flash_*` e `o_ram_*` do núcleo | `i_imem_*`, `o_imem_*` e `o_dmem_*` |
| `rom=` e `ram=` nas opções do Tools | `instr=` e `data=` |

Os símbolos `__flash` e `__ram` do `picolibc.ld` são da biblioteca e não mudam. O PlatformApp decide os rótulos pelos nomes antigos e muda junto com o Tools.

- **Parâmetros:** os nomes da tabela, com apelido para cada um
- **Depende de:** P1.5
- **Repositórios:** Tools, Common-Components, Core, Memory, Peripherals, Platform, PlatformApp, Insper-RISC-V, Tests, Certification
- **Pronto quando (P1.15):** nenhum texto, mensagem ou identificador chama a região de instruções ou a de dados pela tecnologia, os testes e as provas dão o mesmo resultado e a síntese da DE0-CV usa os mesmos ALMs, blocos e Fmax

## 9. Divisão do SoC

O topo do SoC concentra num arquivo só o núcleo, as caches, o roteamento, as interrupções, os periféricos e a validação dos generics. Ele passa a só ligar blocos.

| Arquivo em `src/soc/` do Platform | Conteúdo |
| :--- | :--- |
| `soc.vhd` | Liga os blocos abaixo |
| `soc_pkg.vhd` | Constantes, funções, tipos dos barramentos e validação dos generics |
| `soc_tile.vhd` | Núcleo, L1I e L1D |
| `soc_memory.vhd` | Roteadores, árbitro e ponte de busca |
| `soc_interrupts.vhd` | CLINT e PLIC |
| `soc_peripherals.vhd` | GPIO, display, UARTs, temporizadores e periféricos externos |

Os sinais que cruzam blocos vão agrupados em *records*. O `soc_tile` é o que se repete quando houver vários harts (threads de hardware da RISC-V, cada uma com o seu PC e os seus registradores).

## 10. Decodificador mestre

A unidade de controle decodifica só o RV32I, e cada extensão tem o seu decodificador. Hoje o estágio ID junta as saídas uma a uma, e a condição de instrução ilegal cita as extensões pelo nome, então cada extensão nova mexe nesse estágio. Um bloco mestre passa a só instanciar e juntar.

```text
stage_id
  decode_hub
    control_unit        RV32I, sempre presente
    m_decode            se houver M ou Zmmul
    bitmanip_decode     se houver alguma Zb
    csr_decode          se houver Zicsr
    ...                 um por unidade de execução
```

| Regra | Motivo |
| :--- | :--- |
| Todo decodificador devolve o mesmo *record*: se a instrução é dele, a unidade, a operação e os registradores lidos e escritos | A junção não muda quando entra uma extensão |
| Há um decodificador por unidade de execução | Extensões que só acrescentam operações à ULA dividem um bloco |
| Instrução que ninguém reivindica é ilegal | Dispensa a lista de nomes |
| Dois pedidos ao mesmo tempo são erro, conferido por assert e por prova formal | Pega colisão de codificação |
| O descompressor, quando existir, fica antes | Os decodificadores só veem 32 bits |

O `decode_hub` não decodifica nada. Um arquivo único com todas as extensões cresceria sem limite e não deixaria testar cada uma sozinha.

## 11. Pontos centrais editados à mão

São os lugares em que hoje cada extensão nova pede a edição de um arquivo que não é dela. A regra depois destes passos é que uma extensão entra mexendo só na sua pasta e na tabela de extensões.

| Ponto | O que é feito à mão | Risco | Passo |
| :--- | :--- | :--- | :--- |
| Decodificação no estágio ID | Junção das saídas e lista de nomes na instrução ilegal | Médio | 1.8 |
| Detecção de hazard | Lista de opcodes que leem `rs1` e `rs2` | Alto: esquecer um opcode não dá erro de compilação e o programa calcula com valor velho | 1.9 |
| Estágio EX | Cadeia de prioridade do resultado e das paradas | Médio | 1.9 |
| Topo do núcleo | `or` de paradas e descartes | Médio | 1.9 |
| Registrador ID/EX | Um sinal por extensão | Médio | 1.9 |
| Banco de CSRs | Todos os CSRs num arquivo só | Alto | 1.10 |
| `misa` | Uma constante por combinação de base e `M` | Alto | 1.10 |
| Listas de fontes | O mesmo arquivo citado em perfis, manifestos e testes | Médio | 1.11 |
| Listas de extensões no Tools | Várias cópias | Médio | 1.11 |
| `isa_string` | Uma linha por extensão | Baixo | 1.11 |
| Código de boot | Um `#include` por extensão | Baixo | 1.11 |
| SoC | Linhas de interrupção e condições que citam cada periférico | Médio | 1.12 |

## 12. Fechamento da fase (portão F1)

A fase só termina quando o hardware e o software passam. A seguinte começa depois do F1. Não há instrução nova. O Spike é o simulador de referência da RISC-V. A depuração na placa é da fase 2, então o GDB aqui roda sobre o Spike.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | Toda a suíte, provas formais e síntese iguais às de antes | Testes por instrução, testes de arquitetura, comparação com o Spike, simulação e placa |
| C | Os programas de exemplo que já existem | Simulação e placa, depurado no GDB sobre o Spike |
| C++ | O mesmo programa | Simulação e placa, depurado no GDB sobre o Spike |
| Rust | O mesmo programa | Simulação e placa, depurado no `rust-gdb` sobre o Spike |

Os três programas dão o mesmo resultado e ficam versionados no repositório de testes, rodando no CI. As regras de cada linguagem estão em [TOOLCHAIN.md](TOOLCHAIN.md).

## 13. Infra

| O que falta | Opções | Recomendação |
| :--- | :--- | :--- |
| Imagens com o `riscv-tools` novo | Reconstrução automática das imagens `:latest` depois do merge do Tools | A que já existe |

## 14. Largura do endereço físico

A regra atual precisa ser atualizada. O pacote de configuração exige hoje `ADDR_BITS` de 16 a 64 e menor ou igual a `XLEN`, e o núcleo corta o endereço de `XLEN` bits para `ADDR_BITS`.

### 14.1. Base normativa<sup>[3](#nota-3)</sup><sup>[4](#nota-4)</sup>

Um *hart* (thread de hardware da RISC-V) tem um espaço de $2^{\text{XLEN}}$ bytes, circular, e as contas de endereço são feitas módulo $2^{\text{XLEN}}$. O ambiente de execução decide o que existe nesse espaço, e uma faixa sem nada é uma região inacessível. O endereço físico de supervisor é estendido com zeros até os bits físicos da implementação. Logo o barramento físico pode ser menor que `XLEN`.

### 14.2. Os dois casos

Quem escolhe a largura é a plataforma, pelo campo `address_bits` do `platform.yaml`. O Tools o leva ao pacote de configuração como `ADDR_BITS`, e os subtipos de endereço (`addr_st` e `map_addr_st`) são derivados dele. Não há mínimo fixo: o piso é o que o mapa da plataforma precisa, ou seja, o mapa cabe em $2^{\text{ADDR\_BITS}}$ bytes.

| Caso | `ADDR_BITS` máximo | Passo que o libera |
| :--- | :--- | :--- |
| Sem MMU (`PRIV_MMU = NONE`) | `XLEN`, ou seja, 32 em RV32 e 64 em RV64 | 1.14 no pacote, e a fase 7 no núcleo de 64 bits |
| RV32 com `Sv32` | 34 | 4.2 |
| RV64 com `Sv39`, `Sv48` ou `Sv57` | 56 | 9.0 |

O PMP limita o endereço físico aos bits que os seus registradores guardam, 34 em RV32 e 56 em RV64. Uma configuração com PMP e `ADDR_BITS` acima disso é recusada.

No leiaute padrão o CLINT pede 16 bits e o PLIC 22 ou mais. Um microcontrolador com mapa compacto pode ficar abaixo disso, e o Tools gera as bases do mapa conforme o tamanho.

O valor assumido quando o campo falta, 32, é só conveniência. Como proposta, o Tools o derivaria do mapa e do perfil, escolhendo a menor largura em que o mapa cabe (decisão 16).

### 14.3. Comportamento

1. O PC, os registradores e as contas de endereço seguem em `XLEN` bits.
2. Um acesso acima de `ADDR_BITS` gera falha de acesso, na busca, no load e no store. Ele nunca é truncado para um endereço que existe.
3. A falha depende de `PRIV_ACCESS_FAULTS`, que exige `Zicsr`. Sem os CSRs, o acesso não alcança dispositivo nenhum, e o comportamento fica descrito na documentação do núcleo. Como proposta, a leitura devolve zero e a escrita é descartada.

### 14.4. O que muda no código

| Onde | Como está | Como fica |
| :--- | :--- | :--- |
| `Common-Components/src/config_pkg.vhd`, linhas 248 a 253 | Exige 16 a 64 e menor ou igual a `XLEN` | Limites da seção 14.2, com o mapa conferido |
| `Tools/src/riscv_tools/memory_map/templates/config_pkg.vhd.in`, linhas 224 a 229 | As mesmas duas verificações | As mesmas novas, também no leitor de `address_bits` do Tools |
| Mapa escrito à mão no pacote do Common-Components | Literais de 32 bits ajustados por `resize`, que corta sem avisar | Literais na largura de `ADDR_BITS`, como o Tools já gera |
| `Core/src/core/stage_if.vhd`, `stage_mem.vhd` e `core.vhd` | Cortam o endereço para os bits de `addr_t`, com aliasing | Conferem o endereço inteiro e geram a falha |
| `Core/src/shared/mem_map_consts.vhd` | As regiões são decididas sobre o endereço já cortado, e a última palavra é fatiada em `ADDR_BITS` | Um endereço acima de `ADDR_BITS` não pertence a região nenhuma |
| `Platform/src/interconnect` | Valores padrão de 32 bits cortados por `resize`, e fatias que pedem uma largura mínima | Valores e fatias derivados de `ADDR_BITS` |
| `Platform/src/soc/soc.vhd` | A página sem cache e a conferência do mapa supõem uma largura mínima e valores de 32 bits, com bases em KiB num `natural` | Válidas da menor à maior largura |
| Controladores e caches do Memory | Fatiam o endereço em posições fixas | Cada fatia é conferida na menor e na maior largura |
| Testes | O pacote é verificado formalmente com `ADDR_BITS` 40 | Simulação, ACT4 e formal em mais de uma largura, abaixo de 16, em 32 e acima de 32 |

## 15. Notas

1. <a id="nota-1"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, capítulo 37 (nomes das extensões) e seção 12.3 (`Zmmul` contida na `M`).
2. <a id="nota-2"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, capítulos 6 (`Zicsr`), 7 (`Zicntr` e `Zihpm`) e 12 (`M`); [Manual RISC-V, volume II (privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-privileged.pdf), edição 20260120, capítulo 14 (`Sscofpmf`).
3. <a id="nota-3"></a>[Manual RISC-V, volume II (privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-privileged.pdf), edição 20260120, seções 3.7 (PMP, com endereço físico de 34 bits em RV32 e 56 em RV64) e 12.3 (`Sv32`).
4. <a id="nota-4"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, seção 1.4 (memória).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
