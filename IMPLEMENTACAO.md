# Implementação para o orquestrador

Este documento é a entrada de quem vai executar o plano. O orquestrador distribui cartões a agentes, confere os portões e fala com o usuário. Ele não escreve o código dos cartões.

Um *cartão* é a unidade de trabalho de um agente e leva o número do passo que executa. O *portão* é o critério de pronto que libera o que depende dele: `PN.M` fecha o passo N.M, e `FN` fecha a fase N. Nas trilhas e nas metas, o portão leva o identificador do passo, como `PG.1`.

## 1. Antes de começar

1. Ler o [README.md](README.md), o [FASES-E-PORTOES.md](FASES-E-PORTOES.md) e o documento da fase atual.
2. Conferir o estado real na `main` e nos PRs abertos de cada repositório. Esta revisão do plano reflete a `main` de 2026-12-18.
3. Levar ao usuário as decisões da seção 9 do documento [FASES-E-PORTOES.md](FASES-E-PORTOES.md) que travam o próximo portão.
4. Atualizar [ESTADO.md](ESTADO.md) a cada cartão concluído (seção 7).

Um cartão cuja decisão não foi aprovada não começa. A recomendação escrita no plano não é aprovação.

## 2. Regras de execução

| Tema | Regra |
| :--- | :--- |
| Pasta | Cada agente trabalha numa pasta própria em `Capstone/Agentes`. `Dev` é do usuário e `Verification` é só leitura |
| Guia | Ler o `CONTRIBUTING.md` do repositório e os guias da organização das linguagens que vai tocar (seção 2.1) |
| Publicação | Commits e PRs pelo GitHub App dos agentes. O último commit de cada PR é do App |
| Base | Todo PR aponta para a `main` |
| `.github/` | O App não altera. O orquestrador pede o commit ao usuário |
| Merge | Só o usuário, a menos que ele autorize outra coisa |
| Checagens | Dentro da imagem `ghcr.io/insper-riscv/dev_tools`; Python só por `uv` |
| Imagens | Sempre `:latest`, sem fixar versão |
| No laptop | Um container por vez, com no máximo 16 GB |
| Formal | Nas `workstation2` a `workstation4`, nunca no laptop |
| Placa | Reservar a placa e manter a trava dela durante toda a sessão |
| Submódulos | Cada repositório testa o que é seu; o de cima testa só a integração |
| Documentação | `pt-br` e `en` juntos |
| Endereço | Nenhum módulo de RTL nem de software supõe 32 bits; usar `addr_st` ou `ADDR_BITS` |
| Dependências | Toda constante ou generic que depende de outro tem verificação nos dois lugares, no pacote de configuração (`check_config`) e no Tools, com teste de cada uma |
| Pontos centrais | Uma extensão nova entra mexendo só na sua pasta e na tabela de extensões; o PR que editar uma lista central é recusado |
| Certificação | Toda extensão nova (`ISA_*`, `Z*` ou `S*`) em qualquer fase fecha com ACT4 (Sail) unitário (perfil mínimo) e integrado (perfil completo) no `Certification` |
| ASIC | Todo bloco e toda extensão nova deve ser compatível com ASIC (`riscv-tools asic check` verde no CI), conforme [ASIC.md](ASIC.md) |

### 2.1. Guias de contribuição, responsabilidade do orquestrador

Os guias obrigatórios ficam em [`insper-riscv/.github`, pasta `contributing`](https://github.com/insper-riscv/.github/tree/main/contributing): VHDL, Python, C, C++, Rust, Bash, Dockerfile, Markdown, Dart e Flutter. Um agente só sabe deles se o orquestrador mandar.

1. Antes de disparar um agente, o orquestrador lista as linguagens que o cartão toca.
2. A instrução do agente leva o caminho do guia de cada uma e o do `CONTRIBUTING.md` do repositório.
3. O agente declara no relatório quais guias leu e quais comandos de verificação deles rodou.
4. O segundo agente confere o PR contra os mesmos guias.
5. Onde o plano contradisser um guia, vale o guia, e o orquestrador avisa o usuário.

As regras que valem para qualquer linguagem: identificadores em inglês, comentários em português, nenhum comentário que silencie ferramenta, nenhum segredo no código. Em C e C++, `gnu23` e `gnu++23` com `-Wall -Wextra -Werror`, sem `-Wpedantic`. Em Rust, canal `stable` e edição 2024.

## 3. Ordem entre PRs

1. Tools
2. Infra
3. Common-Components
4. Core, Memory, Peripherals, GPU, TPU, NPU
5. Insper-RISC-V, Platform, PlatformApp
6. Tests, Certification, FreeRTOS, Benchmarks

O PR de um nível de cima nasce como rascunho. O orquestrador o marca como pronto depois que os de baixo entraram.

## 4. Cartões

Os repositórios `GPU`, `TPU` e `NPU` não existem. Criar um repositório é ação do usuário.

Antes do primeiro cartão de cada fase ou trilha, o orquestrador lê a seção **Infra** do documento, leva ao usuário as opções que mudam o projeto e abre o PR na Infra. A fase só começa com as imagens `:latest` atualizadas. A Infra ganha, para cada extensão da fase, um teste que compila em C, C++ e Rust e confere que a instrução foi gerada, conforme [TOOLCHAIN.md](TOOLCHAIN.md).

A coluna `Depende` diz o que precisa estar aprovado, e cartões sem dependência entre si podem rodar em paralelo. O critério de pronto de cada cartão é o portão de mesmo número no documento da fase.

### 4.1. Fase 1, base, `RVI20U32`, `MC100-32`, `MC200-32`, depuração e trace

Detalhe em [01-FASE1-MC200-DEPURACAO.md](01-FASE1-MC200-DEPURACAO.md).

| Cartão | Repositórios | Entrega | Depende |
| :--- | :--- | :--- | :--- |
| 1.1 | todos | Limpeza final de nomes, pastas de CSR e `check-names` no CI | nenhum |
| 1.2 | Common-Components, Tools, Core, Memory, Peripherals, Platform, FreeRTOS, Tests, Certification | Endereço físico `ADDR_BITS` sem mínimo fixo e trava de PMP | P1.1 |
| 1.3 | todos | Alinhamento de submódulos, CI verde e programas base C, C++ e Rust com GDB no Spike | P1.1 |
| 1.4 | Common-Components, Tools, Core, Platform, Insper-RISC-V, Certification | Multiplicador e divisor parametrizáveis (`M` para FPGA e ASIC) | P1.3 |
| 1.5 | Common-Components, Tools, Infra, Core, Memory, Platform, FreeRTOS, Tests, Certification | Comprimidas (`C`, `Zce`, `Zcmop`), `Zilsd`/`Zclsd`, cache e FreeRTOS com `C` e threads POSIX e C11/C23 (sem `A`) | P1.3 |
| 1.6 | Common-Components, Tools, Core, Platform, Tests, Certification | Manipulação de bits (`B` e `Zbc`/`Zbk*`) em RV32 | P1.3 |
| 1.7 | Common-Components, Tools, Core, Platform, Insper-RISC-V, Tests, Certification | Modo usuário `U`, `Smpmp`, `Smepmp` e `Smrnmi` (com `RVFI` em modo U) | P1.3 |
| 1.8 | Tools, Common-Components, Core, Tests, Certification | Certificação (ACT4/Sail): `RVI20U32`, `MC100-32` e `MC200-32` (`ISA_ZTSO = true`), mínimos por extensão e completos `I`/`E` | P1.2, P1.4, P1.5, P1.6 e P1.7 |
| 1.9 | Common-Components, Core, Tools | Modo de depuração (`Sdext`) | P1.8 |
| 1.10 | Core, Peripherals, Platform, Tools | Debug Module e JTAG | P1.9 |
| 1.11 | Core, Tools, Tests | Pontos de parada (`Sdtrig`) | P1.9 |
| 1.12 | Infra, Tools, VSCode, Insper-RISC-V, Tests | Depuração no código (C, C++, Rust e *semihosting*) | P1.10 e P1.11 |
| 1.13 | Core, Common-Components | Interface de trace do hart (`RHTI`) | P1.11 |
| 1.14 | Core | Codificador `E-Trace` de instruções | P1.13 |
| 1.15 | Core, Peripherals, Platform, Tools | Controle, envelope e destino em RAM | P1.14 |
| 1.16 | Core | Modos opcionais da `E-Trace`, filtros e tempo | P1.15 |
| 1.17 | Core, Common-Components | Trace de dados (`E-Trace`) | P1.15 |
| 1.18 | Peripherals, Platform | Funil, pinos (`PIB`) e ponte `ATB` | P1.15 |
| 1.19 | Tools, Infra, VSCode, Insper-RISC-V | Software da `E-Trace` | P1.12, P1.16, P1.17 e P1.18 |
| 1.20 | Core, Common-Components, Tools | Codificador `N-Trace` | P1.15 |
| 1.21 | Core, Tools | Otimizações da `N-Trace` | P1.20 e P1.16 |
| 1.22 | Tools, Infra, VSCode, Insper-RISC-V | Software da `N-Trace` | P1.19 e P1.21 |
| 1.23 | Platform, Tools, Insper-RISC-V | Conectores de trace nas placas (simulação e síntese) | P1.10, P1.18, P1.19 e P1.22 |
| 1.24 | Insper-RISC-V, Platform, Core, Tools, DOOM, FreeRTOS, Benchmarks | Reorganização de `Insper-RISC-V/src/` por categoria (`test` com `DEBUG`, `DOOM`, `FreeRTOS`, `example` e `calibration`), extração de `Benchmarks` (Embench) e conformidade | P1.8 e P1.22 |
| 1.25 | Insper-RISC-V | Síntese completa da Fase 1 | P1.8, P1.12, P1.19, P1.22, P1.23 e P1.24 |
| F1 | Tests, VSCode, Insper-RISC-V | Fechamento: hardware `MC200-32`, plataformas reorganizadas, depuração, `E-Trace`/`N-Trace` e programas (inclusive multithread leve) em C, C++ e Rust | P1.25 e os demais cartões da fase |

### 4.2. Fase 1.V, validação nas placas

Detalhe em [01V-PLACAS.md](01V-PLACAS.md). Toda a fase 1 fecha em simulação e síntese, e a fase 1.V valida o resultado na DE0-CV e na DE2-115.

| Cartão | Repositórios | Entrega | Depende |
| :--- | :--- | :--- | :--- |
| V.1 | Tests, Insper-RISC-V | Núcleo `MC200-32` e SoC na placa | F1 |
| V.2 | Peripherals, Platform, Tools, VSCode, Insper-RISC-V | Depuração na placa | PV.1 |
| V.3 | Platform, Tools, Insper-RISC-V | Trace e conectores na placa | PV.2 |
| FV | Tests, VSCode, Insper-RISC-V | Fechamento: programas (inclusive multithread leve) em C, C++ e Rust nas placas | PV.3 |

### 4.3. Fase 2, atômicas e privilégio em RV32

Detalhe em [02-ATOMICAS-E-PRIVILEGIO.md](02-ATOMICAS-E-PRIVILEGIO.md).

| Cartão | Repositórios | Entrega | Depende |
| :--- | :--- | :--- | :--- |
| 2.0 | Common-Components, Tools, Core, Memory, Platform, FreeRTOS, Tests, Certification | Atômicas `A` (`Zaamo` e `Zalrsc`) em RV32 e revisão do `FreeRTOS` POSIX para `A` | FV |
| 2.1 | Core, Common-Components, Platform, Tools | Atributos PMA do mapa | FV |
| 2.2 | Core, Common-Components, Tools | Modo supervisor | P2.1 |
| 2.3 | Common-Components, Core, Memory, Platform, Tools | MMU de 32 bits (`Sv32`) | P2.2 |
| 2.4 | Core, Peripherals, Platform | Interrupções e temporizador do supervisor e UART 16550 | P2.2 |
| 2.5 | Peripherals, Platform, Tools | PLIC completo | P2.4 |
| 2.6 | Insper-RISC-V | Síntese e placa | P2.0, P2.3 e P2.5 |
| F2 | Tests, VSCode, Insper-RISC-V | Fechamento: atômicas, privilégio e programas em C, C++ e Rust | P2.6 e os demais cartões da fase |

### 4.4. Fase 3, Linux em RV32

Detalhe em [03-LINUX-RV32.md](03-LINUX-RV32.md).

| Cartão | Repositórios | Entrega | Depende |
| :--- | :--- | :--- | :--- |
| 3.0 | Tools, Insper-RISC-V | Firmware e carregador | F2 |
| 3.1 | Insper-RISC-V, Tests | Linux RV32 | P3.0 |
| F3 | Tests, VSCode, Insper-RISC-V | Fechamento: instruções no hardware e programas em C e C++ | P3.1 e os demais cartões da fase |

### 4.5. Fase 4, barramento e caches

Detalhe em [04-MEMORIA.md](04-MEMORIA.md).

| Cartão | Repositórios | Entrega | Depende |
| :--- | :--- | :--- | :--- |
| 4.0 | Memory, Platform | Contrato do barramento | F3 |
| 4.1 | Core, Memory, Platform, Tools | AXI4 | P4.0 |
| 4.2 | Memory, Platform, Tools | Linha da L1 | P4.1 |
| 4.3 | Core, Peripherals, Memory, Platform, Tools | Mestre de DMA e destino de trace na memória (`SMEM`) | P4.1 |
| 4.4 | Core, Memory, Tools, Certification | CMO | P4.2 e P4.3 |
| 4.5 | Core, Memory, Tools, Certification | Ordem de memória (`RVWMO` e `Ztso`) | P4.1 |
| 4.6 | Common-Components, Core, Memory, Peripherals, Platform, Tools, Tests, Certification | Larguras de dados e de endereço do barramento | P4.1 e P4.2 |
| 4.7 | Insper-RISC-V | Síntese e placa | P4.4, P4.5 e P4.6 |
| F4 | Tests, VSCode, Insper-RISC-V | Fechamento: instruções no hardware e programas em C, C++ e Rust | P4.7 e os demais cartões da fase |

### 4.6. Etapa ASIC (linha principal)

Detalhe em [ASIC.md](ASIC.md). Os passos S.0 e S.1 começam após F1; S.2 a S.5 fecham após F4 no portão `FS`, que libera a fase 5.

| Cartão | Repositórios | Entrega | Depende |
| :--- | :--- | :--- | :--- |
| S.0 | Infra | Imagem com o fluxo | F1, decisão 4 |
| S.1 | Tools | Síntese com células | PS.0 |
| S.2 | Memory, Tools | Macros de memória | PS.1 e F4 |
| S.3 | Tools, Insper-RISC-V | Layout | PS.2 |
| S.4 | Tools, Insper-RISC-V | Netlist | PS.3 |
| S.5 | Tools, Platform, PlatformApp | Entrega | PS.4 |
| FS | Tests, VSCode, Insper-RISC-V | Fechamento: programas em C, C++ e Rust sobre a netlist | PS.5 e os demais cartões da etapa |

### 4.7. Fase 5, RV64 IMAC

Detalhe em [05-RV64.md](05-RV64.md).

| Cartão | Repositórios | Entrega | Depende |
| :--- | :--- | :--- | :--- |
| 5.0 | Core, Insper-RISC-V | Guardar a referência do RV32 | FS |
| 5.1 | Core | Caminho de dados em 64 bits | P5.0 |
| 5.2 | Core | Loads e stores alinhados | P5.1 |
| 5.3 | Core | CSRs e traps | P5.2 |
| 5.4 | Core | Acesso desalinhado de 8 bytes | P5.2 |
| 5.5 | Core | Demais extensões e trace | P5.3 e P5.4 |
| 5.6 | Tools, Insper-RISC-V, FreeRTOS | Ferramentas e boot | P5.0 |
| 5.7 | Core, Tools | C em RV64 | P5.5 |
| 5.8 | Core, Memory, Tools | A em RV64 | P5.5 |
| 5.9 | Core | M em 64 bits | P5.1 |
| 5.10 | Core | Variantes `ASIC_*` em 64 bits | P5.9 |
| 5.11 | Core | Divisor configurável em 64 bits | P5.9 |
| 5.12 | Core | Largura de 8 bits e tabela | P5.10 e P5.11 |
| 5.13 | Certification | Conformidade | P5.5, P5.6, P5.7, P5.8 e P5.9 |
| 5.14 | Insper-RISC-V | Síntese, placa e perfil `RVI20U64` | P5.12 e P5.13 |
| F5 | Tests, VSCode, Insper-RISC-V | Fechamento: instruções no hardware e programas em C, C++ e Rust | P5.14 e os demais cartões da fase |

### 4.8. Fase 6, `F`, `D`, `Q` e `Zfinx`

Detalhe em [06-FLOAT.md](06-FLOAT.md).

| Cartão | Repositórios | Entrega | Depende |
| :--- | :--- | :--- | :--- |
| 6.0 | Common-Components, Tools, Core, Certification | `F` | F5 |
| 6.1 | Core, Certification | `D` | P6.0 |
| 6.2 | Common-Components, Core, Memory, Tools, Certification | `Q` (128 bits) | P6.1 |
| 6.3 | Common-Components, Core, Tools, Certification | `Zfinx`, `Zdinx`, `Zhinxmin` e `Zhinx` | P6.1 |
| 6.4 | Tools, Insper-RISC-V, FreeRTOS | Software (`F`, `D`, `Q` e `Zfinx`) | P6.1 |
| 6.5 | Core, Certification | `Zcf` e `Zcd` | P6.1 |
| 6.6 | Insper-RISC-V | Síntese, ASIC e placa | P6.2, P6.3, P6.4 e P6.5 |
| F6 | Tests, VSCode, Insper-RISC-V, Certification | Fechamento: `F`, `D`, `Q` e `Zfinx` no hardware (ACT4/Sail e TestFloat) e programas em C, C++ e Rust | P6.6 e os demais cartões da fase |

### 4.9. Fase 7, `Sv39`, Linux em RV64 e perfis

Detalhe em [07-LINUX-RV64.md](07-LINUX-RV64.md).

| Cartão | Repositórios | Entrega | Depende |
| :--- | :--- | :--- | :--- |
| 7.0 | Core, Tools | MMU de 64 bits | F6 |
| 7.1 | Core, Tools | Extensões da tradução | P7.0 |
| 7.2 | Tools, Insper-RISC-V | Linux RV64 | P7.0 |
| 7.3 | Common-Components, Tools, Core, Certification | Zba em RV64 | P7.2 |
| 7.4 | Core, Certification | Zbb em RV64 | P7.3 |
| 7.5 | Core, Tools, Certification | Zbs e `B` em RV64 | P7.4 |
| 7.6 | Core, Tools, Certification | Zbc em RV64 | P7.5 |
| 7.7 | Core, Tools, Certification | Zbkb, Zbkc e Zbkx em RV64 | P7.6 |
| 7.8 | Core, Tools, Certification | Zkt | P7.7 |
| 7.9 | Core, Tools, Certification | Zcb em RV64 | P7.5 |
| 7.10 | Core, Tools, Certification | Zcmop em RV64 | F6 |
| 7.11 | Core, Tools, Certification | Zacas | F6 |
| 7.12 | Core, Memory, Tools, Certification | Zabha | F6 |
| 7.13 | Core, Tools, Certification | Zawrs | F6 |
| 7.14 | Core, Tools, Certification | Zalasr | F6 |
| 7.15 | Core, Memory, Tools, Certification | Zama16b e reserva | P7.11 a P7.14 |
| 7.16 | Core, Tools, Certification | Zfhmin e Zfh | F6 |
| 7.17 | Core, Tools, Certification | Zfa | F6 |
| 7.18 | Tools, Insper-RISC-V, Certification | Síntese, placa e todos os perfis `RVA20`, `RVA22` e `RVB23` | P7.1, P7.2, P7.8, P7.9, P7.10, P7.15, P7.16 e P7.17 |
| F7 | Tests, VSCode, Insper-RISC-V, Certification | Fechamento: instruções no hardware, todos os perfis `RVA20`, `RVA22` e `RVB23` no ACT4 e programas em C, C++ e Rust | P7.18 e os demais cartões da fase |

### 4.10. Fase 8, vários harts

Detalhe em [08-VARIOS-HARTS.md](08-VARIOS-HARTS.md).

| Cartão | Repositórios | Entrega | Depende |
| :--- | :--- | :--- | :--- |
| 8.0 | Tools | Formato da plataforma | F7 |
| 8.1 | Core, Insper-RISC-V, Peripherals, Platform | Hardware de vários harts | P8.0 |
| 8.2 | Tools, Insper-RISC-V, FreeRTOS | Software de vários harts (Linux SMP e `FreeRTOS` SMP) | P8.1 |
| 8.3 | Core, Memory, Platform, Tools, Certification | L2, coerência, `RVWMO` e `Ztso` | P8.2 |
| 8.4 | Core, Peripherals, Platform, Tools | Threads de hardware | P8.2 |
| 8.5 | Memory, Platform, Tools | Cache L3 (simulação e ASIC) | P8.3 |
| F8 | Tests, VSCode, Insper-RISC-V, Certification | Fechamento: vários harts, L2, L3, `RVWMO`/`Ztso` e programas em C, C++ e Rust | P8.3, P8.4, P8.5 e os demais cartões da fase |

### 4.11. Fase 9, CFI, hipervisor e `AIA`

Detalhe em [09-SEGURANCA-E-VIRTUALIZACAO.md](09-SEGURANCA-E-VIRTUALIZACAO.md).

| Cartão | Repositórios | Entrega | Depende |
| :--- | :--- | :--- | :--- |
| 9.0 | Core, Common-Components, Memory, Tools, Certification | Demais extensões de máquina e `Ssqosid` (sem `Smrnmi`, já na fase 1) | F8 |
| 9.1 | Tools, Insper-RISC-V | Recursos de firmware (`FWFT`) | P9.0 |
| 9.2 | Tools, Insper-RISC-V | Eventos de software (`SSE`) | P9.0 e P9.1 |
| 9.3 | Common-Components, Tools, Core, Certification | Zicfilp | F8 |
| 9.4 | Core, Certification | Zicfiss | P9.3 |
| 9.5 | Tools, Insper-RISC-V | Software | P9.1 e P9.4 |
| 9.6 | Peripherals, Memory, Platform, Tools | IOMMU | F8 |
| 9.7 | Core, Tools, Certification | Contadores do supervisor | P9.0 |
| 9.8 | Core, Tools, Certification | Hipervisor | F8 |
| 9.9 | Insper-RISC-V, Tests | Linux convidado | P9.7 e P9.8 |
| 9.10 | Insper-RISC-V, Tests | SBI obrigatória para convidados (`STA` e `NACL`) | P9.9 |
| 9.11 | Core, Common-Components, Tools, Certification | Smaia e Ssaia | F8 |
| 9.12 | Peripherals, Platform, Tools | APLIC | P9.11 |
| 9.13 | Core, Peripherals, Platform, Tools | IMSIC | P9.12 e P9.9 |
| 9.14 | Peripherals, Platform, Tools | IOMMU para máquinas virtuais | P9.6, P9.8 e P9.13 |
| 9.15 | Platform, Tools, Insper-RISC-V | Suspensão e energia obrigatórias (`HSM` e `SUSP`) | F8 |
| 9.16 | Insper-RISC-V | Síntese e placa | P9.2, P9.5, P9.10, P9.14 e P9.15 |
| F9 | Tests, VSCode, Insper-RISC-V, Certification | Fechamento: instruções no hardware e programas em C, C++ e Rust | P9.16 e os demais cartões da fase |

### 4.12. Fase 10, vetores (`V`)

Detalhe em [10-VETORIAL.md](10-VETORIAL.md).

| Cartão | Repositórios | Entrega | Depende |
| :--- | :--- | :--- | :--- |
| 10.0 | Common-Components, Tools, Core | Estado vetorial | F9, decisão 2 |
| 10.1 | Core | Acessos contíguos | P10.0 |
| 10.2 | Core | Aritmética | P10.1 |
| 10.3 | Core | Demais instruções | P10.2 |
| 10.4 | Core | 64 bits e float | P10.3 |
| 10.5 | Core, Tools, Certification | Zfbfmin | F9 |
| 10.6 | Tools, Certification, Core, FreeRTOS | V completo | P10.4 e P10.5 |
| 10.7 | Insper-RISC-V | Síntese e placa | P10.6 |
| 10.8 | Infra, Tools, Tests | Intrínsecos de vetor em C e C++ | P10.6 |
| F10 | Tests, VSCode, Insper-RISC-V, Certification | Fechamento: instruções no hardware e programas em C, C++ e Rust | P10.7, P10.8 e os demais cartões da fase |

### 4.13. Fase 11, criptografia

Detalhe em [11-CRIPTO.md](11-CRIPTO.md).

| Cartão | Repositórios | Entrega | Depende |
| :--- | :--- | :--- | :--- |
| 11.0 | Common-Components, Tools, Core, Certification | Escalar | F10 |
| 11.1 | Core, Tools, Certification | Entropia e grupos | P11.0 |
| 11.2 | Core, Tools, Certification | Bits e carry-less em vetor | P11.0 |
| 11.3 | Core, Tools, Certification | GCM, AES e SHA em vetor | P11.2 |
| 11.4 | Core, Tools, Certification | SM, grupos e latência fixa | P11.3 |
| 11.5 | Tools, Insper-RISC-V, Certification | Síntese, placa e perfil `RVA23` | P11.1 e P11.4 |
| F11 | Tests, VSCode, Insper-RISC-V, Certification | Fechamento: instruções no hardware e programas em C, C++ e Rust | P11.5 e os demais cartões da fase |

### 4.14. Fase 12, TPU

Detalhe em [12-TPU.md](12-TPU.md).

| Cartão | Repositórios | Entrega | Depende |
| :--- | :--- | :--- | :--- |
| 12.0 | Common-Components, Core | Fixar versões e medir o PE | F11, decisões 2 e 3 |
| 12.1 | Common-Components, TPU | Grade de PEs | P12.0, decisões 1 e 5 |
| 12.2 | TPU, Core, Tools | Zvvm | P12.1 |
| 12.3 | TPU, Core, Tools | Zvt | P12.2 |
| 12.4 | TPU, Core, Tools | Ztt | P12.3 |
| 12.5 | TPU, Insper-RISC-V | Demonstração | P12.4 |
| F12 | Tests, VSCode, Insper-RISC-V | Fechamento: instruções no hardware e programas em C, C++ e Rust | P12.5 e os demais cartões da fase |

### 4.15. Etapa de plataforma de servidor (linha principal)

Detalhe em [SERVIDOR.md](SERVIDOR.md). Começa depois de `F11` e fecha no portão `FSRV`.

| Cartão | Repositórios | Entrega | Depende |
| :--- | :--- | :--- | :--- |
| SRV.0 | Tools, Core | Conferir o processador | F11 |
| SRV.1 | Core, Peripherals, Platform, Tools | Tempo e interrupções | PSRV.0 |
| SRV.2 | Peripherals, Platform, Tools | IOMMU de servidor | PSRV.1 |
| SRV.3 | Peripherals, Platform, Tools | Raiz PCIe | PSRV.2 |
| SRV.4 | Core, Memory, Peripherals, Platform, Tools | Erros, qualidade de serviço e contadores | PSRV.3 e P9.0 |
| SRV.5 | Peripherals, Platform, Tools | Periféricos de servidor | PSRV.1 |
| SRV.6 | Tools, Insper-RISC-V | Firmware padrão | PSRV.3 e PSRV.5 |
| SRV.7 | Platform, Peripherals, Tools | Segurança | PSRV.6 |
| SRV.8 | Platform, Tools | Gerência | PSRV.6 |
| SRV.9 | Insper-RISC-V, Tests | Demonstração | PSRV.4, PSRV.7, PSRV.8, PSRV.10, PSRV.11, PSRV.12, PSRV.13 e PSRV.14 |
| SRV.10 | Tools, Insper-RISC-V | ACPI e SMBIOS completos | PSRV.6 |
| SRV.11 | Tools, Insper-RISC-V | Serviços do UEFI, *secure boot* e atualização | PSRV.6 |
| SRV.12 | Platform, Peripherals, Tools, Insper-RISC-V | Microcontrolador de plataforma, `RPMI`, `CPPC` e `MPXY` | PSRV.6 |
| SRV.13 | Tools, Insper-RISC-V | Energia pelo `ACPI` (`FFH`) | PSRV.10, P9.15 e PSRV.12 |
| SRV.14 | Tools, Insper-RISC-V | Qualidade de serviço para o sistema (`RQSC`) | PSRV.4 e PSRV.10 |
| FSRV | Tests, VSCode, Insper-RISC-V | Fechamento: serviço sobre uma distribuição em C, C++ e Rust | PSRV.9 e os demais cartões da etapa |

### 4.16. Trilha da GPU

Detalhe em [TRILHA-GPU.md](TRILHA-GPU.md).

| Cartão | Repositórios | Entrega | Depende |
| :--- | :--- | :--- | :--- |
| G.0 | Common-Components, Core, GPU | Tipo de núcleo e medida da lane | F4, decisão 2 |
| G.1 | GPU | Um warp com N lanes | PG.0, decisão 1 |
| G.2 | GPU | Divergência | PG.1 |
| G.3 | GPU | Memória local | PG.2 |
| G.4 | GPU | Warps e barreira | PG.3 |
| G.5 | GPU, Platform, Insper-RISC-V | Periférico no SoC | PG.4 |
| G.6 | GPU | Unidade escalar | PG.3 |
| G.7 | GPU, Peripherals, Insper-RISC-V | Renderização imediata | PG.5 |
| G.8 | GPU | Renderização por blocos | PG.7 |
| G.9 | GPU | Blocos com visibilidade adiada (`TBDR`) | PG.8 |
| G.10 | GPU, Core | GPU em modo SIMD | PG.5 e P10.7 |
| G.11 | GPU, TPU | Tensores dentro da GPU | PG.5 e P12.5 |
| G.12 | Insper-RISC-V | Aceleradores juntos | PG.5, P8.2 e P12.5 |
| FG | Tests, VSCode, Insper-RISC-V | Fechamento: instruções no hardware e programas em C, C++ e Rust | PG.5 e PG.6 |

### 4.17. Trilha da NPU

Detalhe em [NPU.md](NPU.md).

| Cartão | Repositórios | Entrega | Depende |
| :--- | :--- | :--- | :--- |
| NPU.0 | NPU, Tools | Contrato e modelo de referência | F4, decisões 5 e 6 |
| NPU.1 | Common-Components | Grade compartilhada | PNPU.0 e P1.4 |
| NPU.2 | NPU, Platform, Tools, Insper-RISC-V | Periférico no SoC | PNPU.0 |
| NPU.3 | NPU, Peripherals, Platform | DMA e produto de matrizes | PNPU.1 e PNPU.2 |
| NPU.4 | NPU | Operações de rede neural | PNPU.3 |
| NPU.5 | Tools | Conversão de modelos | PNPU.4 |
| NPU.6 | NPU, Insper-RISC-V, Tests | Driver bare-metal em C, C++ e Rust | PNPU.5 |
| NPU.7 | Insper-RISC-V | Síntese e placa | PNPU.6 |
| NPU.8 | Tools, Insper-RISC-V | Driver de Linux | PNPU.7 |
| NPU.9 | NPU, Platform, Tools, Insper-RISC-V | NPU atrás da IOMMU | PNPU.8 e P9.6 |
| FNPU | Tests, VSCode, Insper-RISC-V | Fechamento: rede de teste na placa, em C, C++ e Rust | PNPU.7, PNPU.8 e os demais cartões da trilha, menos NPU.9 |

### 4.18. Trilha de tolerância a falhas

Detalhe em [TOLERANCIA-A-FALHAS.md](TOLERANCIA-A-FALHAS.md). O critério de pronto de cada passo está na seção 9 desse documento.

| Cartão | Repositórios | Entrega | Depende |
| :--- | :--- | :--- | :--- |
| H.0 | Core, Tests, Tools | Injetor de falhas na simulação e medida sem proteção | F1 |
| H.1 | Memory, Common-Components, Tools | `SECDED` nas memórias, com varredura | PH.0 e P4.0 |
| H.2 | Core, Common-Components, Tools | Proteção do banco de registradores e do estado | PH.0 e P1.1 |
| H.3 | Core, Common-Components, Tools | `TMR` e `DMR` nas ULAs, no multiplicador e no divisor | PH.0 e P1.4 |
| H.4 | Memory, Peripherals, Platform | Barramento, periféricos, registro de erros e *watchdog* | PH.0, P4.0 e PPER.0 |
| H.5 | Core, Platform, Tools | Núcleos em passo travado ou em `TMR` | PH.2, PH.4 e P1.10 |
| H.6 | GPU, TPU, NPU | Proteção da GPU, da TPU e da NPU | PH.3, FG, F12 e FNPU |
| H.7 | Tools, Infra, Insper-RISC-V | Fluxo de ASIC que preserva a redundância | PH.3 e PS.4 |
| H.8 | Tests, Insper-RISC-V | Programas em C, C++ e Rust que tratam os erros | PH.4 |
| H.9 | Common-Components, Peripherals, Platform, Tools | Bancos de registros `RERI` | PH.4 |
| H.10 | Core, Memory, Peripherals, Common-Components, Tools | Envenenamento e exceção de erro de hardware | PH.1 e PH.9 |

### 4.19. Trilha de periféricos

Detalhe em [TRILHA-PERIFERICOS.md](TRILHA-PERIFERICOS.md).

| Cartão | Repositórios | Entrega | Depende |
| :--- | :--- | :--- | :--- |
| PER.0 | Peripherals, Platform, Common-Components, Tools | *Watchdog* | F1 |
| PER.1 | Peripherals, Platform, Common-Components, Tools | Controlador CAN | PPER.0 |
| PER.2 | Peripherals, Common-Components, Tools | CAN FD | PPER.1 |
| PER.3 | Peripherals, Platform, Common-Components, Tools | Controlador LIN | PPER.0 |
| PER.4 | Peripherals, Platform, FreeRTOS, Tests | Drivers em C, C++ e Rust | PPER.2 e PPER.3 |
| PER.5 | Tools, Insper-RISC-V | Drivers de Linux | PPER.4 e F3 |
| FPER | Tests, VSCode, Insper-RISC-V | Fechamento: periféricos no hardware e programas em C, C++ e Rust | PPER.4 |

## 5. Instrução para cada agente

```text
Cartão: <número e nome>
Leia: <documentos do plano, com caminho completo>, o CONTRIBUTING.md do repositório
Guias: <caminho do guia de cada linguagem que o cartão toca, da seção 2.1>
Repositórios: <lista>. Pasta de trabalho: Capstone/Agentes/<nome>
Entrega: <do cartão>, com docs/pt-br e docs/en atualizadas
Pronto quando: <texto do portão>
Não faça: merge, mudança em .github/, nada fora da entrega
Regras: seção 2 do documento [IMPLEMENTACAO.md](IMPLEMENTACAO.md)
Relatório: PRs, guias lidos e comandos deles rodados, o que foi verificado de fato, o que ficou de fora, dúvidas
```

## 6. Fechar um portão

1. CI verde em todos os PRs do cartão.
2. `docs/pt-br` e `docs/en` de cada repositório tocado atualizadas com o que mudou, no mesmo PR.
3. Cada extensão nova passa nas provas da seção 1 de [TOOLCHAIN.md](TOOLCHAIN.md), ou a limitação fica registrada e o usuário a aceita.
4. Evidência anotada no PR.
5. Um segundo agente, sem o contexto de quem implementou, confere o critério do portão e compara as `docs/` com o código.
6. O usuário revisa e faz o merge.
7. O orquestrador atualiza o [ESTADO.md](ESTADO.md).

No fim de cada fase, o orquestrador confere a `main` de cada repositório depois dos merges e pede a aprovação do usuário para abrir a fase seguinte.

Nos portões P1.8, P5.14, P7.18 e P11.5 ele confere também as metas de perfil de [PERFIS.md](PERFIS.md).

## 7. Estado e retomada

[ESTADO.md](ESTADO.md) tem uma linha por cartão. Quem retoma o trabalho lê o arquivo e confere os PRs antes de disparar qualquer agente.

| Coluna | Conteúdo |
| :--- | :--- |
| Cartão | Número |
| Situação | a fazer, em andamento, em revisão, mesclado ou travado |
| Agente e pasta | Quem está com o cartão |
| PRs | Links |
| Evidência | Onde está a prova do portão |
| Trava | O que impede o avanço |

## 8. Quando parar e perguntar

- Uma decisão do plano ainda não foi aprovada.
- O código real contradiz o plano.
- Um portão falha duas vezes pelo mesmo motivo.
- A entrega exige mudar `.github/`, criar repositório ou fazer merge.
- O Fmax ou a área do RV32 pioram.
- Não há placa livre para um portão que pede placa.

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
