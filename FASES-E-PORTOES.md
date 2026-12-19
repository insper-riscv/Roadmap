# Fases, portões, riscos e decisões

## 1. Ordem

| Fase | Assunto | Documento | Começa quando |
| :--- | :--- | :--- | :--- |
| 1 | Base, `RVI20U32`, `MC100-32`, `MC200-32` (`Zilsd`/`Zclsd` e `Ztso`), depuração e trace | [01-FASE1-MC200-DEPURACAO.md](01-FASE1-MC200-DEPURACAO.md) | Em andamento |
| 1.V | Validação nas placas (DE0-CV e DE2-115) | [01V-PLACAS.md](01V-PLACAS.md) | F1 |
| 2 | Atômicas (`A`) e privilégio (PMA, `S`, `Sv32`, PLIC) em RV32 | [02-ATOMICAS-E-PRIVILEGIO.md](02-ATOMICAS-E-PRIVILEGIO.md) | FV |
| 3 | Linux em RV32 | [03-LINUX-RV32.md](03-LINUX-RV32.md) | F2 |
| 4 | Barramento, caches, `RVWMO` e `Ztso` | [04-MEMORIA.md](04-MEMORIA.md) | F3 |
| ASIC | Fluxo ASIC, macros, layout e netlist (S.0 e S.1 após F1; S.2 a S.5 após F4) | [ASIC.md](ASIC.md) | F1 e F4 |
| 5 | RV64 IMAC | [05-RV64.md](05-RV64.md) | FS |
| 6 | `F`, `D`, `Q` e `Zfinx` | [06-FLOAT.md](06-FLOAT.md) | F5 |
| 7 | `Sv39`, Linux em RV64 e todos os perfis `RVA20`, `RVA22` e `RVB23` | [07-LINUX-RV64.md](07-LINUX-RV64.md) | F6 |
| 8 | Vários harts, L2, L3, coerência, `RVWMO` e `Ztso` | [08-VARIOS-HARTS.md](08-VARIOS-HARTS.md) | F7 |
| 9 | CFI, `Ssqosid`, hipervisor, SBI completa e `AIA` | [09-SEGURANCA-E-VIRTUALIZACAO.md](09-SEGURANCA-E-VIRTUALIZACAO.md) | F8 |
| 10 | Vetores (`V`) | [10-VETORIAL.md](10-VETORIAL.md) | F9 |
| 11 | Criptografia | [11-CRIPTO.md](11-CRIPTO.md) | F10 |
| 12 | TPU | [12-TPU.md](12-TPU.md) | F11 |
| Servidor | Plataforma de servidor (`SRV.0` a `SRV.14`) | [SERVIDOR.md](SERVIDOR.md) | F11 |

Cada fase fecha no portão `F` do seu número, a 1.V no portão `FV`, a etapa ASIC no portão `FS` e a plataforma de servidor no portão `FSRV`, descritos no fim de cada documento, que exigem o hardware e os programas em C, C++ e Rust, com as dispensas da seção 4. Cada passo N.M tem o portão `PN.M`, o seu critério de pronto. As fases e etapas principais são sequenciais. Dentro de cada documento, um passo só começa com os portões de que depende aprovados, e passos sem dependência entre si correm em paralelo.

## 2. Trilhas paralelas

| Trilha | Passos | Documento | Começa depois de |
| :--- | :--- | :--- | :--- |
| GPU | `G.N` | [TRILHA-GPU.md](TRILHA-GPU.md) | F4 |
| NPU | `NPU.N` | [NPU.md](NPU.md) | F4 |
| Periféricos | `PER.N` | [TRILHA-PERIFERICOS.md](TRILHA-PERIFERICOS.md) | F1 |
| Tolerância a falhas | `H.N` | [TOLERANCIA-A-FALHAS.md](TOLERANCIA-A-FALHAS.md) | F1 |

Uma trilha corre ao lado das fases e nenhuma fase depende dela. O portão do passo leva o mesmo identificador, como `PG.1` ou `PH.4`. A GPU, a NPU e os periféricos fecham nos portões `FG`, `FNPU` e `FPER`.

Não há metas opcionais fora do plano. O fluxo [ASIC](ASIC.md), a [plataforma de servidor](SERVIDOR.md) e todas as extensões previstas no roteiro (inclusive `Q`, `Zfinx`, `Ztso`, `Zilsd`, `Zclsd`, L3, `Ssqosid`, todas as extensões SBI e `TBDR`) são obrigatórias e têm portões definidos.

## 3. Regras de todo portão

- O CI de cada repositório tocado está verde.
- O que a fase não pretende mudar tem o mesmo resultado de antes: testes, provas e síntese.
- A pasta `docs/` de cada repositório tocado descreve a mudança, em `docs/pt-br` e `docs/en`. Sem isso o portão não fecha, mesmo que o código passe.
- A evidência (execução do CI, relatório de síntese ou registro da placa) fica anotada no PR.
- Cada extensão nova (`ISA_*`, `Z*` ou `S*`) em qualquer fase é certificada no `Certification` pelo ACT4 contra o Sail em modo unitário (perfil mínimo da extensão) e em modo integrado (perfil completo com todas as extensões da fase ligadas), além das provas contra o Spike ou formais quando o ACT4 não tem suíte para o bloco.
- Toda extensão e todo bloco novo de qualquer fase é compatível com ASIC (`riscv-tools asic check` verde no CI, sem primitivas de fabricante fora de `altera/`, reset em registradores de controle e variante parametrizável onde a FPGA usa DSP), conforme [ASIC.md](ASIC.md).
- Cada extensão nova é alcançada por C, C++ e Rust e depurável, na simulação na fase 1 e na placa da fase 1.V em diante, conforme [TOOLCHAIN.md](TOOLCHAIN.md).
- A largura do endereço é a que a plataforma escolhe. Nenhum módulo de RTL nem de software supõe 32 bits, e todos usam `addr_st` ou `ADDR_BITS` (passo 1.2).
- O portão F1 se prova em simulação, sem placa. A síntese continua nele, e a placa é cobrada no FV.
- O boot do Linux não cabe na simulação, então o portão que pede Linux se prova na placa.
- Provas formais rodam nas estações de trabalho.
- O usuário aprova o fim de cada fase.

Um perfil RISC-V é a lista do que um processador precisa ter para rodar o software compilado para ele. Alguns portões fecham também um perfil ou alvo de certificação: P1.8, P5.14, P7.18 e P11.5, conforme [PERFIS.md](PERFIS.md).

## 4. Rust e GDB em cada portão

O Rust é dispensado onde não existe alvo ou opção no canal `stable`.

| Portão | O que o Rust não prova | Motivo | Cobrado em |
| :--- | :--- | :--- | :--- |
| P5.0 a P5.6 | RV64 sem `A` e `C` | Não há alvo `riscv64i`, e o `riscv64im` é de nível 3 | F5, com `riscv64imac` |
| F3 | Programa sobre o Linux de 32 bits | O alvo `linux-gnu` estável exige `F` e `D` | F7, com `riscv64gc` |
| F6 | `D` em RV32 | Não há alvo *bare-metal* de RV32 com `D` | O próprio F6, em RV64 |
| F9 | A proteção de `Zicfilp` e `Zicfiss` | Não há opção estável no compilador | Nenhum portão marcado |
| FNPU | Programa sobre o Linux de 32 bits | O mesmo do F3 | PNPU.9, no Linux de 64 bits |

O GDB na placa só é pedido a partir da fase 1.V. Na fase 1 ele roda sobre o Spike no passo 1.3 e sobre o núcleo simulado nos passos 1.10 a 1.12 e no portão F1.

## 5. FreeRTOS

O porte do [FreeRTOS](https://github.com/insper-riscv/FreeRTOS) foi feito para `rv32im_zicsr` e roda na suíte do CI desde a fase 1. Ele muda junto do hardware que altera o que uma tarefa salva ou como é compilada.

| Passo | O que muda no porte |
| :--- | :--- |
| 1.5 | Compilação com `C` (mais `Zilsd` e `Zclsd`), camada POSIX (`pthread`, `libstdc++ --threads posix` e *wrapper* Rust `no_std`) e *wrapper* C11/C23 (`threads.h`) sobre `pthread`, sem `A` (usando `freertos_atomics.c`) |
| 2.0 | Revisão da camada POSIX (e `threads.h` sobre ela) e das bibliotecas multithread para atômicas nativas `A` (`LR`/`SC`/`AMO`), substituindo `freertos_atomics.c` |
| 5.6 | Registradores e endereços de 64 bits |
| 6.4 | Registradores de ponto flutuante na troca de contexto |
| 8.2 | Modo SMP (`configNUMBER_OF_CORES > 1`, com `A`) para escalonar tarefas e threads POSIX em vários harts |
| 10.6 | Estado vetorial na troca de contexto |

## 6. Ordem entre repositórios

1. Tools
2. Infra
3. Common-Components
4. Core, Memory, Peripherals, GPU, TPU e NPU
5. Insper-RISC-V, Platform e PlatformApp
6. Tests, Certification, FreeRTOS e Benchmarks

## 7. Recursos

| Placa | Lógica | Multiplicadores | Memória interna | Situação |
| :--- | :--- | :--- | :--- | :--- |
| DE0-CV | 18 480 ALMs | 66 blocos DSP (inferido) | 308 blocos M10K | O SoC atual usa cerca de 45 % dos ALMs e de 76 % a 94 % dos blocos |
| DE2-115 | 114 480 LEs | 266 de 18x18 (inferido) | 432 blocos M9K | Folga para RV64 e para um acelerador |

## 8. Riscos

| Risco | Onde | Resposta |
| :--- | :--- | :--- |
| Submódulos desalinhados acumulam mudanças da base sem certificação no topo | Fase 1 | Alinhar a cascata no passo 1.3 antes de abrir novos cartões |
| Módulo ou ferramenta que supõe 32 bits de endereço | Passo 1.2 | Suíte rodando em mais de uma largura |
| Busca de 2 bytes ou `B` derruba o Fmax | Passos 1.5, 1.6 e 1.25 | Medir síntese por extensão e levar operação lenta a um ciclo a mais |
| Tradução de endereços derruba o Fmax | Fases 2 e 7 | TLB em estágio próprio e medição a cada passo |
| Linux não cabe ou fica lento na DE0-CV | Fases 3 e 7 | Usar a DE2-115, com 128 MB |
| Matriz de larguras de dados e de endereço faz o CI crescer demais | Fase 4 | Poucas combinações representativas por PR |
| RV64 piora o Fmax, inclusive o do RV32 | Fase 5 | Medir a cada passo contra P5.0 |
| RV64 não cabe na DE0-CV | Fase 5 | Usar a DE2-115 como placa do RV64 |
| Escrita de 64 bits em duas metades num periférico | Fase 5 | Ordem de escrita definida e testada |
| Ponto flutuante de 64 bits não cabe junto do SoC na DE0-CV | Fase 6 | Medir no passo 6.1 e usar a DE2-115 |
| Unidade de ponto flutuante vira o caminho crítico | Fase 6 | Pipeline com estágios configuráveis e Fmax medido a cada passo |
| Teste de ordenação passa sem provar nada | Fase 8 | Dois harts ou mais e um caso que precisa falhar |
| Registradores vetoriais e de matriz não cabem na DE0-CV | Fases 10 e 12 | Medir antes e usar a DE2-115 |
| Especificações de matriz mudam depois de implementadas | Fase 12 | Versão fixada e codificação concentrada num lugar |
| Renderização não cabe ou não alcança a taxa de quadros | Trilha da GPU | `TBR` para poupar banda, resolução baixa e medição antes de cada passo |
| A NPU não alcança ganho com a banda da SDRAM | Trilha da NPU | Medir no passo NPU.3 antes das demais operações |
| Escopo grande demais | Todo o plano | Terminar uma fase antes de abrir a seguinte, e limitar as trilhas abertas |

## 9. Decisões em aberto

| # | Decisão | Recomendação | Trava |
| :--- | :--- | :--- | :--- |
| 1 | Onde moram GPU e TPU | Repositórios `insper-riscv/GPU` e `insper-riscv/TPU` | PG.1 e P12.1 |
| 2 | Tamanhos da primeira versão | `VLEN` 128, grade 4 x 4 e 4 lanes | PG.0, P10.0 e P12.0 |
| 3 | Ordem das extensões de matriz | `Zvvm`, `Zvt*`, `Ztt` | P12.0 |
| 4 | PDK para ASIC | `sky130`, o mais documentado | PS.0 |
| 5 | Onde moram a NPU e a grade compartilhada | NPU em `insper-riscv/NPU` e a grade em Common-Components | PNPU.0 e P12.1 |
| 6 | Formato de modelo de rede que a NPU lê primeiro | TensorFlow Lite em `int8` | PNPU.0 |

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
