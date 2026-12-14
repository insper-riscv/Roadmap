# Contribution Guide

🌐 [Português](CONTRIBUTING.md) · [English](CONTRIBUTING.en.md)

This document defines the rules for any contribution to the `Roadmap` repository. All content is Markdown and follows the [organization Markdown guide](https://github.com/insper-riscv/.github/blob/main/contributing/en/markdown.md).

## 1. Structure

| File | Content |
| :--- | :--- |
| `NN-SUBJECT.md` | One phase; the file number is the phase number |
| `TRILHA-GPU.md`, `TRILHA-PERIFERICOS.md`, `NPU.md`, `ASIC.md`, `TOLERANCIA-A-FALHAS.md` | Parallel tracks, with no phase number |
| `METAS-OPCIONAIS.md`, `SERVIDOR.md` | Goals outside the gates |
| `FASES-E-PORTOES.md` | Order, gate rules, resources, risks and decisions |
| `IMPLEMENTACAO.md` | Cards and rules for the orchestrator |
| `ESTADO.md` | Progress of each card |
| Other files | Subjects that span phases |

`README`, `CONTRIBUTING` and `AUTHORS` exist in Portuguese and in English, with the same number of sections, tables and code blocks. The other documents are written in Portuguese.

## 2. Roadmap Rules

| Rule | Specification |
| :--- | :--- |
| Steps | Each step states what it does, the parameters, what it depends on, the repositories and the acceptance criterion |
| Gates | Step `N.M` closes at gate `PN.M`, and phase `N` at gate `FN`, which requires the hardware and the programs in C, C++ and Rust, except for the Rust waiver recorded in `FASES-E-PORTOES.md` |
| Cards | Every step has a card in `IMPLEMENTACAO.md`, and every cited gate has a card |
| Order | A phase depends only on earlier phases, never on a track or an optional goal |
| Renumbering | When a phase is moved or inserted, the file name, steps, gates and references change together |
| Dependencies | A parameter that depends on another is described with its check |
| Sources | A value taken from a standard cites the document and section in a note at the end of the file |
| Decisions | A recommendation is not an approval; the approved decision is written into the plan and leaves the list before the step starts |

## 3. Checks

```bash
riscv-tools --root . check-guides --lang markdown   # Markdown rules
riscv-tools --root . check-tree --kind infra        # Required files
```

## 4. Pull Requests

Every pull request targets `main` and passes the checks of section 3.

---

Copyright 2026 Insper. Licensed under the [Apache License, Version 2.0](LICENSE).
