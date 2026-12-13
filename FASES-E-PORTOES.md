# Fases, portões, riscos e decisões

## 1. Ordem

| Fase | Assunto | Documento | Começa quando |
| :--- | :--- | :--- | :--- |
| 1 | Nomes e modularidade | [01-RENOMEACAO.md](01-RENOMEACAO.md) | Os PRs do trace RVFI entraram |
| 2 | Depuração no chip e trace | [02-DEPURACAO.md](02-DEPURACAO.md) | F1 |
| 3 | `M`, `C` e `A` em RV32 | [03-ISA-RV32.md](03-ISA-RV32.md) | F2 |
| 4 | Privilégio e plataforma em RV32 | [04-PRIVILEGIO.md](04-PRIVILEGIO.md) | F3 |
| 5 | Linux em RV32 | [05-LINUX-RV32.md](05-LINUX-RV32.md) | F4 |
| 6 | Barramento e caches | [06-MEMORIA.md](06-MEMORIA.md) | F5 |
| 7 | RV64 IMAC | [07-RV64.md](07-RV64.md) | F6 |
| 8 | `F` e `D` | [08-FLOAT.md](08-FLOAT.md) | F7 |
| 9 | `Sv39`, Linux em RV64 e perfis | [09-LINUX-RV64.md](09-LINUX-RV64.md) | F8 |
| 10 | Vários harts | [10-VARIOS-HARTS.md](10-VARIOS-HARTS.md) | F9 |
| 11 | CFI, hipervisor e `AIA` | [11-SEGURANCA-E-VIRTUALIZACAO.md](11-SEGURANCA-E-VIRTUALIZACAO.md) | F10 |
| 12 | Vetores (`V`) | [12-VETORIAL.md](12-VETORIAL.md) | F11 |
| 13 | Criptografia | [13-CRIPTO.md](13-CRIPTO.md) | F12 |
| 14 | TPU | [14-TPU.md](14-TPU.md) | F13 |

Cada fase fecha no portão `F` do seu número, descrito no fim do documento, que exige o hardware e os programas em C, C++ e Rust, com as dispensas da seção 4. Cada passo N.M tem o portão `PN.M`, o seu critério de pronto. As fases são sequenciais. Dentro de uma fase, um passo só começa com os portões de que depende aprovados, e passos sem dependência entre si correm em paralelo.

## 2. Trilhas paralelas e metas opcionais

| Trilha | Passos | Documento | Começa depois de |
| :--- | :--- | :--- | :--- |
| GPU | `G.N` | [TRILHA-GPU.md](TRILHA-GPU.md) | F6 |
| NPU | `NPU.N` | [NPU.md](NPU.md) | F6 |
| Periféricos | `PER.N` | [TRILHA-PERIFERICOS.md](TRILHA-PERIFERICOS.md) | F1 |
| Tolerância a falhas | `H.N` | [TOLERANCIA-A-FALHAS.md](TOLERANCIA-A-FALHAS.md) | F1 |
| ASIC | `S.N` | [ASIC.md](ASIC.md) | F1 |

Uma trilha corre ao lado das fases e nenhuma fase depende dela. O portão do passo leva o mesmo identificador, como `PG.1` ou `PH.4`. A GPU, a NPU e o ASIC fecham nos portões `FG`, `FNPU` e `FS`.

As [metas opcionais](METAS-OPCIONAIS.md), passos `O.N`, e a [plataforma de servidor](SERVIDOR.md), passos `SRV.N`, não entram em portão nenhum e não bloqueiam nada. A renderização `TBDR`, do passo G.9, também é opcional.

## 3. Regras de todo portão

- O CI de cada repositório tocado está verde.
- O que a fase não pretende mudar tem o mesmo resultado de antes: testes, provas e síntese.
- A pasta `docs/` de cada repositório tocado descreve a mudança, em `docs/pt-br` e `docs/en`. Sem isso o portão não fecha, mesmo que o código passe.
- A evidência (execução do CI, relatório de síntese ou registro da placa) fica anotada no PR.
- Cada extensão nova é alcançada por C, C++ e Rust e, a partir da fase 2, depurável na placa, conforme [TOOLCHAIN.md](TOOLCHAIN.md).
- A largura do endereço é a que a plataforma escolhe. Nenhum módulo de RTL nem de software supõe 32 bits, e todos usam `addr_st` ou `ADDR_BITS` (passo 1.14).
- O boot do Linux não cabe na simulação, então o portão que pede Linux se prova na placa.
- Provas formais rodam nas estações de trabalho.
- O usuário aprova o fim de cada fase.

Um perfil RISC-V é a lista do que um processador precisa ter para rodar o software compilado para ele. Alguns portões fecham também um perfil: P1.13, P7.14, P9.18 e P13.5, conforme [PERFIS.md](PERFIS.md).

## 4. Rust e GDB em cada portão

O Rust é dispensado onde não existe alvo ou opção no canal `stable`.

| Portão | O que o Rust não prova | Motivo | Cobrado em |
| :--- | :--- | :--- | :--- |
| P7.0 a P7.6 | RV64 sem `A` e `C` | Não há alvo `riscv64i`, e o `riscv64im` é de nível 3 | F7, com `riscv64imac` |
| F5 | Programa sobre o Linux de 32 bits | O alvo `linux-gnu` estável exige `F` e `D` | F9, com `riscv64gc` |
| F8 | `D` em RV32 | Não há alvo *bare-metal* de RV32 com `D` | O próprio F8, em RV64 |
| F11 | A proteção de `Zicfilp` e `Zicfiss` | Não há opção estável no compilador | Nenhum portão marcado |
| FNPU | Programa sobre o Linux de 32 bits | O mesmo do F5 | PNPU.9, no Linux de 64 bits |

O GDB na placa só é pedido a partir da fase 2, que entrega a depuração. No portão F1 ele roda sobre o Spike, o simulador de referência da RISC-V.

## 5. FreeRTOS

O porte do [FreeRTOS](https://github.com/insper-riscv/FreeRTOS) foi feito para `rv32im_zicsr`. Ele entra na suíte no passo 1.13 e muda junto do hardware que altera o que uma tarefa salva ou como é compilada.

| Passo | O que muda no porte |
| :--- | :--- |
| 3.4 | Compilação com `C` |
| 7.6 | Registradores e endereços de 64 bits |
| 8.2 | Registradores de ponto flutuante na troca de contexto |
| 12.6 | Estado vetorial na troca de contexto |

## 6. Ordem entre repositórios

1. Tools
2. Infra
3. Common-Components
4. Core, Memory, Peripherals, GPU, TPU e NPU
5. Insper-RISC-V, Platform e PlatformApp
6. Tests, Certification e FreeRTOS

## 7. Recursos

| Placa | Lógica | Multiplicadores | Memória interna | Situação |
| :--- | :--- | :--- | :--- | :--- |
| DE0-CV | 18 480 ALMs | 66 blocos DSP (inferido) | 308 blocos M10K | O SoC atual usa cerca de 45 % dos ALMs e de 76 % a 94 % dos blocos |
| DE2-115 | 114 480 LEs | 266 de 18x18 (inferido) | 432 blocos M9K | Folga para RV64 e para um acelerador |

## 8. Riscos

| Risco | Onde | Resposta |
| :--- | :--- | :--- |
| Renomeação quebra repositório que ainda usa o nome antigo | Fase 1 | Apelidos até o fim e Tools primeiro |
| Conflito com trabalho aberto em muitos arquivos | Fase 1 | Fazer sem PRs grandes abertos |
| Módulo ou ferramenta que supõe 32 bits de endereço | Passo 1.14 | Suíte rodando em mais de uma largura |
| Busca de 2 bytes derruba o Fmax | Fase 3 | Medir no passo 3.2 |
| Tradução de endereços derruba o Fmax | Fases 4 e 9 | TLB em estágio próprio e medição a cada passo |
| Linux não cabe ou fica lento na DE0-CV | Fases 5 e 9 | Usar a DE2-115, com 128 MB |
| Matriz de larguras de dados e de endereço faz o CI crescer demais | Fase 6 | Poucas combinações representativas por PR |
| RV64 piora o Fmax, inclusive o do RV32 | Fase 7 | Medir a cada passo contra P7.0 |
| RV64 não cabe na DE0-CV | Fase 7 | Usar a DE2-115 como placa do RV64 |
| Escrita de 64 bits em duas metades num periférico | Fase 7 | Ordem de escrita definida e testada |
| Ponto flutuante de 64 bits não cabe junto do SoC na DE0-CV | Fase 8 | Medir no passo 8.1 e usar a DE2-115 |
| Unidade de ponto flutuante vira o caminho crítico | Fase 8 | Pipeline com estágios configuráveis e Fmax medido a cada passo |
| Operações de `B` engordam a ULA no caminho crítico | Fase 9 | Medir por extensão e levar a operação lenta a um ciclo a mais |
| Teste de ordenação passa sem provar nada | Fase 10 | Dois harts ou mais e um caso que precisa falhar |
| Registradores vetoriais e de matriz não cabem na DE0-CV | Fases 12 e 14 | Medir antes e usar a DE2-115 |
| Especificações de matriz mudam depois de implementadas | Fase 14 | Versão fixada e codificação concentrada num lugar |
| Renderização não cabe ou não alcança a taxa de quadros | Trilha da GPU | `TBR` para poupar banda, resolução baixa e medição antes de cada passo |
| A NPU não alcança ganho com a banda da SDRAM | Trilha da NPU | Medir no passo NPU.3 antes das demais operações |
| Escopo grande demais | Todo o plano | Terminar uma fase antes de abrir a seguinte, e limitar as trilhas abertas |

## 9. Decisões em aberto

| # | Decisão | Recomendação | Trava |
| :--- | :--- | :--- | :--- |
| 2 | Largura de dados do primeiro RV64 | `MEM_DATA_BITS` de 32 | P7.0 |
| 4 | Nomes dos parâmetros do M | `MUL_IMPL`, `MUL_RADIX`, `MUL_STAGES`, `DIV_IMPL`, `DIV_RADIX` | P3.0 |
| 5 | Tipo do núcleo escolhido na elaboração | Sim | PG.0 |
| 6 | Onde moram GPU e TPU | Repositórios `insper-riscv/GPU` e `insper-riscv/TPU` | PG.1 e P14.1 |
| 7 | Tamanhos da primeira versão | `VLEN` 128, grade 4 x 4 e 4 lanes | PG.0, P12.0 e P14.0 |
| 8 | Unidade de ponto flutuante própria ou pronta | Própria, em VHDL, conferida contra o SoftFloat | P8.0 |
| 9 | Implementar especificações em rascunho | Sim, com versão fixada | P14.0 |
| 10 | Ordem das extensões de matriz | `Zvvm`, `Zvt*`, `Ztt` | P14.0 |
| 13 | PDK para ASIC | `sky130`, o mais documentado | PS.0 |
| 14 | Onde moram a NPU e a grade compartilhada | NPU em `insper-riscv/NPU` e a grade em Common-Components | PNPU.0 e P14.1 |
| 15 | Formato de modelo de rede que a NPU lê primeiro | TensorFlow Lite em `int8` | PNPU.0 |
| 16 | Valor de `ADDR_BITS` quando o `platform.yaml` não o declara | Derivar do mapa e do perfil; até a aprovação vale 32 | nenhum passo |

## 10. Decisões aprovadas

O usuário aprovou estas decisões em 2026-12-13.

| # | Decisão |
| :--- | :--- |
| 1 | Os nomes novos são os da tabela do documento [01-RENOMEACAO.md](01-RENOMEACAO.md) |
| 3 | O `M` de 64 bits entra na mesma fase do RV64I, depois dele |
| 11 | O primeiro Linux é o de RV32 com `Sv32`, e o de RV64 com `Sv39` vem depois |
| 12 | O Linux de 32 bits vem antes do ponto flutuante e do vetor |
| 17 | A ordem é a da seção 1, com as trilhas da seção 2 em paralelo |
| 18 | O Rust é dispensado onde não há alvo estável, com o portão que o cobra registrado |
| 19 | A NPU é um periférico (`SOC_NPU`), e não um tipo de núcleo |
| 20 | A plataforma escolhe a largura do endereço, sem mínimo fixo; o teto é `XLEN` sem MMU e o do modo de tradução com MMU |

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
