# Fase 13: criptografia, escalar e vetorial

## 1. Escalar<sup>[1](#nota-1)</sup>

As extensões de bits para criptografia (`Zbkb`, `Zbkc`, `Zbkx`) entram antes, no passo 9.7.

| Extensão | O que faz |
| :--- | :--- |
| `Zkne`, `Zknd` | Cifrar e decifrar AES |
| `Zknh` | Resumos SHA-2 |
| `Zksed`, `Zksh` | Cifra SM4 e resumo SM3 |
| `Zkr` | Fonte de entropia, lida pelo CSR `seed` |
| `Zkn`, `Zks`, `Zk` | Grupos que ligam os membros acima e as `Zbk*` |

A `Zkr` precisa de uma fonte física de ruído, o que em FPGA pede um circuito próprio e medição da qualidade. O `Zkt` já vem do passo 9.8.

## 2. Vetorial<sup>[2](#nota-2)</sup>

| Extensão | O que faz | Exige |
| :--- | :--- | :--- |
| `Zvkb`, `Zvbb` | Manipulação de bits em vetor | `Zve32x` |
| `Zvbc` | Multiplicação sem *carry* em vetor | `Zve64x` |
| `Zvkg` | Operação do modo GCM | `Zve32x` |
| `Zvkned` | AES | `Zve32x` |
| `Zvknha`, `Zvknhb` | SHA-2 | `Zve32x`; o `Zvknhb` exige `Zve64x` |
| `Zvksed`, `Zvksh` | SM4 e SM3 | `Zve32x` |
| `Zvkt` | Latência independente do dado | `Zve32x` |
| `Zvkn`, `Zvks` e variantes `c` e `g` | Grupos | o que os membros exigem |

Cada extensão tem a sua constante `ISA_`, e cada exigência é verificada no pacote de configuração e no Tools.

## 3. Passos e portões

O portão `PN.M` é o critério de pronto do passo N.M. Uma decisão citada por número é uma escolha que o usuário aprova antes do passo; a lista está em [FASES-E-PORTOES.md](FASES-E-PORTOES.md). O Spike é o simulador de referência da RISC-V, e o ACT4 é a suíte oficial de testes de arquitetura.

### 3.1. Passo 13.0: Escalar

AES, SHA-2, SM4 e SM3.

- **Parâmetros:** `ISA_ZKNE`, `ZKND`, `ZKNH`, `ZKSED`, `ZKSH`
- **Depende de:** F12
- **Repositórios:** Common-Components, Tools, Core
- **Pronto quando (P13.0):** Vetores de teste das normas

### 3.2. Passo 13.1: Entropia e grupos

Fonte de entropia e os grupos `Zk*`.

- **Parâmetros:** `ISA_ZKR`, `ZKN`, `ZKS`, `ZK`
- **Depende de:** P13.0
- **Repositórios:** Core, Tools
- **Pronto quando (P13.1):** Testes da fonte passam

### 3.3. Passo 13.2: Bits e carry-less em vetor

Base vetorial.

- **Parâmetros:** `ISA_ZVKB`, `ZVBB`, `ZVBC`
- **Depende de:** P13.0
- **Repositórios:** Core, Tools
- **Pronto quando (P13.2):** Testes contra o Spike

### 3.4. Passo 13.3: GCM, AES e SHA em vetor

Cifras e resumos.

- **Parâmetros:** `ISA_ZVKG`, `ZVKNED`, `ZVKNHA`, `ZVKNHB`
- **Depende de:** P13.2
- **Repositórios:** Core, Tools
- **Pronto quando (P13.3):** Vetores de teste

### 3.5. Passo 13.4: SM, grupos e latência fixa

Os restantes.

- **Parâmetros:** `ISA_ZVKSED`, `ZVKSH`, `ZVKN*`, `ZVKS*`, `ZVKT`
- **Depende de:** P13.3
- **Repositórios:** Core, Tools
- **Pronto quando (P13.4):** Testes, e tempo independente do dado

### 3.6. Passo 13.5: Síntese, placa e perfil

Mede o custo e confere a meta `RVA23` de [PERFIS.md](PERFIS.md).

- **Parâmetros:** meta de 100 MHz
- **Depende de:** P13.1 e P13.4
- **Repositórios:** Tools, Insper-RISC-V
- **Pronto quando (P13.5):** ALMs, blocos e Fmax registrados, e o `RVA23` é conferido pelo Tools e roda o seu software de referência, em simulação se a placa não comportar

## 4. Fechamento da fase (portão F13)

A fase só termina quando o hardware e o software passam. A seguinte começa depois do F13.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | Cada instrução escalar e vetorial de cifra e de resumo, e a fonte de entropia | Testes por instrução, testes de arquitetura, comparação com o Spike, simulação e placa |
| C | AES e SHA conferidos com os vetores das normas | Simulação e placa, depurado no GDB |
| C++ | O mesmo programa | Simulação e placa, depurado no GDB |
| Rust | O mesmo programa | Simulação e placa, depurado no `rust-gdb` |

Os três programas dão o mesmo resultado e ficam versionados no repositório de testes, rodando no CI. As regras de cada linguagem estão em [TOOLCHAIN.md](TOOLCHAIN.md).

## 5. Infra

| O que falta | Opções | Recomendação |
| :--- | :--- | :--- |
| Vetores de teste | Vetores do NIST e das normas SM; OpenSSL como referência | Vetores das normas no repositório |
| Suporte no compilador e no Spike | Versões atuais do GCC, LLVM e Spike | Conferir antes do passo 13.0 |

## 6. Notas

1. <a id="nota-1"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, capítulo 32 (criptografia escalar e fonte de entropia).
2. <a id="nota-2"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, capítulo 33 (criptografia vetorial).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
