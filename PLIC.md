# PLIC: controlador de interrupções da plataforma

## 1. Papel<sup>[1](#nota-1)</sup>

O PLIC junta as interrupções dos dispositivos e as entrega aos *contextos*. Um contexto é um modo de privilégio de um *hart*, uma thread de hardware da RISC-V com PC e registradores próprios. O *gateway* de cada fonte transforma o sinal do dispositivo num pedido ao núcleo do PLIC, e o contexto é avisado pelo bit de interrupção externa do seu modo (`meip` ou `seip`). As interrupções de temporizador e de software não passam por ele, vêm do CLINT.

```text
dispositivo -> gateway -> núcleo do PLIC (pendente, prioridade, habilitação, limiar) -> contexto (meip ou seip)
```

## 2. Parâmetros

| Parâmetro | Limite da norma | Significado |
| :--- | :--- | :--- |
| `PLIC_SOURCES` | 1 a 1023 | Fontes de interrupção; a fonte 0 não existe |
| `PLIC_CONTEXTS` | 1 a 15872 | Sai do número de harts e de modos que recebem interrupção |
| `PLIC_PRIORITY_BITS` | definido pela plataforma | Níveis de prioridade |
| `PLIC_GATEWAY` | por fonte | `LEVEL` (nível) ou `EDGE` (borda) |

## 3. Registradores

Todos têm 32 bits e são acessados com `LW` e `SW`. Deslocamentos a partir da base.

| Deslocamento | Registrador |
| :--- | :--- |
| `0x000000` | reservado |
| `0x000004` a `0x000FFC` | prioridade das fontes 1 a 1023 |
| `0x001000` a `0x00107C` | bits de pendência, 1 por fonte |
| $\text{0x002000} + \text{0x80} \times \text{contexto}$ | bits de habilitação do contexto |
| $\text{0x200000} + \text{0x1000} \times \text{contexto}$ | limiar de prioridade do contexto |
| $\text{0x200004} + \text{0x1000} \times \text{contexto}$ | *claim* e *complete* do contexto |

## 4. Comportamento

| Regra | Efeito |
| :--- | :--- |
| Prioridade 0 | A fonte nunca interrompe |
| Empate | Vence o menor identificador |
| Limiar | Mascara a notificação de prioridades menores ou iguais a ele, e não afeta o *claim* |
| Registradores `WARL` | Aceitam qualquer escrita e devolvem só valores legais, e o software descobre os bits que existem escrevendo e lendo |
| *Claim* | Devolve a fonte de maior prioridade e limpa o pendente; devolve 0 se não houver |
| *Complete* de fonte desabilitada | É ignorado |
| *Complete* | Libera o *gateway* para um novo pedido da mesma fonte |
| Vários contextos habilitados | Todos são avisados, e o primeiro que faz *claim* atende |
| Aninhamento | O PLIC não faz; quem preempta é o hart |
| *Gateway* de nível | Um pedido por vez; se a linha continua alta depois do *complete*, pede de novo |
| *Gateway* de borda | Um pedido por borda; bordas durante o atendimento são ignoradas ou contadas |

## 5. Um hart, vários harts e várias threads

| Caso | Contextos | O que o software faz |
| :--- | :--- | :--- |
| Um hart, só modo máquina | 1 | Trata no próprio programa |
| Um hart com supervisor | 2 | Cada modo tem a sua habilitação e o seu limiar |
| Várias threads de software num hart | os mesmos do hart | O sistema operacional escolhe qual thread trata; o limiar impede que uma interrupção menos urgente atrapalhe uma tarefa urgente |
| Vários harts | 1 ou 2 por hart | A habilitação define a afinidade de cada fonte |
| Várias threads de hardware num núcleo (SMT) | 1 ou 2 por thread | Cada thread de hardware é um hart para o software e para o PLIC |

Para o PLIC, uma thread de software não existe: ele só conhece contextos de hart.

## 6. O que existe hoje

| Item | Estado |
| :--- | :--- |
| Contextos | Um, de modo máquina, para um hart |
| *Gateway* | Só de nível |
| Arbitragem | Prioridade, limiar e desempate pelo menor identificador |
| Leiaute | Segue a especificação 1.0.0 |
| Desvio da norma | O limiar também filtra o *claim*, e a correção é do passo 4.4 |

## 7. Passos

| Passo | Entrega |
| :--- | :--- |
| 4.3 | Contexto de supervisor |
| 4.4 | PLIC completo num hart: todas as regras da seção 4, *gateway* de borda e até 1023 fontes |
| 10.1 | Contextos para N harts e afinidade |
| 10.4 | Threads de hardware, cada uma com os seus contextos |

A `AIA`, arquitetura de interrupções por mensagem da fase 11, é a alternativa mais nova, e o PLIC continua sendo o padrão.

## 8. Notas

1. <a id="nota-1"></a>[*RISC-V Platform-Level Interrupt Controller Specification* 1.0.0](https://docs.riscv.org/reference/plic/_attachments/riscv-plic.pdf).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
