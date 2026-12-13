# Estado

| Cartão | Situação | Agente e pasta | PRs | Evidência | Trava |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1.1 | nomes aprovados em 2026-12-13; trace em revisão | `Agentes/trace-rvfi` (terminou) | Core#129, Core#130 | checks verdes, menos os formais | workstations offline (formal na fila) e merge do usuário (trava o 1.4a) |
| 1.2 | aprovado na conferência | `Agentes/renomeacao-tools`, `conferencia-1.2` | Tools#183 (d22109f) | CI verde; 2171 testes; geração igual | aprovação e merge do usuário |
| 1.3 | aprovado na conferência, em rascunho | `Agentes/renomeacao-common` | Common-Components#49 | 11 checks; P1.3 conferido | merge do P1.2 |
| regeneração do P1.2 | três rascunhos abertos | `Agentes/renomeacao-regen` | Insper-RISC-V#204, Certification#37, Tests#74 | diff só em `HAS_ZMMUL` | merge do Tools#183 e imagem nova; `main` de Tests e Certification já falha por outros motivos |
| 1.4 a 1.12 | a fazer | | | cuidados na seção 8.13 do 01-RENOMEACAO | P1.3; Core#129 e #130 para o 1.4a |

O cartão 1.2 corre em paralelo com o trace porque não toca o Core.

| Fora do plano | Situação | Agente | PRs |
| :--- | :--- | :--- | :--- |
| Falhas de CI já existentes em Tests e Certification (pedido em 2026-12-13) | em andamento | `Agentes/ci-tests-cert` | |

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
