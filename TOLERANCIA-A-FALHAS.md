# Tolerância a falhas para aviação e espaço

## 1. Objetivo

Permitir que o núcleo, em ASIC, opere em satélites e aviões, onde a radiação altera bits e pode danificar o circuito. A proteção é escolhida por parâmetro, e desligada o núcleo é o mesmo de hoje.

## 2. As falhas

| Falha | O que acontece | Quem resolve |
| :--- | :--- | :--- |
| `SEU` | Um bit guardado em registrador ou memória inverte | RTL, com redundância e códigos de correção |
| `MBU` | Vários bits vizinhos invertem de uma vez | RTL e layout, separando fisicamente os bits de uma mesma palavra |
| `SET` | Um pulso na lógica combinacional é capturado por um registrador | Redundância da lógica e filtros no layout |
| `SEL` | Um caminho parasita conduz e pode queimar o circuito | Processo, biblioteca e proteção de alimentação |
| `TID` | Dose acumulada degrada os transistores ao longo dos anos | Processo e biblioteca |

O RTL não resolve `SEL` nem `TID`. Um chip para espaço precisa de processo ou biblioteca endurecidos contra radiação, além do que este documento descreve.

## 3. Mecanismos

| Mecanismo | Como funciona | Custo |
| :--- | :--- | :--- |
| Redundância tripla (`TMR`) | Três cópias calculam e um votador escolhe o valor de pelo menos duas; corrige uma falha | Cerca de três vezes a área do bloco, mais o votador |
| Redundância dupla (`DMR`) | Duas cópias e um comparador; detecta, não corrige | Cerca de duas vezes a área |
| Núcleos em passo travado | Dois ou três núcleos inteiros executam o mesmo programa e são comparados | Um núcleo a mais por cópia |
| Código `SECDED` | Bits extras corrigem 1 erro e detectam 2 numa palavra | Bits extras e lógica na leitura |
| Varredura (*scrubbing*) | Lê e regrava a memória periodicamente, antes de um segundo erro se acumular | Ciclos de memória |
| Paridade | Detecta 1 erro | 1 bit por grupo |
| Máquinas de estado seguras | Estado inválido leva a um estado conhecido | Pouca lógica |
| *Watchdog* | Reinicia se o programa parar de responder | Um temporizador independente |

O votador e a árvore de relógio e de reset são pontos únicos de falha, por isso o votador também é triplicado onde a proteção for máxima.

## 4. Parâmetros

| Parâmetro | Valores | O que protege |
| :--- | :--- | :--- |
| `HARD_ALU` | `NONE`, `DMR`, `TMR` | ULA, com as três ULAs e o votador em `TMR` |
| `HARD_MULDIV` | `NONE`, `DMR`, `TMR` | Multiplicador e divisor |
| `HARD_RF` | `NONE`, `PARITY`, `SECDED`, `TMR` | Banco de registradores |
| `HARD_STATE` | `NONE`, `TMR` | PC, registradores do pipeline, CSRs e máquinas de estado |
| `HARD_MEM` | `NONE`, `PARITY`, `SECDED` | RAM, caches, TLB e memórias da GPU, da TPU e da NPU |
| `HARD_BUS` | `NONE`, `PARITY`, `SECDED` | Barramento e periféricos |
| `HARD_CORE` | `NONE`, `LOCKSTEP`, `TMR` | Núcleo inteiro repetido |
| `HARD_SCRUB` | período em ciclos, 0 desliga | Varredura das memórias com código |
| `HARD_RERI` | `FALSE`, `TRUE` | Bancos de registro de erros no formato da seção 5 |
| `HARD_RERI_RECORDS` | 1 a 63 | Registros de erro por banco |
| `HARD_POISON` | `FALSE`, `TRUE` | Marca de dado corrompido, que acompanha o dado até quem o usa |

| Escolha | Exige | Motivo |
| :--- | :--- | :--- |
| `HARD_SCRUB` diferente de 0 | `HARD_MEM = SECDED` | Varrer sem corrigir não repara nada |
| `HARD_CORE` diferente de `NONE` | Interrupções e origem de erro protegidas | A comparação precisa de um caminho confiável para avisar |
| `HARD_RERI_RECORDS` | `HARD_RERI`, e valor de 1 a 63 | O banco tem de 1 a 63 registros |
| `HARD_POISON` | `HARD_MEM` diferente de `NONE` e `HARD_RERI` | Sem detecção não há o que marcar, e o erro adiado precisa ser registrado |

Cada exigência é verificada no pacote de configuração e no Tools.

## 5. Registro e reação a erros

Todo erro corrigido ou detectado é registrado, com a origem, e pode gerar interrupção. O software decide entre continuar, repetir, reiniciar o hart ou entrar em estado seguro. O formato de registro segue o `RERI`<sup>[1](#nota-1)</sup>, a especificação RISC-V de registros de erro em memória mapeada. O *hart* é uma thread de hardware.

### 5.1. Classes de erro

| Classe | Significado | Gravidade |
| :--- | :--- | :--- |
| `UEC`, não corrigido e crítico | Exige ação imediata | A maior |
| `UED`, não corrigido e adiado | O dado segue marcado como corrompido e só é problema se for usado | Intermediária |
| `CE`, corrigido | O hardware corrigiu | Menor |
| Informação | Aviso sem erro | A menor |

### 5.2. Bancos de registros

Cada componente com detecção, como o hart, a memória ou o barramento, tem um ou mais bancos, descritos com os seus endereços no `platform.yaml`. O banco começa num endereço alinhado a 8 bytes, com um cabeçalho de 64 bytes e até 63 registros de 64 bytes.

| Onde | Registrador | Conteúdo |
| :--- | :--- | :--- |
| Cabeçalho | `vendor_n_imp_id` | Fabricante e implementação |
| Cabeçalho | `bank_info` | Versão do formato, número de registros e instância |
| Cabeçalho | `valid_summary` | Mapa dos registros válidos |
| Registro | `control` | Liga o registro, escolhe o sinal de cada classe, controla a contagem e a injeção |
| Registro | `status` | Válido, classe, prioridade, tipo de acesso, tipo de endereço, código do erro e contador de corrigidos |
| Registro | `addr_info` | Endereço ou informação ligada ao erro |
| Registro | `info` e `suppl_info` | Detalhes, como via e conjunto da cache ou síndrome do código |
| Registro | `timestamp` | Momento do último erro |

Os acessos são alinhados, de 4 ou 8 bytes e em *little-endian*. Um registrador não implementado lê zero. A norma deixa indefinido o valor após o reset, e neste projeto os registros sobrevivem a um reset quente, para que o erro de uma execução seja lido na seguinte.

### 5.3. Regras de gravação

1. Um erro num registro livre é gravado e o torna válido.
2. Um erro de classe mais grave sobrescreve o anterior, e os bits das classes já vistas permanecem.
3. Um segundo erro da mesma classe marca ocorrência múltipla e só sobrescreve se a sua prioridade, de 0 a 3, for maior.
4. Com a contagem ligada, cada `CE` incrementa um contador de 16 bits, e só o estouro gera sinal.
5. O software lê o registro e o invalida pelo bit de invalidação, que não age se chegou outro erro durante a leitura.

Um registro válido com `UEC` e ocorrência múltipla significa que um erro crítico se perdeu, e o sistema é reiniciado.

### 5.4. Origem e código de cada erro

| Origem | Classe | Código |
| :--- | :--- | :--- |
| Dado de cache, na leitura ou na varredura | `CE`, `UED` ou `UEC` | 3 ou 4 |
| Endereço e estado de cache | `CE` ou `UEC` | 5 |
| `TLB` | `CE` ou `UEC` | 9 ou 10 |
| Banco de registradores, PC e CSRs | `CE` se corrigido, `UEC` se só detectado | 12 |
| Controlador de interrupções | `CE` ou `UEC` | 13 |
| Dados e endereço do barramento | `CE`, `UED` ou `UEC` | 14 ou 15 |
| *Watchdog* | `UEC` | 16 |
| ULA, multiplicador, divisor e passo travado | `CE` em `TMR`, `UEC` em `DMR` e na divergência | 17 |
| Memória do sistema, na leitura ou na varredura | `CE`, `UED` ou `UEC` | 20 ou 21 |
| Uso de dado envenenado | `UEC` | 2 |

### 5.5. Sinalização e reação

Cada classe tem o seu sinal, configurado no registro: desligado, prioridade baixa, prioridade alta ou definido pela plataforma. O de prioridade baixa gera uma interrupção, e o de prioridade alta pode gerar a interrupção não mascarável do `Smrnmi`.

Quando o hart usa um dado corrompido, ele toma a exceção de erro de hardware, causa 19<sup>[2](#nota-2)</sup>. O `mepc` aponta a instrução e o `mtval` guarda o endereço ou zero. O registro marca o erro como contido quando ele não passou do bloco que o detectou, e então o tratador pode encerrar só o programa atingido.

### 5.6. Injeção de registros

O software preenche um registro e programa um atraso, ao fim do qual ele fica válido e gera o sinal da sua classe. A injeção testa o tratador e não altera o circuito, por isso não substitui a injeção de falhas da seção 7. Só o modo máquina alcança os registradores dos bancos.

## 6. Cuidados de implementação

| Cuidado | Motivo |
| :--- | :--- |
| Impedir que a síntese elimine as cópias | Para a ferramenta, três ULAs iguais são lógica repetida, e a redundância some sem aviso |
| Conferir na netlist que as cópias existem | É a prova de que o passo anterior funcionou |
| Separar fisicamente as cópias no layout | Um só impacto não pode atingir duas |
| Medir o caminho com o votador | O votador entra no caminho crítico, e a meta é 100 MHz |
| Endurecer também o que for novo | Cada extensão nova declara como o seu estado é protegido |

## 7. Como se prova

1. Injeção de falhas na simulação, invertendo bits em cada registrador e memória, com a conta de falhas corrigidas, detectadas e silenciosas.
2. Provas formais de que um erro numa cópia não altera a saída votada.
3. Conferência na netlist de que a redundância sobreviveu à síntese.
4. Campanha de injeção na FPGA.
5. Ensaio de radiação no chip fabricado, em instalação própria para isso.
6. Testes dirigidos dos registros de erro, com injeção de registros, sobrescrita por classe e prioridade e leitura com um segundo erro no meio.

## 8. Normas

| Área | Norma |
| :--- | :--- |
| Hardware aeronáutico | `DO-254` |
| Software aeronáutico | `DO-178C` |
| Desenvolvimento de ASIC e FPGA para espaço | `ECSS-Q-ST-60-02` |
| Efeitos de radiação em ASIC e FPGA | `ECSS-Q-HB-60-02` |

Este documento prepara o projeto técnico. Certificar um produto exige o processo de desenvolvimento e a documentação que essas normas pedem, além do circuito. O `NOEL-V`, da Frontgrade Gaisler, é um processador RISC-V para espaço que serve de referência.

## 9. Passos

A tolerância a falhas é uma trilha própria, que corre em paralelo com as fases desde o portão F1. O critério de pronto do passo H.N é o portão `PH.N`. Nenhuma fase depende dela.

| Passo | Entrega | Depende de | Pronto quando |
| :--- | :--- | :--- | :--- |
| H.0 | Injetor de falhas na simulação e medida do núcleo sem proteção | F1 | A taxa de falhas silenciosas de partida está registrada |
| H.1 | `SECDED` nas memórias, com varredura | PH.0 e P4.0 | Um bit invertido é corrigido e dois são detectados |
| H.2 | Proteção do banco de registradores e do estado | PH.0 e P1.1 | Com `SECDED` ou `TMR` nenhuma inversão isolada muda o resultado, e com `PARITY` toda inversão isolada do banco é detectada e sinalizada |
| H.3 | `TMR` e `DMR` nas ULAs, no multiplicador e no divisor | PH.0 e P1.4 | Com `TMR` uma falha injetada numa cópia não altera a saída, e com `DMR` ela é detectada e sinalizada |
| H.4 | Barramento, periféricos, registro de erros e *watchdog* | PH.0, P4.0 e PPER.0 | Todo erro injetado aparece no registro |
| H.5 | Núcleos em passo travado ou em `TMR` | PH.2, PH.4 e P1.10 | Divergência é detectada e o sistema reage |
| H.6 | Proteção da GPU, da TPU e da NPU | PH.3, FG, F12 e FNPU | O mesmo critério de H.3 |
| H.7 | Fluxo de ASIC que preserva a redundância | PH.3 e PS.4 | A netlist tem as cópias, e a injeção na netlist passa |
| H.8 | Programas em C, C++ e Rust que tratam os erros | PH.4 | Os três recebem a interrupção e registram a falha |
| H.9 | Bancos de registros `RERI` | PH.4 | Seção 9.1 |
| H.10 | Envenenamento e exceção de erro de hardware | PH.1 e PH.9 | Seção 9.2 |

Os programas do passo H.8 usam o registro de erros do passo H.4 e decidem a recuperação pela classe do erro. Os passos H.9 e H.10 estendem esses programas, para ler os bancos e tratar a exceção.

### 9.1. Passo H.9: Bancos de registros `RERI`

Leva o registro de erros do passo H.4 ao formato da seção 5, com os bancos, as regras de gravação, o contador de corrigidos, o carimbo de tempo, os sinais por classe e a injeção de registros.

- **Parâmetros:** `HARD_RERI`, `HARD_RERI_RECORDS`
- **Depende de:** PH.4
- **Repositórios:** Common-Components, Peripherals, Platform, Tools
- **Pronto quando (PH.9):** Todo erro injetado na simulação aparece no banco da sua origem com a classe e o código da seção 5.4, os testes dirigidos das regras de gravação passam, e os programas do passo H.8 leem os bancos

### 9.2. Passo H.10: Envenenamento e exceção de erro de hardware

A marca de dado corrompido atravessa caches e barramento. Quem a usa recebe a exceção, e uma escrita completa do dado a apaga.

- **Parâmetros:** `HARD_POISON`
- **Depende de:** PH.1 e PH.9
- **Repositórios:** Core, Memory, Peripherals, Common-Components, Tools
- **Pronto quando (PH.10):** Um erro duplo num dado não usado só gera registro `UED`, o uso do dado gera a causa 19 no endereço certo, a sobrescrita limpa a marca, e os programas do passo H.8 tratam a exceção

## 10. Notas

1. <a id="nota-1"></a>*RISC-V RERI Architecture Specification* 1.0: <https://docs.riscv.org/reference/ras-eri/_attachments/riscv-reri.pdf>. Classes e conceitos no capítulo 1, registradores nas seções 2.1 a 2.4, sobrescrita na 2.5 e códigos na 2.7.
2. <a id="nota-2"></a>[Manual RISC-V, volume II (privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-privileged.pdf), edição 20260120, exceção de erro de hardware no modo máquina. Demais especificações de referência listadas em [REFERENCIAS.md](REFERENCIAS.md).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
