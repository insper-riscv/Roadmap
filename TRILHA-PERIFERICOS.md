# Trilha de periféricos (watchdog, CAN e LIN)

## 1. O que é

Três periféricos do SoC para sistemas que controlam máquinas, como veículos, aeronaves e satélites. Um *watchdog* é um temporizador que reinicia o sistema quando o programa para de responder. O CAN é um barramento serial em que vários nós trocam mensagens com prioridade e detecção de erros. O LIN é um barramento serial mais simples e barato, com um nó mestre e vários escravos.

A trilha começa depois do portão F1, que entrega a tabela de periféricos do SoC. Nenhuma fase depende dela. A RISC-V não tem especificação para esses três, e os registradores são deste projeto.

Um *portão* é o critério que libera o passo seguinte. O portão `PPER.N` é o do passo PER.N, e o `FPER` é o da trilha.

## 2. Parâmetros

| Parâmetro | Exige | Efeito |
| :--- | :--- | :--- |
| `SOC_WATCHDOG` | Relógio próprio declarado na plataforma | Liga o *watchdog* |
| `SOC_WATCHDOG_WINDOW` | `SOC_WATCHDOG` | Reinicia também quando o programa responde cedo demais |
| `SOC_CAN` | Controlador de interrupções | Liga o controlador CAN 2.0 |
| `SOC_CAN_FD` | `SOC_CAN` | Liga o formato CAN FD, com mensagens maiores e mais rápidas |
| `SOC_LIN` | Controlador de interrupções | Liga o controlador LIN |

Cada exigência é verificada no pacote de configuração e no Tools.

## 3. Hardware fora do chip

CAN e LIN precisam de um transceptor, o circuito que converte os níveis lógicos nos sinais do barramento. As placas DE0-CV e DE2-115<sup>[3](#nota-3)</sup> não o trazem, então os passos de placa usam um módulo ligado aos pinos de expansão. Todo periférico novo desta trilha deve passar em `riscv-tools asic check` no CI, conforme [ASIC.md](ASIC.md).

## 4. Passos e portões

### 4.1. Passo PER.0: Watchdog

Temporizador com relógio independente do núcleo, janela opcional e saída de reinício. A causa do último reinício fica num registrador que o programa lê.

- **Parâmetros:** `SOC_WATCHDOG`, `SOC_WATCHDOG_WINDOW`
- **Depende de:** F1
- **Repositórios:** Peripherals, Platform, Common-Components, Tools
- **Pronto quando (PPER.0):** Um programa que trava é reiniciado na placa, e um que responde dentro da janela não é

### 4.2. Passo PER.1: Controlador CAN<sup>[1](#nota-1)</sup>

Transmissão, recepção, arbitragem, filtros de identificador, contadores de erro e interrupção, em CAN 2.0.

- **Parâmetros:** `SOC_CAN`
- **Depende de:** PPER.0
- **Repositórios:** Peripherals, Platform, Common-Components, Tools
- **Pronto quando (PPER.1):** Duas placas, ou uma placa e um adaptador de computador, trocam mensagens nos dois sentidos

### 4.3. Passo PER.2: CAN FD<sup>[1](#nota-1)</sup>

Mensagens de até 64 bytes e a segunda velocidade no trecho de dados.

- **Parâmetros:** `SOC_CAN_FD`
- **Depende de:** PPER.1
- **Repositórios:** Peripherals, Common-Components, Tools
- **Pronto quando (PPER.2):** A troca do PPER.1 passa em CAN FD, e um nó de CAN 2.0 no mesmo barramento é tratado como a norma manda

### 4.4. Passo PER.3: Controlador LIN<sup>[2](#nota-2)</sup>

Uma UART com o quadro do protocolo (pausa, sincronização, identificador, dados e soma de verificação), nos modos mestre e escravo.

- **Parâmetros:** `SOC_LIN`
- **Depende de:** PPER.0
- **Repositórios:** Peripherals, Platform, Common-Components, Tools
- **Pronto quando (PPER.3):** A placa conversa como mestre e como escravo com um nó de referência

### 4.5. Passo PER.4: Drivers sem sistema operacional

Bibliotecas em C, C++ e Rust para os três periféricos, para programas *bare-metal* e para o FreeRTOS.

- **Parâmetros:** o mapa do `platform.yaml`
- **Depende de:** PPER.2 e PPER.3
- **Repositórios:** Peripherals, Platform, FreeRTOS, Tests
- **Pronto quando (PPER.4):** Os programas nas três linguagens dão o mesmo resultado na simulação e na placa

### 4.6. Passo PER.5: Drivers de Linux

Os periféricos aparecem ao Linux pelas interfaces comuns dele, `/dev/watchdog` e SocketCAN, com o nó na árvore de dispositivos.

- **Parâmetros:** nó da árvore de dispositivos gerado do `platform.yaml`
- **Depende de:** PPER.4 e F3
- **Repositórios:** Tools, Insper-RISC-V
- **Pronto quando (PPER.5):** As ferramentas usuais do Linux reiniciam pelo *watchdog* e trocam mensagens CAN

## 5. Fechamento da trilha (portão FPER)

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | Cada periférico, os erros de barramento e o reinício | Testes por entidade, provas formais, simulação e placa |
| C | Um nó que envia, recebe e alimenta o *watchdog* | Placa, depurado no GDB |
| C++ | O mesmo programa | Placa, depurado no GDB |
| Rust | O mesmo programa | Placa, depurado no `rust-gdb` |

O FPER não exige o PER.5, que só existe com Linux. O passo H.4 da tolerância a falhas reaproveita o *watchdog* do PER.0.

## 6. Notas

1. <a id="nota-1"></a>ISO 11898-1, camada de enlace do CAN e do CAN FD; ISO 11898-2, meio físico.
2. <a id="nota-2"></a>ISO 17987, rede LIN.
3. <a id="nota-3"></a>Manuais Terasic [DE0-CV](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=139&No=921) e [DE2-115](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=139&No=502), pinos de expansão GPIO. Ver [REFERENCIAS.md](REFERENCIAS.md).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
