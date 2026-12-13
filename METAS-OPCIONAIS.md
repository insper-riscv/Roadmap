# Metas opcionais

## 1. O que são

São recursos que ficam no plano sem entrar em portão nenhum. Nenhuma fase e nenhuma trilha espera por eles. Cada passo tem o seu portão `PO.N`, com as mesmas regras de CI, documentação e linguagens dos demais.

| Meta | Onde está |
| :--- | :--- |
| `Q`, `Zfinx`, `Ztso`, `Zcmp`, `Zcmt`, `Zilsd`, L3 e `Ssqosid` | Este documento |
| Renderização `TBDR` | Passo G.9 da [trilha da GPU](TRILHA-GPU.md) |
| Plataforma de servidor | [SERVIDOR.md](SERVIDOR.md) |

## 2. Ponto flutuante

As exigências de cada extensão estão em [08-FLOAT.md](08-FLOAT.md). A precisão quádrupla pede mantissas de 113 bits e registradores de 128, e o mais provável é que não caiba na DE0-CV. O GCC atual recusa `rv32imafdq`, e nenhum perfil `RVA` ou `RVB` depende do `Q`.

Com `Zdinx` em RV32, um valor de 64 bits ocupa um par de registradores que começa em número par.

## 3. Ordem total de stores (`Ztso`)

O `Ztso` é uma extensão que troca o modelo por um mais forte, parecido com o do x86. A única reordenação que sobra é a de um load que passa à frente de um store anterior para outro endereço.

| Acesso | No `Ztso` |
| :--- | :--- |
| Todo load | Vale como `acquire` |
| Todo store | Vale como `release` |
| Atômica `AMO` | Vale como `acquire` e `release` |

Um programa escrito para o RVWMO roda igual num hart com `Ztso`. O contrário não vale: um programa compilado contando com o `Ztso` pode falhar sem ele, por isso o compilador marca o binário.

| Constante | Significado | Padrão |
| :--- | :--- | :--- |
| `ISA_ZTSO` | O hardware garante a ordem total de stores | `false` |

O custo está no hardware que reordena. Com um buffer de escrita, os stores saem em ordem. Com várias transações no AXI4, os loads terminam na ordem do programa e um store só sai depois dos acessos anteriores. O ganho é portar código de x86 com menos esforço.

## 4. Comprimidas e pares de RV32

O que cada extensão faz e exige está em [03-ISA-RV32.md](03-ISA-RV32.md).

## 5. L3 e qualidade de serviço

A L3 fica abaixo da L2, e os parâmetros dos dois níveis estão em [10-VARIOS-HARTS.md](10-VARIOS-HARTS.md). A `Ssqosid` é exigida pelos controladores de qualidade de serviço da plataforma de servidor.

## 6. Passos e portões

O portão `PO.N` é o critério de pronto do passo O.N. Uma decisão citada por número é uma escolha que o usuário aprova antes do passo; a lista está em [FASES-E-PORTOES.md](FASES-E-PORTOES.md). O Spike é o simulador de referência da RISC-V, e o ACT4 é a suíte oficial de testes de arquitetura.

### 6.1. Passo O.0: Q

Precisão quádrupla.

- **Parâmetros:** `ISA_Q`
- **Depende de:** P9.16
- **Repositórios:** Core, Memory, Tools
- **Pronto quando (PO.0):** Testes de `Q`, com `asm` embutido enquanto o compilador não aceitar o `Q`

### 6.2. Passo O.1: Zfinx e família

Float nos registradores inteiros.

- **Parâmetros:** `ISA_ZFINX`, `ZDINX`, `ZHINXMIN`, `ZHINX`; sem `F`
- **Depende de:** P9.16
- **Repositórios:** Core, Tools
- **Pronto quando (PO.1):** Os mesmos casos passam

### 6.3. Passo O.2: Ztso

A ordem total de stores, um modelo mais forte que o RVWMO.

- **Parâmetros:** `ISA_ZTSO`
- **Depende de:** P10.3
- **Repositórios:** Core, Memory, Tools
- **Pronto quando (PO.2):** Testes *litmus* com mais de um hart não mostram resultado que o `Ztso` proíbe

### 6.4. Passo O.3: Zcmp, Zcmt e Zce

`push`, `pop`, salto por tabela e o grupo.

- **Parâmetros:** `ISA_ZCMP`, `ISA_ZCMT`, `ISA_ZCE`; sem `Zcd`
- **Depende de:** P9.9
- **Repositórios:** Core, Tools
- **Pronto quando (PO.3):** Testes passam, inclusive interrupção no meio de um `push`

### 6.5. Passo O.4: Zilsd e Zclsd

Pares de load e store em RV32.

- **Parâmetros:** `ISA_ZILSD`, `ISA_ZCLSD`; o `Zclsd` não convive com o `Zcf`, e o `Zilsd` sozinho convive
- **Depende de:** P3.4
- **Repositórios:** Core, Tools
- **Pronto quando (PO.4):** Testes de par e combinações recusadas

### 6.6. Passo O.5: L3

Terceiro nível.

- **Parâmetros:** `MEM_L3`, `MEM_L3_BITS`
- **Depende de:** P10.3
- **Repositórios:** Memory, Platform, Tools
- **Pronto quando (PO.5):** Desligada, o resultado é o anterior

### 6.7. Passo O.6: Ssqosid

Identifica quem usa a cache: o CSR `srmcfg` leva `RCID` e `MCID` em cada pedido, e com `Smstateen` o bit 55 de `mstateen0` controla o acesso a ele. Os controladores que usam esses números são os do passo SRV.4.

- **Parâmetros:** `ISA_SSQOSID`
- **Depende de:** P10.3 e P11.0
- **Repositórios:** Core, Memory, Tools
- **Pronto quando (PO.6):** Os identificadores chegam à L2, e à L3 quando houver

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
