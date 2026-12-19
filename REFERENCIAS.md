# Referências

## 1. Fontes

| Referência | Endereço | Lida em |
| :--- | :--- | :--- |
| NEORV32, processador e SoC RISC-V em VHDL (BSD-3-Clause) | <https://github.com/stnolting/neorv32> | commit `e0059a4` |
| Vortex, GPGPU RISC-V (Apache 2.0) | <https://github.com/vortexgpgpu/vortex> | commit `aeb3e32` |
| Artigo do Vortex, MICRO 2021 | <https://doi.org/10.1145/3466752.3480128> | resumo |
| Gemmini, gerador de arranjo sistólico para RISC-V (Berkeley) | <https://github.com/ucb-bar/gemmini> | commit `27e74cd` |
| Artigo do Gemmini, DAC 2021 | <https://arxiv.org/abs/1911.09925> | resumo |
| Artigo da TPU do Google, ISCA 2017 | <https://arxiv.org/abs/1704.04760> | resumo |
| Vídeo sobre tipos de multiplicador (a partir de 14:56) | <https://youtu.be/vDwLVl_A_Sk?t=896> | trecho de multiplicadores |

## 2. NEORV32

Processador e SoC RISC-V de 32 bits em VHDL independente de plataforma (licença BSD-3-Clause), configurado por generics de topo para extensões ISA, multiplicador rápido, PMP, depurador no chip (`OCD`), trace e SMP de dois núcleos. Por usar a mesma linguagem (VHDL), é a referência principal de parametrização modular do núcleo, organização de extensões opcionais sem primitivas presas a fabricante e suporte a `Zfinx`.

| Aproveitar | Deixar de fora |
| :--- | :--- |
| Exposição modular de extensões por constantes ou generics com prefixo uniforme (`ISA_*`) | Acoplamento das escolhas de plataforma diretamente no topo do núcleo em vez de pacote gerado |
| Parametrização separada de multiplicador rápido (DSP) e iterativo, sem depender de primitiva proprietária | Restrição a 32 bits sem MMU e limite fixo de dois núcleos (`DUAL_CORE_EN`) |
| Organização limpa de `U`, `Smpmp`, `Zfinx`, depuração no chip (`Sdext`/`Sdtrig`) e porta de trace | Ausência de RV64, vetores (`V`), Linux com MMU e aceleradores GPU/TPU |

O mapeamento direto entre os parâmetros do NEORV32 e os deste projeto está na seção 5 de [00-NUCLEO-CONFIGURAVEL.md](00-NUCLEO-CONFIGURAVEL.md).

## 3. Vortex

O pipeline tem 6 estágios: escalonamento, busca, decode, emissão, execução e commit. Um warp (grupo de threads que compartilha o PC) é emitido por ciclo, cada warp tem fila própria de instruções e um placar controla os registradores. A divergência, quando as threads de um warp seguem caminhos diferentes, usa por warp uma pilha IPDOM, o ponto em que os caminhos se encontram de novo.

A multiplicação inteira usa um operador de 33x33 por lane (o hardware que executa uma thread), em DSP quando há, e a divisão é sequencial. O multiplicador Wallace do repositório serve ao ponto flutuante e à unidade de tensores.

| Aproveitar | Deixar de fora |
| :--- | :--- |
| Codificação das instruções e endereços de CSR | Placar, filas por warp e várias emissões |
| Pilha IPDOM | Hierarquia de caches e clusters |
| Operandos de 33 bits no multiplicador, e as unidades de rasterização, textura e saída como modelo | *Ray tracing* e ponto flutuante |
| Multiplicação de 64 bits em várias passagens, quando houver RV64 | Runtime e OpenCL |

O Vortex também tem uma unidade de tensores que calcula `C += A · B` por blocos, como unidade de execução dentro da GPU, com dados em registradores ou memória compartilhada. É a referência de desenho do passo G.11, que liga a grade de PEs como unidade de execução da GPU.

## 4. Gemmini

Arranjo sistólico acoplado a um núcleo RISC-V por instruções próprias. O acesso à memória corre separado da execução, com scratchpad de entradas em 8 bits, acumulador de 32 bits, escala na saída e DMA.

| Aproveitar | Deixar de fora |
| :--- | :--- |
| Fluxo *weight-stationary*, em que os pesos ficam parados na grade | Fluxo *output-stationary* e transposição |
| Acumulador de largura maior que os operandos | TLB e endereços virtuais |
| Grade de elementos de processamento (PE) com registradores de atraso | Desenrolamento de laços em hardware |
| Cabeçalho em C gerado a partir dos parâmetros | Convolução, *pooling* e formatos de ponto flutuante reduzido |

## 5. Uso do código

O Core e o NEORV32 são em VHDL, o Vortex é em SystemVerilog e o Gemmini é em Chisel. Todos servem exclusivamente de referência arquitetural e de desenho, e nenhum código é copiado.

## 6. Extensões de matriz da RISC-V

Situação lida em 2026-12-13. Nenhuma está ratificada e nenhuma tem opcodes definitivos.

| Extensão | Estado guardado | Exige `V` | Situação |
| :--- | :--- | :--- | :--- |
| [AME](https://riscv.atlassian.net/wiki/spaces/AMEX/pages/55083420/AME+Ratification+Plan) (`Ztt`) | Registradores de matriz e de acumulador próprios | não | Em especificação; ratificação prevista para 2027-04-29 |
| [IME](https://riscv.atlassian.net/wiki/spaces/IMEX/pages/598867969/IME+Ratification+Plan) (`Zvvm`) | Usa os registradores vetoriais | sim | Congelamento pedido em 2026-08-24, sem aprovação registrada |
| [VME](https://github.com/riscv/riscv-isa-manual/pull/2997) (`Zvt*`) | Blocos de matriz próprios sobre a `V` | sim | Rascunho |

O plano implementa as três, na ordem descrita em [12-TPU.md](12-TPU.md). O Gemmini serve de referência para a grade de PEs e para a [NPU](NPU.md), e as suas instruções próprias não são adotadas.

## 7. Manuais

### 7.1. Especificações RISC-V

Os manuais RISC-V citados nas notas seguem a edição 20260120. As versões publicadas, que podem ser mais novas, são listadas abaixo.

| Documento | Endereço |
| :--- | :--- |
| Volume I, não privilegiado | <https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf> |
| Volume II, privilegiado | <https://docs.riscv.org/reference/isa/_attachments/riscv-privileged.pdf> |
| Perfis `RVI20`, `RVA20` e `RVA22` | <https://docs.riscv.org/reference/rva20-rvi20-rva22/_attachments/RISC-V_Profiles.pdf> |
| Perfil `RVA23` | <https://docs.riscv.org/reference/rva23/_attachments/rva23-profile.pdf> |
| Perfil `RVB23` | <https://docs.riscv.org/reference/rvb23/_attachments/rvb23-profile.pdf> |
| Depuração (*RISC-V Debug*) 1.0 | <https://docs.riscv.org/reference/debug/_attachments/riscv-debug-specification.pdf> |
| Interrupções (`AIA`) 1.0 | <https://docs.riscv.org/reference/aia/_attachments/riscv-interrupts.pdf> |
| PLIC | <https://docs.riscv.org/reference/plic/_attachments/riscv-plic.pdf> |
| ABI (`psABI`) 1.0 | <https://docs.riscv.org/reference/abi/_attachments/riscv-abi.pdf> |
| Intrínsecos de vetor em C 1.0 | <https://docs.riscv.org/reference/vector-c-intrinsics/_attachments/v-intrinsic-spec.pdf> |
| Trace `E-Trace` 2.1 | <https://docs.riscv.org/reference/e-trace/_attachments/riscv-trace-spec.pdf> |
| Interface do hart ao codificador (`RHTI`) 1.0 | <https://docs.riscv.org/reference/hti/_attachments/riscv-hart-trace-interface.pdf> |
| *Trace Control Interface* 1.0 | <https://docs.riscv.org/reference/trace-control-interface/_attachments/RISC-V-Trace-Control-Interface.pdf> |
| Encapsulamento de pacotes de trace 1.0 | <https://docs.riscv.org/reference/trace-encap/_attachments/e-trace-encap.pdf> |
| Trace `N-Trace` 1.0 | <https://docs.riscv.org/reference/nexus-trace/_attachments/RISC-V-N-Trace.pdf> |
| Conectores de trace 1.0 | <https://docs.riscv.org/reference/trace-connectors/_attachments/RISC-V-Trace-Connectors.pdf> |
| Registros de erro (`RERI`) 1.0 | <https://docs.riscv.org/reference/ras-eri/_attachments/riscv-reri.pdf> |
| IOMMU | <https://docs.riscv.org/reference/iommu/_attachments/riscv-iommu.pdf> |
| Tabela `ACPI` de mapeamento de E/S (`RIMT`) | <https://docs.riscv.org/reference/acpi-rimt/_attachments/rimt-spec.pdf> |
| *Server SoC* | <https://docs.riscv.org/reference/server-soc/_attachments/riscv-server-soc.pdf> |
| *Boot and Runtime Services* | <https://docs.riscv.org/reference/brs/_attachments/riscv-brs-spec.pdf> |
| *Supervisor Binary Interface* 3.0 | <https://docs.riscv.org/reference/sbi/_attachments/riscv-sbi.pdf> |
| *UEFI Protocol* 1.0.0 | <https://docs.riscv.org/reference/uefi/_attachments/RISCV_UEFI_PROTOCOL-spec.pdf> |
| *Functional Fixed Hardware* (`ACPI`) 1.0.1 | <https://docs.riscv.org/reference/acpi-ffh/_attachments/riscv-ffh.pdf> |
| *Platform Management Interface* (`RPMI`) 1.0 | <https://docs.riscv.org/reference/rpmi/_attachments/riscv-rpmi.pdf> |
| Tabela `ACPI` de qualidade de serviço (`RQSC`) 1.0.0 | <https://docs.riscv.org/reference/rqsc/_attachments/riscv-rqsc.pdf> |
| *Capacity and Bandwidth QoS* (`CBQRI`) 1.0 | <https://docs.riscv.org/reference/cbqri/_attachments/riscv-cbqri.pdf> |
| *Semihosting* 1.0 | <https://docs.riscv.org/reference/semihosting/_attachments/riscv-semihosting.pdf> |
| Plataforma de servidor | <https://docs.riscv.org/reference/server-platform/_attachments/riscv-server-platform.pdf> |

### 7.2. Manuais de placas, memórias e normas

Referências públicas dos manuais das placas suportadas em `Platform/boards`, das memórias externas e das normas técnicas citadas no plano.

| Documento | Endereço | Uso no plano |
| :--- | :--- | :--- |
| Manual da placa DE0-CV (Terasic, Cyclone V `5CEBA4F23C7`) | <https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=139&No=921> | Fases 1.V, 2, 4, 6 e trilhas (ALMs, M10K, SDRAM 64 MB, VGA, PS/2, microSD, GPIO) |
| Manual da placa DE2-115 (Terasic, Cyclone IV E `EP4CE115F29C7`) | <https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=139&No=502> | Fases 1.V, 2 a 12 e trilhas (LEs, M9K, SDRAM 128 MB, SRAM 2 MB, Flash NOR 8 MB, HSMC `Mictor-38`, GPIO) |
| Manual da placa DE0-Nano (Terasic, Cyclone IV E `EP4CE22F17C6`) | <https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=139&No=593> | Plataformas de exemplo em `Insper-RISC-V/src/example/DE0-Nano` (passo 1.24) |
| Manual da placa DE0-Nano-SoC (Terasic, Cyclone V SoC `5CSEMA4U23C6`) | <https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=167&No=941> | Plataformas de exemplo em `Insper-RISC-V/src/example/DE0-Nano-SoC` (passo 1.24) |
| Manual da placa DE10-Lite (Terasic, MAX 10 `10M50DAF484C7G`) | <https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=205&No=1021> | Plataformas de exemplo em `Insper-RISC-V/src/example/DE10-Lite` (passo 1.24) |
| Manual da placa DE10-Nano (Terasic, Cyclone V SoC `5CSEBA6U23I7`) | <https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=205&No=1046> | Plataformas de exemplo em `Insper-RISC-V/src/example/DE10-Nano` (passo 1.24) |
| Documentação do Arduino MKR Vidor 4000 (`ABX00022`, Cyclone 10 LP `10CL016`) | <https://docs.arduino.cc/hardware/mkr-vidor-4000> | Plataformas de exemplo em `Insper-RISC-V/src/example/MKR-Vidor-4000` (passo 1.24) |
| Folha de dados da SDRAM ISSI `IS42S16320F` (512 Mb) | <https://www.issi.com/WW/pdf/42-45R-S86400F_16320F_32160F.pdf> | Temporização, refresh e largura da SDRAM nas placas DE0-CV, DE10-Lite e DE2-115 (fases 3 e 4) |
| IEEE Std 1685-2022 (`IP-XACT`) | <https://standards.ieee.org/ieee/1685/7435/> | Descrição padrão de componentes e mapas de registradores |
| ISO/IEC 9899:2024 (C23) | <https://www.iso.org/standard/82075.html> | Norma da linguagem C, `<threads.h>` e `<stdatomic.h>` ([TOOLCHAIN.md](TOOLCHAIN.md)) |
| AMBA AXI4 (`ARM IHI 0022`) | <https://developer.arm.com/documentation/ihi0022/latest> | Contrato do barramento AXI4, bursts e exclusividade (fase 4) |
| IEEE 754-2019 e Berkeley SoftFloat/TestFloat | <https://standards.ieee.org/standard/754-2019.html> e <https://github.com/ucb-bar/berkeley-testfloat-3> | Arredondamento, flags e validação de `F`, `D`, `Q`, `Zfinx` e `Zfh` (fases 6 e 7) |
| ISO 11898-1/2 (CAN e CAN FD) e ISO 17987 (LIN) | <https://www.iso.org/standard/85633.html> e <https://www.iso.org/standard/75815.html> | Controladores da trilha de periféricos ([TRILHA-PERIFERICOS.md](TRILHA-PERIFERICOS.md)) |
| RTCA `DO-254`/`DO-178C` e `ECSS-Q-ST-60-02`/`ECSS-Q-HB-60-02` | <https://www.rtca.org> e <https://ecss.nl> | Referências de confiabilidade e radiação ([TOLERANCIA-A-FALHAS.md](TOLERANCIA-A-FALHAS.md)) |

## 8. Cobertura do volume I (não privilegiado)

| Capítulo | Assunto | No plano |
| :--- | :--- | :--- |
| 2 e 3 | RV32I, RV32E e RV64E | já no núcleo (RV64E com a fase 5) |
| 4 | RV64I | fase 5 |
| 5 a 7 | `Zifencei`, `Zicsr`, `Zicntr`, `Zihpm` | já no núcleo |
| 8 e 9 | `Zihintntl`, `Zihintpause` | já no núcleo |
| 10 | `Zimop` | já no núcleo; a `Zcmop` comprimida em RV32 na fase 1 e em RV64 no passo 7.10 |
| 11 | `Zicond` | já no núcleo |
| 12 | `M` e `Zmmul` | já no núcleo; circuitos parametrizáveis na fase 1 e 64 bits na fase 5 |
| 13 a 17 | `A`, `Zawrs`, `Zacas`, `Zabha`, `Zalasr` | `A` nas fases 2 e 5; as demais na fase 7 |
| 18 a 20 | RVWMO, `Ztso`, CMO | `Ztso` obrigatório nos perfis da fase 1 e validado com `RVWMO` e CMO nas fases 4 e 8 |
| 21 a 27 | `F`, `D`, `Q`, `Zfh`, `BF16`, `Zfa`, `Zfinx` | `F`, `D`, `Q` e família `Zfinx` na fase 6; `Zfh` e `Zfa` na fase 7; `BF16` na fase 10 |
| 28 | `C` | fases 1 e 5 |
| 29 | `Zc*` | `Zca`, `Zcb`, `Zcmp`, `Zcmt` e `Zce` em RV32 na fase 1; `Zcf` e `Zcd` na fase 6; `Zcb` em RV64 na fase 7 |
| 30 | Manipulação de bits | RV32 na fase 1; RV64 na fase 7 |
| 31 | `V` | fase 10 |
| 32 | Criptografia escalar (`Zk*`, `Zkt`, `Zkr`) | `Zbc` e `Zbk*` em RV32 na fase 1; RV64 e `Zkt` na fase 7; o resto na fase 11 |
| 33 | Criptografia vetorial | fase 11 |
| 34 | Integridade de fluxo (`Zicfilp`, `Zicfiss`) | fase 9 |
| 35 | `Zilsd` e `Zclsd`, pares de load e store no RV32 | fase 1 (passo 1.5) |
| 36 e 37 | Tabela de instruções e nomes | consulta |

## 9. Cobertura do volume II (privilegiado)

| Capítulo | Assunto | No plano |
| :--- | :--- | :--- |
| 2 e 3 | CSRs, modo máquina, modo usuário, traps, reset | já no núcleo; 64 bits na fase 5 |
| 3.6 e 3.7 | Atributos de memória (PMA) e proteção (PMP) | `Smpmp` na fase 1; PMA na fase 2 |
| 4 a 6 | `Smstateen`, `Smcsrind`, `Smepmp` | `Smepmp` na fase 1; os demais na fase 9 |
| 7 e 9 | `Smcntrpmf`, `Smcdeleg` | fase 9 |
| 8 e 10 | `Smrnmi`, `Smdbltrp` | `Smrnmi` na fase 1; `Smdbltrp` na fase 9 |
| 11 | `Smctr` | fase 9 |
| 12 | Supervisor, `Sv32` a `Sv57` e extensões `Sv*` | supervisor e `Sv32` na fase 2; o resto na fase 7 |
| 12.13 | `Ssqosid` | fase 9 (passo 9.0) |
| 13 | `Sstc` | fase 2 |
| 14 | `Sscofpmf` | já no núcleo |
| 15 | `H` | fase 9 |
| 16 | CFI | fase 9 |
| 17 e 18 | `Ssdbltrp` e mascaramento de ponteiro | fase 9 |

Os itens abaixo não fazem parte dos dois volumes e têm especificações próprias. Os endereços estão na seção 7.

| Especificação | Onde está no plano |
| :--- | :--- |
| Depuração no chip (*RISC-V Debug*) | fase 1, passos 1.9 a 1.11 |
| IOMMU | passo 9.6; segundo estágio no 9.14; uso de servidor no SRV.2 |
| `E-Trace`, `N-Trace`, interface do hart, controle, envelope e conectores de trace | [TRACE.md](TRACE.md), passos 1.13 a 1.23 |
| `RERI` | [TOLERANCIA-A-FALHAS.md](TOLERANCIA-A-FALHAS.md), passos H.9 e H.10 |
| `AIA` | fase 9, passos 9.11 a 9.13 |
| PLIC | já existe no projeto, com um contexto; [PLIC.md](PLIC.md), passos 2.4, 2.5, 8.1 e 8.4 |
| Vídeo sobre os tipos de multiplicador, a partir de 14:56 | <https://youtu.be/vDwLVl_A_Sk?t=896> |
| *Server Platform*, *Server SoC* e *Boot and Runtime Services* | [SERVIDOR.md](SERVIDOR.md); alguns itens entram antes, nos passos 1.11, 2.4, 3.0 e 9.0 |
| SBI | [03-LINUX-RV32.md](03-LINUX-RV32.md), passos 3.0, 9.1, 9.2, 9.7, 9.8, 9.10 e 9.15; `CPPC` e `MPXY` no SRV.12 |
| *UEFI Protocol*, `FFH`, `RPMI` | [SERVIDOR.md](SERVIDOR.md), passos SRV.6, SRV.13 e SRV.12 |
| `CBQRI` e `RQSC` | [09-SEGURANCA-E-VIRTUALIZACAO.md](09-SEGURANCA-E-VIRTUALIZACAO.md), passo 9.0; [SERVIDOR.md](SERVIDOR.md), passos SRV.4 e SRV.14 |
| *Semihosting* | [TOOLCHAIN.md](TOOLCHAIN.md), passo 1.12 |
| Perfis `RVI20`, `MC100-32`, `MC200-32`, `RVA20`, `RVA22`, `RVA23` e `RVB23` | metas em [PERFIS.md](PERFIS.md) |

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
