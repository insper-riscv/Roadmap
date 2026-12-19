# Perfis RISC-V como metas

## 1. O que é um perfil<sup>[1](#nota-1)</sup>

Um perfil é a lista do que um processador precisa ter para rodar o software compilado para ele. A sigla com `U` é a parte vista pelos programas, e com `S` a parte vista pelo sistema operacional. Estes perfis são outra coisa que os perfis de configuração do Core, como `rv32im`.

## 2. Metas

| Meta | Base | Fecha no portão | Por que ali |
| :--- | :--- | :--- | :--- |
| `RVI20U32` (com opcionais fora de `A`, `F` e `D`) | RV32I | P1.8 | Base `I` com `M`, `C` (`Zca`), `Zifencei`, `Zicntr`, `Zihpm` e `Zicclsm` já no núcleo |
| `MC100-32` | RV32I | P1.8 | Pré-requisito de microcontrolador do `MC200-32`, com modo máquina e PMP |
| `MC200-32` | RV32I | P1.8 | Microcontrolador intermediário com `M`, `B`, `Zce`, `U`, `Smpmp`, `Zicntr` e `Zihpm` |
| `RVI20U64` | RV64I | P5.14 | Precisa do RV64 |
| `RVA20U64` e `RVA20S64` | RV64GC | P7.18 | Precisa de `M`, `A`, `C`, supervisor, `F` e `D` |
| `RVA22U64` e `RVA22S64` | RV64GC e mais | P7.18 | `B`, `Zkt`, `Zfhmin` e as operações de cache |
| `RVB23U64` e `RVB23S64` | RV64, sem vetor obrigatório | P7.18 | `Zfa`, `Zcb`, `Zcmop` e `Zawrs` |
| `RVA23U64` e `RVA23S64` | RV64 com vetor e hipervisor | P11.5 | `V` na fase 10, criptografia vetorial na 11 |

Os perfis `RVA` e `RVB` só existem em 64 bits. Em 32 bits, o plano tem como metas `RVI20U32` (com os opcionais fora de `A`, `F` e `D`), `MC100-32` e `MC200-32`. Nenhum perfil `RVA` ou `RVB` depende do `Q`.

## 3. O que cada perfil obriga

Cada linha acrescenta ao perfil que ela cita.

| Perfil | Obrigatório |
| :--- | :--- |
| `RVI20U32` (alvo da fase 1) | Base `I` (com `fence.tso`) mais todos os opcionais exceto `A`, `F` e `D`: `M`, `C` (`Zca`), `Zifencei`, `Zicntr`, `Zihpm`, `Zicclsm` |
| `MC100-32` | `I`, `C` (`Zca`), `Zicsr`, `Sm` (v1.11+), `M`, `Zicntr`, `Zifencei`, `Zicclsm`, `Zihpm`, `Smpmp` (16 entradas) |
| `MC200-32` | `MC100-32` com `B` (`Zba`, `Zbb`, `Zbs`), `Zce` (`Zca`, `Zcb`, `Zcmp`, `Zcmt`), `U` e `Smpmp` (16 ou 64 entradas); `CLIC` fica fora enquanto não for ratificado |
| `RVI20U64` | A base `I`, com `fence.tso`; nenhuma extensão |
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
| `Ziccif` | Busca de instrução atômica na memória principal | 7 |
| `Ziccrse` | Um laço `LR`/`SC` na memória principal termina | 7 |
| `Ziccamoa` | A memória principal aceita todas as `AMO` | 7 |
| `Za64rs`, `Za128rs` | Tamanho máximo do bloco de reserva | 7 |
| `Zicclsm` | Acesso desalinhado de load e store na memória principal funciona sem exceção | já no núcleo (fase 1) |
| `Zic64b` | Blocos de cache de 64 bytes | 4 |
| `Ssccptr` | A tabela de páginas pode ficar na memória principal | 7 |
| `Sstvecd`, `Sstvala` | Regras de `stvec` e `stval` | 7 |
| `Sscounterenw`, `Ssu64xl` | Regras dos contadores e do modo usuário de 64 bits | 7 |
| `Supm`, `Ssnpm` | Mascaramento de ponteiro para os programas | 9 |
| `Sh*` do grupo `Sha` | Garantias do hipervisor | 9 |

## 5. Como se prova

A conferência nasce no passo 1.8.

1. O Tools recebe o nome do perfil e confere que a configuração liga tudo o que ele obriga. Falta um item, é erro, com o nome do que falta.
2. A mesma regra fica na elaboração, como nas demais dependências.
3. No `Certification` (ACT4 validado contra o Sail, o modelo formal de referência da RISC-V International), a regra vale em **todas as fases**: toda extensão `ISA_*`/`Z*`/`S*` nova com pasta no ACT4 roda em seu perfil mínimo (teste unitário da extensão, nas bases aplicáveis) e no perfil completo integrado da fase com todas as extensões ligadas juntas, além da certificação formal de todos os perfis-alvo da fase (`RVI20U32` com `ISA_ZTSO = true`, `MC100-32` com `ISA_ZTSO = true` e `MC200-32` com `ISA_ZTSO = true` no passo 1.8; `RVI20U64` no passo 5.14; todos os perfis `RVA20U64`, `RVA20S64`, `RVA22U64`, `RVA22S64`, `RVB23U64` e `RVB23S64` no passo 7.18; e `RVA23U64` e `RVA23S64` no passo 11.5). Extensões sem pasta no ACT4 são validadas contra o Sail (onde suportado), por testes dirigidos, Spike e provas formais.
4. O software de referência do perfil roda: programas de usuário nas metas `U` e o Linux nas metas `S`.

Um perfil só é declarado atendido com todos esses itens. As placas do laboratório podem não comportar um `RVA23` completo, e nesse caso a prova é em simulação.

## 6. Plataforma de servidor

A [*RISC-V Server Platform*](https://docs.riscv.org/reference/server-platform/_attachments/riscv-server-platform.pdf) 1.0 define o que um servidor precisa ter além do processador: perfil `RVA23S64`, UEFI e ACPI, periféricos PCIe, TPM e raiz de confiança em hardware. Ela integra a linha principal em [SERVIDOR.md](SERVIDOR.md). Alguns requisitos dela entram antes, porque custam pouco:

| Requisito | Passo |
| :--- | :--- |
| Mínimos de gatilhos de depuração | 1.11 |
| `Ssstrict`, codificação reservada gera instrução ilegal | 9.0 |
| UART compatível com a 16550 | 2.4 |
| SBI 3.0 com a extensão `DBTR` | 3.0 |

## 7. Notas

1. <a id="nota-1"></a>Documentos [*RISC-V Profiles* 1.0](https://docs.riscv.org/reference/rva20-rvi20-rva22/_attachments/RISC-V_Profiles.pdf) (`RVI20`, `RVA20`, `RVA22`), [*RVA23 Profile* 1.0](https://docs.riscv.org/reference/rva23/_attachments/rva23-profile.pdf) e [*RVB23 Profile* 1.0](https://docs.riscv.org/reference/rvb23/_attachments/rvb23-profile.pdf). Ver [REFERENCIAS.md](REFERENCIAS.md).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
