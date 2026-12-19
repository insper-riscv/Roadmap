# Fase 9: integridade de fluxo, hipervisor e interrupções por mensagem

## 1. O que entra

São os recursos que vêm sobre o Linux com vários harts: a integridade do fluxo de execução, as demais extensões privilegiadas, a IOMMU, o hipervisor e a arquitetura de interrupções `AIA`.

## 2. Integridade de fluxo (CFI)<sup>[1](#nota-1)</sup>

São defesas em hardware contra ataques que sequestram o fluxo do programa.

| Extensão | Constante | O que faz | Exige |
| :--- | :--- | :--- | :--- |
| `Zicfilp` | `ISA_ZICFILP` | Um salto indireto (`JALR`, `C.JR`, `C.JALR`) com `rs1` diferente de `x1`, `x5` e `x7` só pode cair numa instrução `lpad`; retornos e saltos guardados por software são isentos | `ISA_ZICSR` |
| `Zicfiss` | `ISA_ZICFISS` | Pilha de sombra: o endereço de retorno é guardado também numa pilha protegida e conferido na volta | `ISA_ZICSR`, `ISA_ZIMOP` e `ISA_ZAAMO` |

Cada exigência tem verificação no pacote de configuração e no Tools. As formas comprimidas do `Zicfiss` dependem do `Zcmop`.

Ela usa o modo supervisor, a MMU e o suporte do kernel.

### 2.1. Valores

| Campo | Valor |
| :--- | :--- |
| CSR `ssp` | `0x011` |
| Causa da exceção de verificação | 18 |

### 2.2. Pilha de sombra

- Guardar e conferir o retorno são instruções explícitas (`sspush`, `sspopchk`), postas pelo compilador. O hardware não faz isso sozinho em chamadas e retornos.
- A página da pilha de sombra usa `R=0`, `W=1`, `X=0`, combinação reservada quando `menvcfg.SSE` está desligado.
- O uso em modo usuário exige modo supervisor, e não há uso em modo máquina.

## 3. Extensões de máquina<sup>[2](#nota-2)</sup>

| Item | Constante | O que faz | Exige |
| :--- | :--- | :--- | :--- |
| `Smstateen`, `Ssstateen` | `ISA_SMSTATEEN` | Impede que um modo menor use estado que o sistema operacional não salva | `ISA_ZICSR` |
| `Smcsrind`, `Sscsrind` | `ISA_SMCSRIND` | Acesso indireto a grupos de CSRs | `ISA_ZICSR` |
| `Smrnmi` | `ISA_SMRNMI` | Interrupção não mascarável da qual se pode retornar (já entregue em RV32 na fase 1) | `ISA_ZICSR` |
| `Smdbltrp`, `Ssdbltrp` | `ISA_SMDBLTRP`, `ISA_SSDBLTRP` | Detecta um trap dentro do tratamento de outro | `ISA_ZICSR`; a `Ssdbltrp` exige `PRIV_S_MODE` |
| Mascaramento de ponteiro | `ISA_SMMPM`, `ISA_SMNPM`, `ISA_SSNPM` | Ignora os bits altos do endereço, para marcar ponteiros | `RV64`; a `Ssnpm` exige também `PRIV_S_MODE` |
| `Ssstrict` | `ISA_SSSTRICT` | Toda codificação reservada gera instrução ilegal, em vez de executar algo | `ISA_ZICSR` |
| `Ssqosid` | `ISA_SSQOSID` | CSR `srmcfg` levando `RCID` e `MCID` para qualidade de serviço em caches (controlado pelo bit 55 de `mstateen0`) | `ISA_ZICSR` e `PRIV_S_MODE` |
| Garantias de perfil | nenhuma | `Ziccif`, `Ssccptr`, `Sstvecd`, `Sstvala`, `Sscounterenw` e `Ssu64xl`, descritas em [PERFIS.md](PERFIS.md) | nenhuma |

Cada exigência tem verificação no pacote de configuração e no Tools.

## 4. Extensões privilegiadas do sistema operacional<sup>[3](#nota-3)</sup>

A `Sstc` é do passo 2.4.

| Extensão | Constante | O que faz | Exige |
| :--- | :--- | :--- | :--- |
| `Smcntrpmf` | `ISA_SMCNTRPMF` | Os contadores ignoram os modos que se escolher | `ISA_ZICNTR` |
| `Smcdeleg`, `Ssccfg` | `ISA_SMCDELEG` | Entrega contadores ao supervisor | `ISA_SMCSRIND` e `PRIV_S_MODE` |
| `Smctr`, `Ssctr` | `ISA_SMCTR` | Registro dos últimos desvios, para perfilar | `ISA_SMCSRIND` e `PRIV_S_MODE` |
| `H` | `ISA_H` | Hipervisor, com tradução de endereços em dois estágios | base `I`, `PRIV_S_MODE` e `PRIV_MMU` |

A delegação do estouro de contadores ao convidado é a `Shlcofideleg`, uma extensão separada e opcional. Sem ela, `hideleg[13]` é sempre zero.

## 5. Valores das interrupções

| Interrupção | Supervisor | Máquina |
| :--- | :--- | :--- |
| de software | 1 | 3 |
| do temporizador | 5 | 7 |
| externa | 9 | 11 |
| estouro de contador (`Sscofpmf`) | 13 | 13 |

| `mtvec` e `stvec`, campo `MODE` | Significado |
| :--- | :--- |
| 0 | todas as causas vão ao endereço base |
| 1 | interrupções vão a $\text{base} + 4 \times \text{causa}$ |

O estouro de contador tem o número 13 nos dois níveis. Ele é tratado em modo máquina e só vai ao supervisor se delegado por `mideleg[13]`.

### 5.1. Hipervisor (passo 9.8)

- Causas de exceção que só existem com `H`: 10 (`ecall` do supervisor convidado), 20, 21 e 23 (falhas de página de convidado na busca, no load e no store) e 22 (instrução virtual).
- Interrupções que só existem com `H`: 2, 6 e 10 (convidado) e 12 (externa de convidado).

## 6. Controlador de interrupções (AIA)<sup>[4](#nota-4)</sup>

O projeto tem hoje o CLINT (temporizador e interrupções de software) e o PLIC, que continuam sendo o padrão. A `AIA` (*Advanced Interrupt Architecture*) é a arquitetura mais nova, com interrupções por mensagem e suporte a máquinas virtuais.

| Parte | Constante | O que faz | Exige |
| :--- | :--- | :--- | :--- |
| `Smaia`, `Ssaia` | `ISA_SMAIA`, `ISA_SSAIA` | CSRs novos de interrupção, prioridades e mais causas | `Smaia` exige `ISA_ZICSR` e `PRIV_M_INTERRUPTS`; `Ssaia` exige também `PRIV_S_MODE` |
| `APLIC` | `INT_CONTROLLER = APLIC` | Substitui o PLIC para interrupções por fio, e pode convertê-las em mensagens | nenhuma no modo direto |
| `IMSIC` | `INT_CONTROLLER = APLIC_IMSIC` | Recebe interrupções como escritas na memória, uma fila por hart e por máquina virtual | `ISA_SMAIA` |

`INT_CONTROLLER` vale `PLIC` (padrão), `APLIC` ou `APLIC_IMSIC`. Cada exigência é verificada no pacote de configuração e no Tools.

A `AIA` tem o seu próprio acesso indireto a CSRs, pelos pares `*iselect` e `*ireg`. A `Smcsrind` não é pré-requisito; quando presente, ela estende esse acesso. O `APLIC` e a IOMMU (a tradução de endereços para os dispositivos que acessam a memória) são componentes fora do núcleo, e `Smaia` e `Ssaia` não os implicam. Um `IMSIC` recebe até 2047 identidades, em múltiplos de 64 menos um, a partir de 63.

## 7. IOMMU<sup>[5](#nota-5)</sup>

A MMU protege a memória dos programas. A IOMMU faz o mesmo com os dispositivos que acessam a memória sozinhos (DMA), como vídeo, rede, a GPU e a TPU.

```text
dispositivo --(endereço do dispositivo)--> IOMMU --(físico)--> memória
                                             |
                          diretório de dispositivos e tabelas de página na memória
```

| Parte | Função |
| :--- | :--- |
| `ddtp` | Liga a IOMMU e aponta o diretório de dispositivos: `Off`, `Bare`, `1LVL`, `2LVL` ou `3LVL` |
| Contexto do dispositivo | Escolhe o espaço de endereços pelo `device_id`, de até 24 bits |
| Contexto do processo | Escolhe pelo `process_id`, de até 20 bits, para compartilhar o espaço de um programa |
| Primeiro estágio | `Sv32`, `Sv39`, `Sv48` ou `Sv57`, nos mesmos formatos da MMU |
| Segundo estágio | Para máquinas virtuais, com o hipervisor |
| Fila de comandos e fila de falhas | Ficam na memória: o software pede invalidações e recebe os erros |
| Tabelas de `MSI` | Redirecionam interrupções por mensagem (`MSI`) de dispositivo para o convidado, com o `IMSIC`, o receptor dessas mensagens no passo 9.13 |

| Parâmetro | Exige | Significado |
| :--- | :--- | :--- |
| `SOC_IOMMU` | `PRIV_MMU` diferente de `NONE` e `MEM_BUS = AXI4` | Liga a IOMMU |
| `IOMMU_DDT_LEVELS` | `SOC_IOMMU` | 1, 2 ou 3 |
| `IOMMU_STAGE2` | `SOC_IOMMU` e `ISA_H` | Segundo estágio |

Cada exigência é verificada no pacote de configuração e no Tools. A base é do passo 9.6, e o segundo estágio e as `MSI` são do passo 9.14, porque dependem do hipervisor e do `IMSIC`.

### 7.1. Identidade dos dispositivos

Cada mestre de DMA tem um `device_id` fixo, declarado no `platform.yaml`, e cada interrupção da IOMMU tem a sua linha declarada no mesmo arquivo. É dessa declaração que saem as tabelas que descrevem a máquina ao sistema operacional, a *device tree* nesta fase e a `RIMT` na plataforma de servidor. O destino de trace na memória do sistema, do passo 4.3, também recebe um `device_id`.

## 8. Passos e portões

O portão `PN.M` é o critério de pronto do passo N.M. Uma decisão citada por número é uma escolha que o usuário aprova antes do passo; a lista está em [FASES-E-PORTOES.md](FASES-E-PORTOES.md). O ACT4 é a suíte oficial de testes de arquitetura validada contra o Sail (`sail_riscv_sim`) no `Certification` (unitário por extensão nova e integrado), e todo bloco novo deve manter o fluxo ASIC verde no CI. O Spike e o QEMU atuam como referências adicionais.

### 8.1. Passo 9.0: Demais extensões de máquina e `Ssqosid`

As demais extensões de máquina da seção 3 e o `Ssqosid` (`srmcfg` levando `RCID` e `MCID` à L2 e à L3, usado pelos controladores `CBQRI` do passo SRV.4).

- **Parâmetros:** `ISA_SMSTATEEN`, `SMCSRIND`, `SMDBLTRP`, `SSDBLTRP`, `SMMPM`, `SMNPM`, `SSNPM`, `SSSTRICT`, `ISA_SSQOSID`
- **Depende de:** F8
- **Repositórios:** Core, Common-Components, Memory, Tools, Certification
- **Pronto quando (P9.0):** testes passam no ACT4 (Sail, unitário e integrado onde coberto), contra Sail/Spike e no fluxo ASIC, e os identificadores `RCID`/`MCID` chegam à L2 e à L3

### 8.2. Passo 9.1: Recursos de firmware (`FWFT`)

O supervisor liga e desliga, em cada hart, recursos que só o modo máquina alcança: delegação da exceção de acesso desalinhado, *double trap*, atualização dos bits A e D pelo hardware, mascaramento de ponteiro, *landing pad* e pilha de sombra. Todos partem desligados, menos a delegação, cujo valor inicial é de cada implementação. Um pedido pode travar o valor até o próximo reset, e o valor sobrevive a uma suspensão que perde o contexto. *Landing pad* e pilha de sombra são testados no passo 9.5.

- **Parâmetros:** `ISA_SSDBLTRP`, `ISA_SVADU`, `ISA_SSNPM`, `ISA_ZICFILP`, `ISA_ZICFISS`; o firmware só oferece o que o hardware tem, e o Tools confere isso
- **Depende de:** P9.0
- **Repositórios:** Tools, Insper-RISC-V
- **Pronto quando (P9.1):** Um teste em modo supervisor liga e desliga cada recurso presente, a trava impede a mudança e um recurso ausente responde `SBI_ERR_NOT_SUPPORTED`

### 8.3. Passo 9.2: Eventos de software (`SSE`)

O firmware injeta um evento que passa à frente de todos os *traps* e interrupções. O supervisor registra um tratador, liga o evento e desmascara o hart, que começa mascarado. Há eventos locais, de um hart, e globais, do sistema; a prioridade menor vence e um evento mais prioritário interrompe o tratador em execução. Os eventos padrão são os de erro de hardware (`RAS`) de alta e de baixa prioridade, *double trap*, estouro de contador e os injetados por software.

- **Parâmetros:** `ISA_SSCOFPMF` para o estouro de contador; `ISA_SSDBLTRP` e o passo 9.1 para o *double trap*
- **Depende de:** P9.0 e P9.1
- **Repositórios:** Tools, Insper-RISC-V
- **Pronto quando (P9.2):** Um evento injetado por software e um de estouro de contador interrompem um tratador em execução na ordem da norma, e a conclusão volta ao ponto interrompido

### 8.4. Passo 9.3: Zicfilp

Destino de salto indireto marcado com `lpad`.

- **Parâmetros:** `ISA_ZICFILP`
- **Depende de:** F8
- **Repositórios:** Common-Components, Tools, Core
- **Pronto quando (P9.3):** Salto para destino sem marca gera exceção

### 8.5. Passo 9.4: Zicfiss

Pilha de sombra e permissão de página.

- **Parâmetros:** `ISA_ZICFISS`
- **Depende de:** P9.3
- **Repositórios:** Core
- **Pronto quando (P9.4):** Retorno adulterado gera exceção

### 8.6. Passo 9.5: Software

Compilador, bibliotecas e kernel. O kernel liga o *landing pad* e a pilha de sombra pela extensão `FWFT` da SBI, do passo 9.1, e o firmware salva e restaura esse estado nos seus serviços.

- **Parâmetros:** opções de CFI do compilador
- **Depende de:** P9.1 e P9.4
- **Repositórios:** Tools, Insper-RISC-V
- **Pronto quando (P9.5):** Um programa protegido roda no Linux na placa

### 8.7. Passo 9.6: IOMMU

Diretório de dispositivos, primeiro estágio, filas de comando e de falha, e os mestres de DMA atrás dela.

- **Parâmetros:** `SOC_IOMMU`, `IOMMU_DDT_LEVELS`
- **Depende de:** F8
- **Repositórios:** Peripherals, Memory, Platform, Tools
- **Pronto quando (P9.6):** Um dispositivo só alcança o que as tabelas permitem, e a falha chega à fila

### 8.8. Passo 9.7: Contadores do supervisor

Filtro, delegação, registro de desvios e a extensão `PMU` da SBI. A `PMU` numera os contadores do hardware e os do firmware, que contam eventos como acessos desalinhados e interrupções entre harts, escolhe eventos gerais, de cache e brutos, filtra por modo, lê os valores e os copia para uma página de memória compartilhada. O firmware a oferece com `mcountinhibit` implementado.

- **Parâmetros:** `ISA_SMCNTRPMF`, `SMCDELEG`, `SMCTR`
- **Depende de:** P9.0
- **Repositórios:** Core, Tools
- **Pronto quando (P9.7):** O `perf` usa os contadores, tanto pela delegação quanto pela `PMU` da SBI

### 8.9. Passo 9.8: Hipervisor

Modos virtuais e tradução em dois estágios. O firmware passa a atender as funções `HFENCE` da extensão `RFNC`, por máquina virtual e por espaço de endereços.

- **Parâmetros:** `ISA_H`
- **Depende de:** F8
- **Repositórios:** Core, Tools
- **Pronto quando (P9.8):** Testes de hipervisor contra o Spike

### 8.10. Passo 9.9: Linux convidado

Um Linux sobre o outro, com KVM, o virtualizador do kernel.

- **Parâmetros:** `ISA_H`
- **Depende de:** P9.7 e P9.8
- **Repositórios:** Insper-RISC-V, Tests
- **Pronto quando (P9.9):** Na placa, o convidado chega a um shell

### 8.11. Passo 9.10: SBI para convidados (`STA` e `NACL`)<sup>[6](#nota-6)</sup>

Implementa as extensões obrigatórias `STA` e `NACL` da SBI. A `STA` informa ao convidado, numa memória compartilhada de 64 bytes com número de sequência conferido antes e depois da leitura, quantos nanossegundos o processador virtual esperou e se está suspenso. A `NACL` acelera um hipervisor que roda dentro de outro, juntando acessos a CSRs do `H`, `HFENCE` e `SRET` numa memória compartilhada para poupar *traps*.

- **Parâmetros:** `ISA_H`
- **Depende de:** P9.9
- **Repositórios:** Insper-RISC-V, Tests
- **Pronto quando (P9.10):** com dois convidados no mesmo hart o tempo roubado cresce na `STA`, e um hipervisor aninhado usa `NACL` com os testes da norma passando

### 8.12. Passo 9.11: Smaia e Ssaia

CSRs de interrupção da `AIA`.

- **Parâmetros:** `ISA_SMAIA`, `ISA_SSAIA`
- **Depende de:** F8
- **Repositórios:** Core, Common-Components, Tools
- **Pronto quando (P9.11):** Testes passam, e desligadas o núcleo é o de antes

### 8.13. Passo 9.12: APLIC

Controlador para interrupções por fio, no lugar do PLIC.

- **Parâmetros:** `INT_CONTROLLER = APLIC`
- **Depende de:** P9.11
- **Repositórios:** Peripherals, Platform, Tools
- **Pronto quando (P9.12):** O Linux dá boot na placa com o `APLIC`, e com `PLIC` o resultado é o anterior

### 8.14. Passo 9.13: IMSIC

Interrupções por mensagem, inclusive para o convidado.

- **Parâmetros:** `INT_CONTROLLER = APLIC_IMSIC`
- **Depende de:** P9.12 e P9.9
- **Repositórios:** Core, Peripherals, Platform, Tools
- **Pronto quando (P9.13):** O Linux e o convidado recebem interrupções por mensagem

### 8.15. Passo 9.14: IOMMU para máquinas virtuais

Segundo estágio e redirecionamento de `MSI`.

- **Parâmetros:** `IOMMU_STAGE2`
- **Depende de:** P9.6, P9.8 e P9.13
- **Repositórios:** Peripherals, Platform, Tools
- **Pronto quando (P9.14):** O Linux usa a IOMMU, e um dispositivo é entregue ao convidado

### 8.16. Passo 9.15: Suspensão e energia (`HSM` e `SUSP`)

Implementa a suspensão de um hart pela `HSM` (preservando ou perdendo o contexto conforme o tipo pedido) e a extensão obrigatória `SUSP` da SBI (suspensão do sistema inteiro para a memória, exigindo os outros harts parados).

- **Parâmetros:** nenhum novo
- **Depende de:** F8
- **Repositórios:** Platform, Tools, Insper-RISC-V
- **Pronto quando (P9.15):** o Linux suspende e volta nos dois casos (`HSM` e `SUSP`), com o contexto certo na retomada

### 8.17. Passo 9.16: Síntese e placa

Mede o custo.

- **Parâmetros:** meta de 100 MHz
- **Depende de:** P9.2, P9.5, P9.10, P9.14 e P9.15
- **Repositórios:** Insper-RISC-V
- **Pronto quando (P9.16):** Desligado, o resultado é o anterior

## 9. Fechamento da fase (portão F9)

A fase só termina quando o hardware e o software passam. A seguinte começa depois do F9. O Rust não tem opção estável de `Zicfilp` nem de `Zicfiss`, então o programa em Rust roda sem a proteção, e nenhum portão posterior a cobra.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | `lpad`, `sspush`, `sspopchk`, `Ssqosid`, contadores, hipervisor, `AIA` (`APLIC` e `IMSIC`), IOMMU e extensões `FWFT`, `SSE`, `STA`, `NACL` e `SUSP` da SBI | Placa, fluxo ASIC e `Certification` (ACT4 contra Sail, unitário e integrado) |
| C | Programa protegido que roda, um ataque simulado que é barrado e um Linux convidado | Placa, depurado no GDB |
| C++ | O mesmo programa | Placa, depurado no GDB |
| Rust | O mesmo programa | Placa, depurado no `rust-gdb` |

Os três programas dão o mesmo resultado e ficam versionados no repositório de testes, rodando no CI. As regras de cada linguagem estão em [TOOLCHAIN.md](TOOLCHAIN.md).

## 10. Infra

| O que falta | Opções | Recomendação |
| :--- | :--- | :--- |
| Compilador e bibliotecas com `Zicfilp` e `Zicfiss` | GCC ou LLVM em versão com suporte; glibc pelo Buildroot | A que o Buildroot trouxer, depois de conferir o suporte |
| Referência para a `AIA` | QEMU (modela `APLIC` e `IMSIC`); Spike, a conferir | QEMU |
| Testes da SBI para hipervisor | Testes de SBI do `kvm-unit-tests`; testes próprios | `kvm-unit-tests`, a conferir a cobertura |

## 11. Notas

1. <a id="nota-1"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, capítulo 34 (`Zicfilp` e `Zicfiss`).
2. <a id="nota-2"></a>[Manual RISC-V, volume II (privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-privileged.pdf), edição 20260120, seções 3.6 e 3.7 (PMA e PMP), seção 12.13 (`Ssqosid`) e capítulos 4 (`Smstateen`), 5 (`Smcsrind`), 6 (`Smepmp`), 8 (`Smrnmi`), 10 e 17 (`Smdbltrp` e `Ssdbltrp`) e 18 (mascaramento de ponteiro).
3. <a id="nota-3"></a>[Manual RISC-V, volume II (privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-privileged.pdf), edição 20260120, capítulos 7 (`Smcntrpmf`), 9 (`Smcdeleg`), 11 (`Smctr`), 13 (`Sstc`) e 15 (`H`).
4. <a id="nota-4"></a>[*RISC-V Advanced Interrupt Architecture* 1.0](https://docs.riscv.org/reference/aia/_attachments/riscv-interrupts.pdf), especificação à parte dos dois volumes. CSRs no capítulo 2, `IMSIC` no 3 e `APLIC` no 4.
5. <a id="nota-5"></a>[*RISC-V IOMMU Architecture Specification* 1.0.1](https://docs.riscv.org/reference/iommu/_attachments/riscv-iommu.pdf).
6. <a id="nota-6"></a>[*RISC-V Supervisor Binary Interface* 3.0](https://docs.riscv.org/reference/sbi/_attachments/riscv-sbi.pdf) (`FWFT`, `SSE`, `PMU`, `STA`, `NACL` e `SUSP`). Ver [REFERENCIAS.md](REFERENCIAS.md).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
