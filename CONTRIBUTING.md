# Guia de Contribuição

🌐 [Português](CONTRIBUTING.md) · [English](CONTRIBUTING.en.md)

Este documento define as regras para qualquer contribuição ao repositório `Roadmap`. Todo o conteúdo é Markdown e segue o [guia de Markdown da organização](https://github.com/insper-riscv/.github/blob/main/contributing/pt-br/markdown.md).

## 1. Estrutura

| Arquivo | Conteúdo |
| :--- | :--- |
| `NN-ASSUNTO.md`, `ASIC.md`, `SERVIDOR.md` | Fases e etapas da linha principal; nos documentos numerados, o número do arquivo é o número da fase |
| `TRILHA-GPU.md`, `TRILHA-PERIFERICOS.md`, `NPU.md`, `TOLERANCIA-A-FALHAS.md` | Trilhas paralelas, sem número de fase |
| `FASES-E-PORTOES.md` | Ordem, regras dos portões, recursos, riscos e decisões |
| `IMPLEMENTACAO.md` | Cartões e regras para o orquestrador |
| `ESTADO.md` | Andamento de cada cartão |
| Demais arquivos | Assuntos que atravessam fases |

`README`, `CONTRIBUTING` e `AUTHORS` existem em português e em inglês, com o mesmo número de seções, tabelas e blocos de código. Os demais documentos são escritos em português.

## 2. Regras do Roteiro

| Regra | Especificação |
| :--- | :--- |
| Passos | Cada passo declara o que faz, os parâmetros, de que depende, os repositórios e o critério de pronto |
| Portões | O passo `N.M` fecha no portão `PN.M`, e a fase `N` no portão `FN`, que exige o hardware e os programas em C, C++ e Rust, salvo a dispensa de Rust registrada em `FASES-E-PORTOES.md` |
| Cartões | Todo passo tem um cartão em `IMPLEMENTACAO.md`, e todo portão citado tem um cartão |
| Ordem | Uma fase depende só de fases ou etapas anteriores da linha principal, nunca de uma trilha paralela |
| Renumeração | Ao mover ou inserir uma fase, o nome do arquivo, os passos, os portões e as referências mudam juntos |
| Dependências | Parâmetro que depende de outro é descrito junto da sua verificação |
| Fontes | Valor de norma cita o documento e a seção em nota no fim do arquivo |
| Decisões | Recomendação não é aprovação; a decisão aprovada é escrita no próprio plano e sai da lista antes de o passo começar |

## 3. Verificação

```bash
riscv-tools --root . check-guides --lang markdown   # Regras de Markdown
riscv-tools --root . check-tree --kind infra        # Arquivos obrigatórios
```

## 4. Pull Requests

Todo pull request aponta para a `main` e passa nas verificações da seção 3.

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
