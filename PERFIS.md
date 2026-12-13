# Perfis RISC-V como metas

## 1. O que é um perfil<sup>[1](#nota-1)</sup>

Um perfil é a lista do que um processador precisa ter para rodar o software compilado para ele. A sigla com `U` é a parte vista pelos programas, e com `S` a parte vista pelo sistema operacional. Estes perfis são outra coisa que os perfis de configuração do Core, como `rv32im`.

## 2. Metas

| Meta | Base | Fecha no portão | Por que ali |
| :--- | :--- | :--- | :--- |
| `RVI20U32` | RV32I | P1.13 | O núcleo já tem a base; é só conferir |
| `RVI20U64` | RV64I | P7.14 | Precisa do RV64 |
| `RVA20U64` e `RVA20S64` | RV64GC | P9.18 | Precisa de `M`, `A`, `C`, supervisor, `F` e `D` |
| `RVA22U64` e `RVA22S64` | RV64GC e mais | P9.18 | `B`, `Zkt`, `Zfhmin` e as operações de cache |
| `RVB23U64` e `RVB23S64` | RV64, sem vetor obrigatório | P9.18 | `Zfa`, `Zcb`, `Zcmop` e `Zawrs` |
| `RVA23U64` e `RVA23S64` | RV64 com vetor e hipervisor | P13.5 | `V` na fase 12, criptografia vetorial na 13 |

Os perfis `RVA` e `RVB` só existem em 64 bits. O núcleo em 32 bits tem como meta apenas o `RVI20U32`. Nenhum perfil `RVA` ou `RVB` depende do `Q`.

## 3. O que cada perfil obriga

Cada linha acrescenta ao perfil que ela cita.

| Perfil | Obrigatório |
| :--- | :--- |
| `RVI20U32`, `RVI20U64` | A base `I`, com `fence.tso`; nenhuma extensão |
| `RVA20U64` | `M`, `A`, `F`, `D`, `C`, `Zicsr`, `Zicntr`, `Ziccif`, `Ziccrse`, `Ziccamoa`, `Za128rs`, `Zicclsm` |
| `RVA22U64` | O `RVA20U64` com `Za64rs` e mais `Zihpm`, `Zihintpause`, `Zba`, `Zbb`, `Zbs`, `Zic64b`, `Zicbom`, `Zicbop`, `Zicboz`, `Zfhmin`, `Zkt` |
| `RVB23U64` | O `RVA22U64` sem o `Zfhmin` obrigatório e com `Zihintntl`, `Zicond`, `Zimop`, `Zcmop`, `Zcb`, `Zfa`, `Zawrs` |
| `RVA23U64` | O `RVB23U64` com `Zfhmin`, `V`, `Zvfhmin`, `Zvbb`, `Zvkt`, `Supm` |
| `RVA20S64` | Supervisor 1.11, `Svbare`, `Sv39`, `Svade`, `Ssccptr`, `Sstvecd`, `Sstvala` |
| `RVA22S64` | O `RVA20S64` em versão mais nova do supervisor, com `Zifencei`, `Sscounterenw`, `Svpbmt`, `Svinval` |
| `RVB23S64` | Supervisor 1.13, o `RVA22S64` e mais `Svnapot`, `Sstc`, `Sscofpmf`, `Ssu64xl` |
| `RVA23S64` | O `RVB23S64` e mais `Ssnpm`, `Ssstateen`, `H` e o grupo `Sha` (`Shcounterenw`, `Shvstvala`, `Shtvala`, `Shvstvecd`, `Shvsatpa`, `Shgatpa`) |

## 4. Nomes que só existem nos perfis

Não trazem instrução nova. São garantias sobre a memória ou sobre os CSRs.

| Nome | Garantia | Fase |
| :--- | :--- | :--- |
| `Ziccif` | Busca de instrução atômica na memória principal | 9 |
| `Ziccrse` | Um laço `LR`/`SC` na memória principal termina | 9 |
| `Ziccamoa` | A memória principal aceita todas as `AMO` | 9 |
| `Za64rs`, `Za128rs` | Tamanho máximo do bloco de reserva | 9 |
| `Zicclsm` | Acesso desalinhado funciona | já no núcleo |
| `Zic64b` | Blocos de cache de 64 bytes | 6 |
| `Ssccptr` | A tabela de páginas pode ficar na memória principal | 9 |
| `Sstvecd`, `Sstvala` | Regras de `stvec` e `stval` | 9 |
| `Sscounterenw`, `Ssu64xl` | Regras dos contadores e do modo usuário de 64 bits | 9 |
| `Supm`, `Ssnpm` | Mascaramento de ponteiro para os programas | 11 |
| `Sh*` do grupo `Sha` | Garantias do hipervisor | 11 |

## 5. Como se prova

A conferência nasce no passo 1.13.

1. O Tools recebe o nome do perfil e confere que a configuração liga tudo o que ele obriga. Falta um item, é erro, com o nome do que falta.
2. A mesma regra fica na elaboração, como nas demais dependências.
3. Os testes de arquitetura de cada item passam na configuração do perfil.
4. O software de referência do perfil roda: programas de usuário nas metas `U` e o Linux nas metas `S`.

Um perfil só é declarado atendido com todos esses itens. As placas do laboratório podem não comportar um `RVA23` completo, e nesse caso a prova é em simulação.

## 6. Plataforma de servidor

A [*RISC-V Server Platform*](https://docs.riscv.org/reference/server-platform/_attachments/riscv-server-platform.pdf) 1.0 define o que um servidor precisa ter além do processador: perfil `RVA23S64`, UEFI e ACPI, periféricos PCIe, TPM e raiz de confiança em hardware. Ela é uma meta opcional, descrita em [SERVIDOR.md](SERVIDOR.md). Alguns requisitos dela entram nas fases, porque custam pouco:

| Requisito | Passo |
| :--- | :--- |
| Mínimos de gatilhos de depuração | 2.2 |
| `Ssstrict`, codificação reservada gera instrução ilegal | 11.0 |
| UART compatível com a 16550 | 4.3 |
| SBI 3.0 com a extensão `DBTR` | 5.0 |

## 7. Notas

1. <a id="nota-1"></a>Documentos [*RISC-V Profiles* 1.0](https://docs.riscv.org/reference/rva20-rvi20-rva22/_attachments/RISC-V_Profiles.pdf) (`RVI20`, `RVA20`, `RVA22`), [*RVA23 Profile* 1.0](https://docs.riscv.org/reference/rva23/_attachments/rva23-profile.pdf) e [*RVB23 Profile* 1.0](https://docs.riscv.org/reference/rvb23/_attachments/rvb23-profile.pdf), com cópias em `Capstone/Docs/RISC-V`.

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
