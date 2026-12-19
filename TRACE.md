# Trace do processador (E-Trace e N-Trace)

## 1. Objetivo

Registrar o caminho que o programa executou sem parar o processador. O codificador guarda só o que o binário não permite deduzir, e um programa no computador, com o binário em mãos, reconstrói a execução.

O trace é obrigatório no plano. O núcleo oferece dois protocolos, a `E-Trace` e a `N-Trace`, e cada plataforma escolhe um. O portão F1 exige a `E-Trace` completa (instruções, dados e todos os modos), a `N-Trace` completa e os conectores de trace em simulação e síntese; a captura física pelos conectores entra no portão FV da [fase 1.V](01V-PLACAS.md).

## 2. As especificações

| Especificação | Versão | O que define |
| :--- | :--- | :--- |
| `RHTI`<sup>[1](#nota-1)</sup> | 1.0 | Os sinais entre o hart e o codificador, e a extensão de estado do trace |
| `E-Trace`<sup>[2](#nota-2)</sup> | 2.1 | O algoritmo de compressão, os modos e os pacotes |
| `N-Trace`<sup>[3](#nota-3)</sup> | 1.0 | O segundo protocolo, com mensagens baseadas no padrão Nexus (IEEE 5001) |
| *Trace Control Interface*<sup>[4](#nota-4)</sup> | 1.0 | Os registradores de controle e os componentes, comuns aos dois protocolos |
| Encapsulamento<sup>[5](#nota-5)</sup> | 1.0 | O envelope dos pacotes da `E-Trace` para transporte e gravação |
| Conectores de trace<sup>[6](#nota-6)</sup> | 1.0 | Os pinos entre a placa e a sonda de trace |

| Termo | Significado |
| :--- | :--- |
| Hart | Thread de hardware, com o seu próprio PC e registradores |
| Codificador | Bloco que observa um hart e produz o trace |
| Pacote e mensagem | Unidade de trace da `E-Trace` e da `N-Trace` |
| Componente | Bloco com registradores próprios, em até 4 KB alinhados |
| Filtro | Escolhe o que entra no trace |
| Funil | Junta o trace de vários codificadores |
| `PIB` | Bloco que envia o trace para pinos do chip |
| `ATB` | Barramento de trace da Arm |
| Sonda | Aparelho externo que captura o trace dos pinos e o entrega ao computador |

## 3. O que os dois protocolos repartem

| Parte | Conteúdo |
| :--- | :--- |
| Interface de instruções | Tipo da instrução, causa, valor do trap, privilégio, endereço, contexto, tempo e saltos inferíveis em sequência |
| Filtros | Faixa de endereço, privilégio, contexto, causa, valor do trap, endereço de dado, início e fim por gatilho |
| Carimbo de tempo | Nas mensagens de sincronização, e opcional nas demais |
| Componentes | Codificador, funil, destino em RAM própria (`SRAM`) ou em memória do sistema (`SMEM`), destino em pinos (`PIB`) e ponte `ATB` |
| Controle de fluxo | Descartar e ressincronizar, ou parar o hart para não perder dados |
| Identificação | Número da fonte em cada pacote ou mensagem, quando há mais de um codificador |
| Software | Configuração, coleta e decodificação |

O registrador de controle do codificador informa o protocolo no campo `trTeFormat`, 0 para a `E-Trace` e 1 para a `N-Trace`.

A interface pode informar o tipo da instrução em 3 ou em 4 bits. Só a forma de 4 bits distingue chamada, retorno e troca de corrotina, e o retorno implícito depende dela.

## 4. E-Trace

### 4.1. Modos

| Modo | O que faz | Norma |
| :--- | :--- | :--- |
| Endereço como diferença | Envia a diferença para o último endereço informado | Obrigatório |
| Sincronização periódica | Envia um pacote completo após um intervalo contado em pacotes, ciclos ou meias-palavras | Obrigatório |
| Endereço completo | Envia sempre o endereço inteiro | Opcional |
| Exceção implícita | Omite o endereço do tratador quando a causa basta para deduzi-lo | Opcional |
| Salto inferível em sequência | Omite o destino de um salto cujo registrador foi carregado pela instrução anterior | Opcional |
| Retorno implícito | Omite o destino do retorno, previsto por um contador de chamadas ou por uma pilha | Opcional |
| Preditor de desvios | Conta os desvios acertados por um preditor de 2 bits por entrada, que o decodificador repete | Opcional |
| Cache de destinos | Envia o índice de um destino de salto já visto | Opcional |

### 4.2. Pacotes de instrução

| Formato | Subformato | Conteúdo |
| :--- | :--- | :--- |
| 3 | 0 | Sincronização, com endereço completo, privilégio, tempo e contexto |
| 3 | 1 | Trap, com causa, endereço e valor do trap |
| 3 | 2 | Mudança de contexto |
| 3 | 3 | Apoio ao decodificador, com o modo do codificador, o fim do trace e a perda de pacotes |
| 2 | nenhum | Só o endereço |
| 1 | nenhum | Mapa de até 31 desvios, com ou sem endereço |
| 0 | 0 e 1 | Contagem de desvios previstos e índice do cache de destinos |

No mapa de desvios, o bit 0 é o desvio mais antigo, e o valor 0 significa desvio tomado. A compressão por sinal corta os bits altos repetidos do pacote.

O algoritmo de referência olha a instrução anterior, a atual e a próxima. Uma fila absorve os casos em que um bloco pede dois pacotes, e o seu estouro é informado como trace perdido.

### 4.3. Extensões da versão 2.1

| Extensão | O que muda | Quando é obrigatória |
| :--- | :--- | :--- |
| Pacote de apoio padrão | Formato fixo do formato 3, subformato 3, com os modos ligados e os tamanhos do codificador | Protocolo 2.1 ou maior |
| Retorno implícito | O campo `irets`, de 8 bits, informa quantos retornos foram omitidos | Retorno implícito na versão 2.1 |
| Acessos múltiplos e *compare-and-swap* | Novos formatos dos pacotes de dados | Trace de dados de `Zcmp`, `V` ou `Zacas` |

O núcleo implementa as três. Com o pacote de apoio, o decodificador recebe os tamanhos no próprio trace.

### 4.4. Trace de dados

| Item | Conteúdo |
| :--- | :--- |
| Transações | Loads, stores, acessos múltiplos, atômicas, falha de *compare-and-swap* e CSRs |
| Fases | Um pacote por acesso, ou pedido e resposta separados quando a interface do hart os separa |
| Compressão | Endereço e valor inteiros, por diferença ou por `XOR` com o anterior de mesmo tamanho |
| Opções em execução | Só endereços, só dados, ou os dois sem compressão |
| Separação | O transporte distingue pacotes de dados dos de instruções |

## 5. N-Trace

### 5.1. Transmissão

Cada byte leva 6 bits de mensagem e 2 bits que marcam o fim de um campo e o fim da mensagem. O byte `0xFF` é ociosidade. Uma mensagem tem até 38 bytes, e a fila do codificador guarda pelo menos duas das maiores que ele produz.

A `N-Trace` usa a mesma interface de instruções da `E-Trace` e não define trace de dados. Ela informa só o endereço do tratador de um trap, sem a causa e o valor.

### 5.2. Modos

| Modo | `trTeInstMode` | Como registra os desvios condicionais |
| :--- | :--- | :--- |
| `BTM` | 3 | Uma mensagem por desvio tomado |
| `HTM` | 6 | Um bit por desvio num campo de histórico, com 1 para tomado e o mais recente no bit baixo |

A norma exige pelo menos um dos dois, e o plano implementa os dois.

### 5.3. Mensagens

| `TCODE` | Mensagem | Conteúdo |
| :--- | :--- | :--- |
| 2 | `Ownership` | Privilégio, modo virtual e contexto |
| 3 e 11 | `DirectBranch` e a versão com sincronização | Desvio tomado, no modo `BTM` |
| 4 e 12 | `IndirectBranch` e a versão com sincronização | Salto indireto ou trap, no modo `BTM` |
| 28 e 29 | `IndirectBranchHist` e a versão com sincronização | Salto indireto ou trap, com o histórico |
| 9 | `ProgTraceSync` | Início e sincronização |
| 27 | `ResourceFull` | Contador de instruções ou histórico cheio |
| 30 | `RepeatBranch` | Repetição da mensagem de desvio anterior |
| 33 | `ProgTraceCorrelation` | Fim ou desligamento do trace |
| 8 | `Error` | Mensagens perdidas por estouro da fila |

O endereço vai inteiro na sincronização e como `XOR` com o anterior nas demais. O contador de instruções conta meias-palavras executadas.

### 5.4. Otimizações opcionais

| Otimização | O que faz |
| :--- | :--- |
| Salto inferível em sequência | Como na `E-Trace` |
| Retorno implícito | Contador, pilha com parte do endereço ou pilha com o endereço inteiro, até 32 níveis |
| Histórico repetido | Envia um padrão de histórico e o número de repetições, no modo `HTM` |
| Bits altos do endereço | Corta os bits altos iguais, o que encurta endereços virtuais do kernel |
| Todos os saltos | Registra também os saltos diretos, para medir tempo com mais precisão |

Cada otimização nasce desligada e é ligada por um bit de controle. O preditor de desvios e o cache de destinos são só da `E-Trace`.

## 6. Pinos e conectores

### 6.1. Modos do `PIB`

| `trPibMode` | Pinos | Sinal |
| :--- | :--- | :--- |
| 4 | 1 | Serial `SWT` com código Manchester, sem relógio |
| 5 | 1 | Serial `SWT` no formato de UART, sem relógio |
| 8 a 12 | relógio e 1, 2, 4, 8 ou 16 de dados | Paralelo, com dados nas duas bordas ou com o relógio no centro do bit |

O `PIB` divide o relógio por um valor configurável. Acima de 50 MHz no relógio de trace, ele gera um padrão de calibração para a sonda ajustar o atraso.

### 6.2. Conectores

| Conector | Trace que leva | Observação |
| :--- | :--- | :--- |
| `MIPI10` | Só serial, no pino do `TDO` | Exige depuração por `cJTAG`, que o plano não usa |
| `MIPI20` | Serial no pino 14, ou relógio no pino 12 e até 4 bits nos pinos 14 a 20 | Leva também o JTAG da depuração |
| `Mictor-38` | Relógio e até 16 bits | Feito para alta velocidade, com tensões de depuração e de trace separáveis |

| Pino do `MIPI20` | Sinal | Uso alternativo que reduz o trace |
| :--- | :--- | :--- |
| 1 | `VREF` | nenhum |
| 2, 4, 6 e 8 | `TMS`, `TCK`, `TDO` e `TDI` | nenhum |
| 12 | `TRC_CLK`, ou terra se não houver trace paralelo | nenhum |
| 14 | `TRC_DATA[0]` ou trace serial | nenhum |
| 16 | `TRC_DATA[1]` | `nTRST`, e o trace fica com 1 bit |
| 18 e 20 | `TRC_DATA[2]` e `TRC_DATA[3]` | Gatilhos ou UART, e o trace fica com até 2 bits |

Os pinos 11 e 13 ficam ligados ao terra na placa. No `Mictor-38`, os pinos 30 e 32 ficam em nível baixo, o 34 em nível alto, o 36 em nível baixo e o `VREF` do trace no pino 12.

### 6.3. Nas placas

As placas não têm `MIPI20` nem `Mictor-38`, então o trace por pinos precisa de uma placa adaptadora.

| Placa | Onde ligar | Tensão | Conector possível |
| :--- | :--- | :--- | :--- |
| DE0-CV | Um dos dois cabeçalhos de 40 pinos, com diodos e resistor de proteção em cada pino | 3,3 V | `MIPI20` |
| DE2-115 | Cabeçalho de 40 pinos | 1,5 a 3,3 V pelo `JP6`, 3,3 V de fábrica | `MIPI20` |
| DE2-115 | Conector `HSMC` | 1,5 a 3,3 V pelo `JP7`, 2,5 V de fábrica | `Mictor-38` |

O cabeçalho de 40 pinos tem só dois terras, e os diodos e o resistor limitam a velocidade. A frequência útil é medida na placa. O `VREF` do conector segue a tensão escolhida no jumper.

A depuração pelo mesmo conector usa o caminho `DBG_JTAG = PINS`. O caminho `VIRTUAL` passa pelo cabo de programação e deixa o conector só para o trace.

## 7. Parâmetros

### 7.1. Valores

| Parâmetro | Valores | Efeito |
| :--- | :--- | :--- |
| `DBG_TRACE` | `FALSE`, `TRUE` | Liga o trace. Desligado, o núcleo não ganha área |
| `DBG_TRACE_FORMAT` | `ETRACE`, `NTRACE` | Protocolo |
| `DBG_TRACE_DATA` | `FALSE`, `TRUE` | Liga o trace de dados |
| `DBG_TRACE_NTRACE_MODE` | `BTM`, `HTM`, `BOTH` | Modos da `N-Trace` no hardware |
| `DBG_TRACE_SINK` | `RAM`, `SMEM`, `PIB`, `ATB` | Destino do trace |
| `DBG_TRACE_RAM_KB` | potência de 2 | Tamanho da RAM própria ou da área reservada na memória |
| `DBG_TRACE_PIB_WIDTH` | 0, 1, 2, 4, 8, 16 | Pinos de dados, com 0 para só o modo serial |
| `DBG_TRACE_CONNECTOR` | `NONE`, `MIPI20`, `MICTOR38` | Conector declarado no `platform.yaml` |
| `DBG_TRACE_RETURN_MODE` | `NONE`, `COUNTER`, `PARTIAL`, `FULL` | Forma do retorno implícito |
| `DBG_TRACE_RETURN_STACK` | 0 a 7 | Expoente dos níveis contados ou empilhados, $2^n$, com 0 para nenhum |
| `DBG_TRACE_BPRED_BITS` | 0 a 7 | Expoente das entradas do preditor, com 0 para sem preditor |
| `DBG_TRACE_JTC_BITS` | 0 a 7 | Expoente das entradas do cache de destinos, com 0 para sem cache |
| `DBG_TRACE_TIME_BITS` | 0, 16, 32, 48 | Largura do carimbo de tempo |

O limite de 7 vem da largura dos campos de tamanho no pacote de apoio. A largura do tempo é múltipla de 16 pela mesma razão, e o registrador que a informa vai até 63.

### 7.2. Exigências

| Escolha | Exige | Motivo |
| :--- | :--- | :--- |
| `DBG_TRACE_DATA` | `DBG_TRACE` e `DBG_TRACE_FORMAT = ETRACE` | A `N-Trace` não define trace de dados |
| `DBG_TRACE_BPRED_BITS` ou `DBG_TRACE_JTC_BITS` diferente de 0 | `DBG_TRACE_FORMAT = ETRACE` | A `N-Trace` não tem esses modos |
| `DBG_TRACE_RETURN_MODE` diferente de `NONE` | Tipo de instrução de 4 bits e `DBG_TRACE_RETURN_STACK` maior que 0 | Com 3 bits a interface não distingue um retorno |
| `DBG_TRACE_FORMAT = NTRACE` com retorno implícito | `DBG_TRACE_RETURN_STACK` até 5 | A `N-Trace` limita a pilha a 32 níveis |
| `DBG_TRACE_SINK` igual a `RAM` ou `SMEM` | `DBG_TRACE_RAM_KB` maior que 0 | O destino precisa de memória |
| `DBG_TRACE_SINK = SMEM` | `MEM_BUS = AXI4`, área reservada no mapa e, com IOMMU, um `device_id` | O destino escreve na memória como um dispositivo |
| `DBG_TRACE_SINK = PIB` | Pinos de trace no `platform.yaml` | O `PIB` precisa de pinos |
| `DBG_TRACE_PIB_WIDTH` 8 ou 16 | `DBG_TRACE_CONNECTOR = MICTOR38` | O `MIPI20` leva até 4 bits |
| `DBG_TRACE_CONNECTOR = MICTOR38` | Placa com conector de alta velocidade, como o `HSMC` | São até 17 sinais em alta velocidade |
| `MIPI20` com `nTRST` | `DBG_TRACE_PIB_WIDTH` até 1 | O pino 16 é compartilhado |
| `MIPI20` com UART ou gatilhos nos pinos 18 e 20 | `DBG_TRACE_PIB_WIDTH` até 2 | Os pinos são compartilhados |

Cada exigência é verificada no pacote de configuração e no Tools. Os valores de cada modo ficam no `platform.yaml`, e o decodificador usa os mesmos valores para reconstruir o programa.

`DBG_TRACE` também controla o registro `RVFI`, usado nas provas formais. O `RVFI` e a `RHTI` são interfaces diferentes, e o passo 1.13 decide se compartilham o parâmetro.

## 8. Placas e segurança

| Placa | Destino recomendado |
| :--- | :--- |
| Simulação | RAM, com o fluxo gravado em arquivo |
| DE0-CV | RAM pequena, porque a placa já usa quase toda a `M10K` |
| DE2-115 | RAM maior ou pinos |
| ASIC | RAM, pinos ou `ATB` |

O trace mostra o que o programa fez, inclusive dados. A porta de trace obedece à mesma autorização da depuração, e o estado `sdsec` da `RHTI` desliga o trace quando a depuração externa está bloqueada. A área do destino `SMEM` e os registradores de controle são inacessíveis aos programas sem privilégio.

Para aviação e espaço, o trace dá evidência da execução sem alterar o programa, o que serve à medida de cobertura e à investigação de falhas.

## 9. Como se prova

1. Comparação do caminho decodificado com o `RVFI` e com o Spike, instrução por instrução.
2. Conferência dos pacotes e das mensagens com os exemplos das especificações.
3. Decodificação com um segundo decodificador, independente do nosso.
4. Teste de estouro, em que a perda é sinalizada e o trace ressincroniza.
5. Programas em C, C++ e Rust reconstruídos até a linha do código-fonte, na simulação e, na fase 1.V, na placa.
6. Na fase 1.V, captura dos pinos na placa, com o padrão de calibração e depois com um programa.

Para a `E-Trace`, os candidatos a segundo decodificador são o modelo de referência em Python da própria especificação e o `riscv-etrace`, em Rust, do FZI. Para a `N-Trace`, é o código de referência em C que a especificação cita. A licença e a cobertura de cada um são conferidas antes de ele ser adotado.

## 10. Passos

A implementação é da [fase 1](01-FASE1-MC200-DEPURACAO.md), e o destino na memória do sistema é do passo 4.3. A integração com vários harts é cobrada na fase 8, e o trace de vetor na fase 10.

| Passo | Entrega |
| :--- | :--- |
| 1.13 | Interface de trace do hart |
| 1.14 a 1.17 | Codificador `E-Trace`, controle, modos opcionais e trace de dados |
| 1.18 e 1.19 | Funil, pinos, `ATB` e software de trace |
| 4.3 | Destino na memória do sistema (`SMEM`) |
| 1.20 a 1.22 | Codificador `N-Trace`, as suas otimizações e o seu software |
| 1.23 | Conectores de trace nas placas (simulação e síntese; placa na fase 1.V) |

## 11. Notas

1. <a id="nota-1"></a>*RISC-V Hart to Trace Encoder Interface*: <https://docs.riscv.org/reference/hti/_attachments/riscv-hart-trace-interface.pdf>. Sinais no capítulo 2, estado do trace no 3.
2. <a id="nota-2"></a>*Efficient Trace for RISC-V*: <https://docs.riscv.org/reference/e-trace/_attachments/riscv-trace-spec.pdf>. Modos no capítulo 3, filtros no 5, pacotes nos 7 e 8, algoritmo no 9, decodificador no 10, extensões da versão 2.1 nos 13 a 15.
3. <a id="nota-3"></a>*RISC-V N-Trace (Nexus-based Trace)*: <https://docs.riscv.org/reference/nexus-trace/_attachments/RISC-V-N-Trace.pdf>. Transmissão no capítulo 3, controles no 4, mensagens nos 6 e 7, otimizações no 9, decodificação no 11.
4. <a id="nota-4"></a>*RISC-V Trace Control Interface*: <https://docs.riscv.org/reference/trace-control-interface/_attachments/RISC-V-Trace-Control-Interface.pdf>.
5. <a id="nota-5"></a>*Unformatted Trace & Diagnostic Data Packet Encapsulation*: <https://docs.riscv.org/reference/trace-encap/_attachments/e-trace-encap.pdf>.
6. <a id="nota-6"></a>*RISC-V Trace Connectors*: <https://docs.riscv.org/reference/trace-connectors/_attachments/RISC-V-Trace-Connectors.pdf>. `MIPI20` no capítulo 2, `Mictor-38` no 3, cuidados de placa no 4. Os dados das placas vêm dos manuais da DE0-CV e da DE2-115.

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
