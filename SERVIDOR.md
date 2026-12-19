# Plataforma de servidor

## 1. Meta<sup>[1](#nota-1)</sup>

Integra a linha principal do plano após a fase 11 (fechando no portão `FSRV`), cumprindo a *RISC-V Server Platform* 1.0, que inclui a *Server SoC* 1.0 e a receita `BRS-I` de boot. Como PCIe, TPM e raiz de confiança não existem nas placas FPGA do laboratório, os blocos que excedem as FPGAs são provados em simulação, emulação e no fluxo ASIC.

## 2. Processador

| Exigência | Onde já está |
| :--- | :--- |
| Perfil `RVA23S64` e `Sv48` | fases 1 a 11 |
| `Sdext` e `Sdtrig`, com 4 gatilhos de instrução, 4 de dado, contagem, interrupção e exceção | passos 1.9 e 1.11 |
| `Zkr`, `Ssccfg`, `Ssstrict`, `Ssaia`, `Ssqosid` | passos 11.1, 9.7, 9.0 e 9.11 |
| 6 ou mais contadores `Zihpm` | já no núcleo, fixar o mínimo |
| `Svadu` e `Ssctr` de 32 posições | passos 7.1 e 9.7 |
| Harts iguais entre si | fase 8 |

## 3. SoC<sup>[2](#nota-2)</sup>

| Termo | Significado |
| :--- | :--- |
| `AIA` | Arquitetura de interrupções da RISC-V com mensagens, formada pelo `IMSIC`, que as recebe, e pelo `APLIC`, para dispositivos por fio |
| IOMMU | Tradução de endereços para os dispositivos que acessam a memória sozinhos (DMA) |
| `RERI` | Registro padrão de erros de hardware |
| `CBQRI` | Interface de qualidade de serviço de cache e de banda (seção 7) |
| Raiz PCIe | O lado do processador no barramento PCIe, com as portas em que os dispositivos se ligam |
| Dispositivo integrado | Periférico dentro do chip que o software enxerga como dispositivo PCIe |
| `ECAM` | A configuração do PCIe mapeada em endereços de memória, 4 KiB por função |
| Hierarquia | Uma árvore PCIe com numeração própria de barramentos |
| Dado envenenado | Dado entregue com a marca de que contém um erro não corrigido |
| `BMC` | Controlador de gerência da placa-mãe, que liga, desliga e monitora o servidor |

### 3.1. Tempo e interrupções

| Item | Obrigatório |
| :--- | :--- |
| `time` | Unidades de 1 ns, atualizado a pelo menos 100 MHz, sincronizado entre os harts e sem perder a contagem quando um hart repousa ou é desligado |
| Interrupções externas | `AIA`, sempre entregues ao hart como mensagem (`MSI`) |
| `IMSIC` | Arquivo de supervisor com ao menos 255 identidades e ao menos 5 de convidado com 63; região não cacheável, com ordem forte e acessos de 4 bytes |
| `APLIC` | Só quando há dispositivos por fio: domínio de supervisor, número de arquivos de convidado igual ao dos harts, entrega por `MSI` e geração pelo registrador `genmsi` |

### 3.2. IOMMU

| Obrigatório | Recomendado ou opcional |
| :--- | :--- |
| Norma *RISC-V IOMMU* em todas | Tradução de `MSI` em passagem direta e para arquivo de interrupção na memória (`MRIF`), este com atualização atômica |
| Todo periférico com DMA e toda porta PCIe atrás de uma IOMMU, salvo controladores de interrupção, IOMMUs, o acesso ao barramento do Debug Module e controladores (raiz de confiança, energia) nos seus recursos reservados | `ATS` (o dispositivo guarda traduções) nas portas PCIe, com o modo `T2GPA`, em que ele recebe só endereços do convidado |
| Todos os modos e extensões de página dos harts, e endereço físico ao menos tão largo quanto o deles | Contadores (`HPM`); quando existem, o de ciclos e ao menos 4 de evento, com 40 bits ou mais |
| `device_id` de 16 bits ou mais na porta PCIe, 24 quando há mais de uma hierarquia, com o segmento nos bits 23:16 | `PASID` (identificador de processo); quando existe, com 20 bits |
| Desligada (`Off`) no reset | Acesso *big-endian* às estruturas |
| Interrupções próprias por `MSI` e estruturas em *little-endian* | Interrupções próprias por fio e depuração por software |
| A ponte do hospedeiro confere atributos e proteção da memória em cada acesso da IOMMU e no endereço traduzido | |

O `device_id` de um dispositivo PCIe é o seu identificador de solicitante, e o de um dispositivo que não é PCIe não pode coincidir com ele. Um dispositivo integrado com `ATS` obriga a sua IOMMU a ter `ATS`. IOMMU apresentada como dispositivo integrado usa a classe PCIe `08h`, subclasse `06h`.

### 3.3. PCIe

| Assunto | Obrigatório | Recomendado ou opcional |
| :--- | :--- | :--- |
| Software | Regras visíveis do PCIe 6.0 na raiz, nas portas e nos coletores de eventos | |
| `ECAM` | Faixa contígua de até 256 MiB por hierarquia, alinhada ao tamanho; acessos de 1, 2 e 4 bytes; escrita que só termina com a resposta; leitura de função ausente ou de enlace caído devolve tudo em 1, e a escrita é descartada; o barramento primário responde mesmo com o enlace caído | |
| Memória | Janelas de 32 e de 64 bits por hierarquia, não cacheáveis e com ordem forte; acesso alinhado de até 8 bytes vira um só pedido; leitura inválida devolve tudo em 1 e escrita inválida é descartada | |
| Dado envenenado | Segue marcado até quem o consome; para o hart, vira tudo em 1 quando o repasse é proibido | |
| Controle de acesso (`ACS`) | Validação de origem, bloqueio de tradução e de E/S; com roteamento direto entre portas, também os redirecionamentos | Controle de saída ponto a ponto |
| Endereços | Todo pedido de dispositivo passa pela IOMMU; pedido de configuração vindo de um dispositivo é recusado | Acesso de um dispositivo à memória de outro; mensagens do fabricante entre portas, usadas pela gerência |
| Ordem e coerência | Regras de ordem do PCIe, sem violar atributos da memória | Ordem relaxada e por identificador; coerência em hardware mesmo com `No Snoop` |
| Interrupções | `MSI`; o sinal `INTx` não pode existir | `MSI-X` em dispositivos com funções virtuais |
| Erros | `AER`, contenção da porta (`DPC`) e controles `RP PIO` nas portas; coletor de eventos quando dispositivos integrados reportam erros; a configuração da porta se mantém quando o enlace cai | `AER` em dispositivos integrados |
| Registradores do fabricante | Só nas estruturas próprias para eles, e o sistema não depende deles | |
| Dispositivos integrados | Sem espaço de E/S; `ATS` quando o sistema precisa invalidar a cache de tradução; registro básico de erros | Base de memória em qualquer endereço de 64 bits; alocação fixa (`EA`) só neles |
| Relógio entre dispositivos (`PTM`) | | Opcional; quando existe, com 64 bits, resolução ao menos igual à de `time` e visível ao sistema |

### 3.4. Erros, qualidade de serviço e desempenho

| Assunto | Regra |
| :--- | :--- |
| Nível de `RAS` | Livre; são recomendados códigos de correção em caches e memória, varredura periódica e a marca de dado envenenado |
| Dado envenenado rumo a quem não o trata | Obrigatório reportar erro crítico em vez de entregar o dado sem a marca |
| `RERI` | Recomendado; quando existe, cada registro liga a sinalização por gravidade, sobrevive ao reset de `RAS` e conta erros corrigidos com aviso de estouro |
| `CBQRI` | Recomendado nas caches grandes compartilhadas, no controlador de memória e na IOMMU |
| Com `CBQRI` | Obrigatório `srmcfg` nos harts, 16 `RCID` e 32 `MCID` ou mais, a mesma quantidade em todos os controladores e contadores que não estouram lidos a 1 Hz |
| Contadores | Recomendados em caches (consultas e faltas de leitura e de escrita), memória e PCIe (banda) e na latência média de leitura |

### 3.5. Gerência e segurança

| Obrigatório | Recomendado |
| :--- | :--- |
| Raiz de confiança em hardware | Uma pista PCIe (geração 3 ou mais) até o `BMC`, IPMI sobre I2C e uma UART de console |
| | Redfish, PLDM, MCTP, IPMI e SPDM, os protocolos de gerência e de atestação |
| | Cifra do enlace PCIe (`IDE`) e da DRAM, com chave temporária de 256 bits ou mais, em módulos certificados |
| | Interface para um TPM 2.0 |

## 4. Periféricos

| Item | Regra |
| :--- | :--- |
| UART | Compatível com 16550 ou PL011, com interrupção, controle de fluxo e 115200 baud |
| Relógio de tempo real | Obrigatório, com bateria |
| TPM 2.0 | Obrigatório pela plataforma |
| USB e SATA | Opcionais; se existirem, `XHCI` e `AHCI` com 64 bits |

Essas regras são da plataforma de servidor. Sozinhas, a *Server SoC* só recomenda a interface para o `TPM` e a `BRS` admite sistema sem relógio de tempo real.

## 5. Firmware e boot<sup>[3](#nota-3)</sup>

| Termo | Significado |
| :--- | :--- |
| `BRS` | *Boot and Runtime Services*, a norma RISC-V do que o firmware oferece ao sistema |
| `CPPC` | Controle de desempenho dos processadores em colaboração entre o sistema e a plataforma |
| `UEFI` | Interface entre o firmware e o sistema operacional, que carrega o sistema e oferece serviços em execução |
| `ACPI` | Tabelas com que o firmware descreve o hardware; `AML` é o código dentro delas |
| `SMBIOS` | Tabelas de inventário para a gerência |
| `DT` | *Device tree*, a outra forma de descrever o hardware |
| `TPM` | Componente que guarda chaves e medições do boot |

### 5.1. Receitas

A norma define duas receitas, ambas para firmware e sistema de 64 bits. A meta é a `BRS-I`; a `BRS-B` é opcional e serve a sistemas feitos para um hardware específico.

| Item | `BRS-I` | `BRS-B` |
| :--- | :--- | :--- |
| Perfil mínimo | `RVA20S64` | `RVA20S64` |
| `UEFI` | 2.10 ou mais nova | *EBBR* 2.1.0 ou mais nova, o perfil de boot para embarcados |
| `ACPI` | 6.6 ou mais nova | Opcional |
| `DT` | Opcional, e só sem descrever hardware | Opcional; `ACPI` ou `DT`, nunca os dois |
| `SBI` | 2.0 ou mais nova | 2.0 ou mais nova |
| `SMBIOS` | 3.7.0 ou mais nova | Opcional |

A plataforma de servidor pede a `SBI` 3.0 com `DBTR` e, com erros tratados, `SSE`. A receita exige a `HSM`, a `TIME` sem `Sstc`, a `sPI` e a `RFNC` sem `IMSIC`, a `PMU` sem `Sscsrind` e `Ssccfg`, e a `DBCN` quando a tabela de console aponta para a SBI.

### 5.2. UEFI<sup>[4](#nota-4)</sup>

| Assunto | Regra |
| :--- | :--- |
| Modo | 64 bits, em modo supervisor; pode começar em modo máquina |
| Memória | Atributo padrão `write-back`, tabela de páginas com mapeamento identidade e o protocolo de atributos de memória; `SMBIOS` em memória de serviços de execução; as proteções exigidas pela autoridade certificadora UEFI |
| Perfis declarados | O da própria `UEFI` e, só quem cumpre tudo, o da `BRS` 1.0 |
| Harts secundários | Desligados antes do evento de prontidão para o boot |
| Hart de boot | O protocolo `RISCV_EFI_BOOT_PROTOCOL` entrega o seu número ao carregador, antes de `ExitBootServices()` |
| PCIe | Toda raiz inicializada e todo recurso atribuído, mesmo no boot por outro dispositivo |
| Vídeo | Com o protocolo gráfico, o *framebuffer* acessível direto (recomendado) |
| Reset | `ResetSystem()` implementado, e o sistema o usa no lugar da SBI |
| Variáveis | Persistem entre resets e são gravadas sem ajuda do sistema |
| Sem relógio de tempo real | Com outra fonte de hora, `GetTime()` funciona e `SetTime()` responde que não suporta |
| Relógio num barramento do sistema | Depois de `ExitBootServices()` as duas funções de hora deixam de funcionar |
| Com `TPM` | Protocolo EFI do *Trusted Computing Group* |
| Com *secure boot* | 128 KiB ou mais para variáveis, tamanho máximo de variável de 64 KiB ou mais, listas `db` e `dbx` com escrita autenticada contra retrocesso |
| Atualização pelo próprio hart | Opcional; quando existe, por cápsula, no formato do protocolo de gerência de firmware, com a tabela `ESRT` das imagens |
| Plataforma de servidor | Imagens e atualizações assinadas, com chaves que o dono troca antes do bloqueio, e serviços compatíveis com `Zicfilp` |

A conformidade com a especificação de inicialização da plataforma (*PI*) é opcional.

### 5.3. ACPI

| Tabela | Quando |
| :--- | :--- |
| `RSDP`, `XSDT`, `FADT`, `DSDT` | Sempre |
| `MADT` | Sempre, com uma entrada por hart e o `PLIC` ou o `APLIC` |
| `RHCT` | Sempre, com a ISA, as caches e a MMU |
| `PPTT` | Sempre, com a topologia dos processadores, mesmo simples |
| `SPCR` | Console serial, sem vídeo disponível ao carregador; revisão 4 ou mais nova |
| `MCFG` | Só para PCIe compatível com `ECAM` |
| `SSDT` | Opcional |
| `RIMT` | Com IOMMU |
| `TPM2` | Com TPM |
| `SRAT`, `SLIT` | Com memória não uniforme (`NUMA`) |
| `BERT`, `EINJ`, `ERST`, `HEST` | Com a interface de erros de plataforma `APEI` |

| Regra | Especificação |
| :--- | :--- |
| 64 bits | Sem `RSDT`, e campos de endereço de 32 bits em zero |
| Modo | *Hardware-reduced*, sem `FACS` |
| UART 16550 | Tipo de interface `0x12`, dispositivo `RSCV0003` e as propriedades `clock-frequency`, `reg-offset`, `reg-shift`, `reg-io-width` e `fifo-size` |
| Raiz PCIe | Identificadores padrão `PNP0A08` e `PNP0A03`, sem desvio detectado por fora; sem faixas de E/S e sem os métodos `_PRS` e `_SRS` (recomendado) |
| Controladores de interrupção | Todo `PLIC` ou `APLIC` da `MADT` também no *namespace*, com `_GSB` |
| Harts | Um objeto por hart sob `\_SB` |
| Energia | Estados ociosos em `_LPI`; desempenho controlado pelo sistema em `CPPC` |
| Relógio num barramento do sistema | Dispositivo de hora e alarme (`TAD`) com `_GRT`, `_SRT` e `_GCP`, que funciona sem *driver* do fabricante |

| Identificador | Dispositivo |
| :--- | :--- |
| `RSCV0001` | `PLIC` |
| `RSCV0002` | `APLIC` |
| `RSCV0003` | UART compatível com 16550 |
| `RSCV0004` | IOMMU como dispositivo de plataforma |
| `RSCV0005` | Caixa de mensagens `MPXY` |
| `RSCV0006` | Controlador de `MSI` do sistema do `RPMI` |

O console inicial pode ser uma 16550, uma PL011 ou o console da SBI (tipos `0x12`, `0x03` e `0x15`).

### 5.4. SMBIOS

| Estrutura | Regra |
| :--- | :--- |
| Tipo 04, processador | Obrigatória; o processador é o pacote físico, com o código do fabricante e a versão |
| Tipo 44, dados do processador | Obrigatória por hart, com o número do hart, `mvendorid`, `marchid` e `mimpid` |
| Tipos 38, 42 e 43 | Obrigatórias com IPMI, com interface Redfish e com TPM, nesta ordem |
| Tipos 02, 08, 13, 39, 41 e 45 | Recomendadas: placa, conectores, idioma do BIOS, fontes, dispositivos integrados e inventário de firmware |

### 5.5. Valores de energia (`FFH`)<sup>[5](#nota-5)</sup>

O *Functional Fixed Hardware* define como um descritor de recurso do `ACPI` aponta para algo da RISC-V. O descritor usa o espaço de endereço `0x7F`, com 64 bits, e os 4 bits mais altos dizem o tipo: 0 nenhum, 1 um identificador da SBI e 2 um CSR.

| Objeto | Endereço | Efeito |
| :--- | :--- | :--- |
| `_LPI` | `0x0000000000000000` | Entra em repouso com `WFI` |
| `_LPI` | Tipo 1 e o tipo de suspensão da `HSM` | Suspende o hart pela SBI |
| `_CPC` | Tipo 1 e o número do registrador `CPPC` da SBI | Lê ou escreve pela SBI |
| `_CPC` | Tipo 2 e o número do CSR | Lê ou escreve o CSR |

Em cada estado ocioso, o bit 0 das marcas de contexto perdido diz que o temporizador do hart se perde.

## 6. Gerência de plataforma (`RPMI`)<sup>[6](#nota-6)</sup>

O *RISC-V Platform Management Interface* é a conversa por mensagens entre os processadores de aplicação e um microcontrolador de plataforma, que cuida de energia, relógios e erros. O `RPMI` é opcional.

| Parte | Regra |
| :--- | :--- |
| Transporte | Memória compartilhada, não cacheável, em *little-endian*, descrita por `DT` ou `ACPI` |
| Filas | Pedido do processador e resposta são obrigatórias; pedido e aviso do microcontrolador, com a sua resposta, são opcionais |
| Posições | Potência de dois, com 64 bytes ou mais, mais uma de início e outra de fim da fila |
| Campainha (opcional) | Escrita num registrador de 32 bits na ida; interrupção por fio ou `MSI` na volta |
| Canal rápido (opcional) | Memória exclusiva de um serviço, sem cabeçalho |
| Mensagem | Cabeçalho de 8 bytes (tipo, serviço, grupo, marca e tamanho) e dados em múltiplos de 4 bytes; pedido com ou sem resposta, resposta e aviso |
| Avisos | Desligados até o processador assinar cada evento |

Um *grupo de serviços* junta as funções de um assunto. O grupo base é obrigatório, os demais são opcionais, e um grupo presente implementa todos os seus serviços.

| Grupo | Número | O que faz | Quem chama |
| :--- | :--- | :--- | :--- |
| `BASE` | `0x0001` | Versão e grupos presentes | máquina e supervisor |
| `SYSTEM_MSI` | `0x0002` | `MSI` para eventos do sistema | máquina e supervisor |
| `SYSTEM_RESET` | `0x0003` | Desligar e reiniciar | máquina |
| `SYSTEM_SUSPEND` | `0x0004` | Suspender o sistema | máquina |
| `HART_STATE_MANAGEMENT` | `0x0005` | Ligar, parar e suspender harts | máquina |
| `CPPC` | `0x0006` | Desempenho dos harts | máquina e supervisor |
| `VOLTAGE` | `0x0007` | Domínios de tensão | máquina e supervisor |
| `CLOCK` | `0x0008` | Relógios e taxas | máquina e supervisor |
| `DEVICE_POWER` | `0x0009` | Energia de dispositivos | máquina e supervisor |
| `PERFORMANCE` | `0x000A` | Níveis de desempenho de aceleradores e harts | máquina e supervisor |
| `MANAGEMENT_MODE` | `0x000B` | Serviços num ambiente seguro do firmware | máquina e supervisor |
| `RAS_AGENT` | `0x000C` | Lista as fontes de erro e as descreve | máquina e supervisor |
| `REQUEST_FORWARD` | `0x000D` | Repassa pedidos de outra partição | máquina e supervisor |

O supervisor alcança o `RPMI` por transporte próprio ou pela extensão `MPXY` da SBI, em que o firmware repassa as mensagens. A `MPXY` usa uma memória compartilhada por hart, de 4096 bytes ou mais, e um canal por grupo de serviços, sem os grupos `BASE` e `CPPC` nem os restritos ao modo máquina. O supervisor lê os atributos do canal e recebe os avisos por consulta, por `MSI` ou por evento da `SSE`. Cada função é oferecida pela `MPXY` ou por uma extensão própria da SBI, nunca pelas duas.

## 7. Qualidade de serviço (`CBQRI` e `RQSC`)<sup>[7](#nota-7)</sup><sup>[8](#nota-8)</sup>

O *Capacity and Bandwidth Controller QoS Register Interface* são registradores mapeados em memória nos controladores de cache e de memória. Cada pedido à memória leva um `RCID`, que escolhe a cota, e um `MCID`, que escolhe o contador.

| Item | Regra |
| :--- | :--- |
| Origem no hart | O CSR `srmcfg` da `Ssqosid`; com `Smstateen`, o bit 55 de `mstateen0` controla o acesso |
| Origem no dispositivo | Extensão da IOMMU: capacidade `QOSID`, registrador `iommu_qosid` e os campos `RCID` e `MCID` do contexto do dispositivo |
| Tipo de acesso | Dado (0) e código (1), com cotas separadas opcionais |
| Contador efetivo | O próprio `MCID`, ou o `RCID` junto de até 12 bits dele |
| Acesso | Registradores alinhados a 8 bytes, lidos com 4 ou 8 bytes, em *little-endian*; recurso ausente lê zero |
| Operações | Escrita no registrador de controle, espera do bit `BUSY` e leitura do campo `STATUS` |
| Reset | Toda a capacidade e toda a banda com o `RCID` 0 |
| Capacidade | Blocos por máscara (por exemplo, vias da cache), limite de unidades e esvaziamento opcionais, e contador de ocupação |
| Banda | Blocos reservados por `RCID`, cuja soma não passa do máximo, peso de 0 a 255 para a sobra (0 é limite rígido) e contadores de bytes lidos e escritos |

O *RISC-V Quality of Service Controllers Table* (`RQSC`) é a tabela `ACPI` que descreve esses controladores ao sistema.

| Campo | Conteúdo |
| :--- | :--- |
| Controlador | Capacidade ou banda, endereço dos registradores, número de `RCID` e de `MCID` (ao menos um deles) e a marca de cota zero |
| Recurso | Cache (identificador da `PPTT`), faixa de memória (domínio da `SRAT`), cache do lado da memória, dispositivo `ACPI` ou PCIe |
| Banda por bloco | Bytes por segundo de cada bloco, calculados pelo firmware |

Controladores que dividem um recurso recebem a mesma configuração.

## 8. Passos e portões

O portão `PSRV.N` é o critério de pronto do passo SRV.N, e `F11` é o portão da fase 11. O passo SRV.4 usa o `Ssqosid` do passo 9.0 ([09-SEGURANCA-E-VIRTUALIZACAO.md](09-SEGURANCA-E-VIRTUALIZACAO.md)). Todo bloco novo deve manter a certificação ACT4 (Sail) e o fluxo ASIC verdes no CI.

### 8.1. Passo SRV.0: Conferir o processador

Um perfil de servidor no Tools que exige tudo da seção 2.

- **Parâmetros:** perfil de servidor
- **Depende de:** F11
- **Repositórios:** Tools, Core
- **Pronto quando (PSRV.0):** O Tools recusa a configuração que não tiver um item

### 8.2. Passo SRV.1: Tempo e interrupções

`time` em nanossegundos, `IMSIC` e `APLIC` como na seção 3.1.

- **Parâmetros:** `INT_CONTROLLER = APLIC_IMSIC`; o relógio da plataforma tem de ser de 100 MHz ou mais, conferido no pacote de configuração e no Tools
- **Depende de:** PSRV.0
- **Repositórios:** Core, Peripherals, Platform, Tools
- **Pronto quando (PSRV.1):** O Linux mede o tempo certo, também depois do repouso de um hart, e recebe cada interrupção externa como mensagem

### 8.3. Passo SRV.2: IOMMU de servidor

Os periféricos com DMA e as portas PCIe atrás da IOMMU, com as exceções e os mínimos da seção 3.2.

- **Parâmetros:** `SOC_IOMMU`, `IOMMU_DDT_LEVELS = 3`; mais de uma hierarquia PCIe exige três níveis, conferido no pacote de configuração e no Tools
- **Depende de:** PSRV.1
- **Repositórios:** Peripherals, Platform, Tools
- **Pronto quando (PSRV.2):** Depois do reset nenhum periférico faz DMA, e ligada a IOMMU nenhum deles alcança a memória sem tradução

### 8.4. Passo SRV.3: Raiz PCIe

Configuração, memória, controle de acesso, interrupções e erros, conforme a seção 3.3.

- **Parâmetros:** `SOC_PCIE`, que exige `SOC_IOMMU` e `INT_CONTROLLER = APLIC_IMSIC`, conferido no pacote de configuração e no Tools
- **Depende de:** PSRV.2
- **Repositórios:** Peripherals, Platform, Tools
- **Pronto quando (PSRV.3):** O Linux enumera um dispositivo no modelo de simulação, e o acesso a uma função ausente ou a um enlace caído devolve tudo em 1 sem travar

### 8.5. Passo SRV.4: Erros, qualidade de serviço e contadores

`RERI`, controladores `CBQRI` nas caches, no controlador de memória e na IOMMU, e contadores do SoC.

- **Parâmetros:** `SOC_RERI`, `SOC_CBQRI`, `QOS_RCIDS` (16 ou mais) e `QOS_MCIDS` (32 ou mais); `SOC_CBQRI` exige `ISA_SSQOSID` e `MEM_L2`, conferido no pacote de configuração e no Tools
- **Depende de:** PSRV.3 e P9.0
- **Repositórios:** Core, Memory, Peripherals, Platform, Tools
- **Pronto quando (PSRV.4):** Um erro injetado é registrado, um dado envenenado enviado a quem não o trata gera erro crítico, um `RCID` limitado ocupa só os seus blocos e os contadores são lidos

### 8.6. Passo SRV.5: Periféricos de servidor

UART 16550, relógio de tempo real e TPM.

- **Parâmetros:** `UART_MODEL = NS16550`, `SOC_RTC`, `SOC_TPM`
- **Depende de:** PSRV.1
- **Repositórios:** Peripherals, Platform, Tools
- **Pronto quando (PSRV.5):** Os *drivers* padrão do Linux os reconhecem

### 8.7. Passo SRV.6: Firmware padrão

`UEFI`, com o `RISCV_EFI_BOOT_PROTOCOL`, `ACPI`, `SMBIOS` e `SBI`, o bastante para o primeiro boot da receita `BRS-I`.

- **Parâmetros:** receita `BRS-I`
- **Depende de:** PSRV.3 e PSRV.5
- **Repositórios:** Tools, Insper-RISC-V
- **Pronto quando (PSRV.6):** Uma distribuição Linux sem modificação dá boot por `UEFI`, e o sistema encontra cada dispositivo atrás da IOMMU pela `RIMT`

A `RIMT` (*RISC-V IO Mapping Table*)<sup>[9](#nota-9)</sup> é a tabela `ACPI` que diz ao sistema quais dispositivos estão atrás de qual IOMMU. Ela é obrigatória no perfil de servidor, e o firmware a gera a partir do `platform.yaml`.

| Nó | O que descreve |
| :--- | :--- |
| IOMMU | Se é dispositivo de plataforma ou PCIe, o endereço dos registradores e as linhas de interrupção, com modo e polaridade |
| Raiz PCIe | Segmento, suporte a `ATS` e `PRI`, e o mapa de identificadores |
| Dispositivo de plataforma | Caminho do objeto no namespace `ACPI` e o mapa de identificadores |

Cada entrada do mapa leva uma faixa de identificadores de origem a uma faixa de `device_id` de uma IOMMU. O identificador de um dispositivo PCIe é o seu barramento, dispositivo e função, e um intervalo pertence a uma só IOMMU.

### 8.8. Passo SRV.7: Segurança

Raiz de confiança, ciclo de vida, boot seguro e atualização assinada.

- **Parâmetros:** `SOC_ROT`
- **Depende de:** PSRV.6
- **Repositórios:** Platform, Peripherals, Tools
- **Pronto quando (PSRV.7):** Imagem sem assinatura válida não roda

### 8.9. Passo SRV.8: Gerência

Controlador de gerência e console fora de banda, com as ligações recomendadas da seção 3.5.

- **Parâmetros:** nenhum novo
- **Depende de:** PSRV.6
- **Repositórios:** Platform, Tools
- **Pronto quando (PSRV.8):** O console funciona com o sistema parado

### 8.10. Passo SRV.9: Demonstração

A plataforma inteira junta.

- **Parâmetros:** todos os acima
- **Depende de:** PSRV.4, PSRV.7, PSRV.8, PSRV.10, PSRV.11 e PSRV.14
- **Repositórios:** Insper-RISC-V, Tests
- **Pronto quando (PSRV.9):** Os testes de conformidade disponíveis passam

### 8.11. Passo SRV.10: ACPI e SMBIOS completos

Todas as tabelas, regras, objetos `AML` e estruturas das seções 5.3 e 5.4, geradas a partir do `platform.yaml`.

- **Parâmetros:** os do `platform.yaml`; tabela de um bloco só existe com o bloco ligado, conferido no Tools
- **Depende de:** PSRV.6
- **Repositórios:** Tools, Insper-RISC-V
- **Pronto quando (PSRV.10):** O `iasl` e o `dmidecode` leem cada tabela e estrutura sem erro, e o Linux configura cada dispositivo só por elas

### 8.12. Passo SRV.11: Serviços do UEFI, *secure boot* e atualização

As regras de memória, serviços de execução, segurança e atualização por cápsula da seção 5.2.

- **Parâmetros:** `SOC_TPM` e `SOC_RTC`; o *secure boot* exige 128 KiB de armazenamento persistente, conferido no Tools
- **Depende de:** PSRV.6
- **Repositórios:** Tools, Insper-RISC-V
- **Pronto quando (PSRV.11):** Uma variável sobrevive ao reset, uma cápsula atualiza o firmware e aparece na `ESRT`, e as listas `db` e `dbx` recusam escrita sem assinatura

### 8.13. Passo SRV.12: Microcontrolador de plataforma, `RPMI`, `CPPC` e `MPXY`

Um núcleo pequeno do projeto como microcontrolador, o transporte, o grupo base e os grupos da seção 6 que a plataforma tiver, e as extensões obrigatórias `MPXY` e `CPPC` da SBI.

- **Parâmetros:** `SOC_RPMI`; cada grupo ligado exige o bloco que ele controla, conferido no pacote de configuração e no Tools
- **Depende de:** PSRV.6
- **Repositórios:** Platform, Peripherals, Tools, Insper-RISC-V
- **Pronto quando (PSRV.12):** o Linux fala com o microcontrolador por um canal `MPXY`, ajusta desempenho via `CPPC`, muda a taxa de um relógio e reinicia o sistema

### 8.14. Passo SRV.13: Energia pelo `ACPI` (`FFH`)

Os objetos `_LPI` e `_CPC` com os valores da seção 5.5, incluindo estados ociosos em `_LPI` e desempenho via `CPPC`.

- **Parâmetros:** nenhum novo; `_LPI` por `HSM` exige o passo 9.15, e `_CPC` por SBI exige a `CPPC`
- **Depende de:** PSRV.10, P9.15 e PSRV.12
- **Repositórios:** Tools, Insper-RISC-V
- **Pronto quando (PSRV.13):** o Linux entra nos estados ociosos descritos e muda o desempenho de um hart com `CPPC`

### 8.15. Passo SRV.14: Qualidade de serviço para o sistema (`RQSC`)

A tabela `RQSC` da seção 7, gerada a partir do `platform.yaml`.

- **Parâmetros:** `SOC_CBQRI`, `QOS_RCIDS`, `QOS_MCIDS`; o número publicado é o do hardware, conferido no Tools
- **Depende de:** PSRV.4 e PSRV.10
- **Repositórios:** Tools, Insper-RISC-V
- **Pronto quando (PSRV.14):** O Linux descobre os controladores pela tabela e limita a cache de um processo

## 9. Fechamento (portão FSRV)

A etapa de servidor fecha quando o hardware e o software passam. O que cabe na FPGA é provado na placa, e o que depende de PCIe, TPM e raiz de confiança fica em simulação, emulação e fluxo ASIC.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | Cada área do SoC, com os blocos ligados juntos | Placa para os blocos que couberem; simulação, emulação e, se houver, ASIC para o resto |
| Firmware | As regras de firmware, gerência e qualidade de serviço dos blocos presentes | Boot de uma distribuição e leitura das tabelas na emulação |
| C | Um serviço que usa disco, rede e threads sobre uma distribuição sem modificação | Na emulação, depurado no GDB |
| C++ | O mesmo programa | Na emulação, depurado no GDB |
| Rust | O mesmo programa | Na emulação, depurado no `rust-gdb` |

Os três programas dão o mesmo resultado e ficam versionados no repositório de testes, rodando no CI. As regras de cada linguagem estão em [TOOLCHAIN.md](TOOLCHAIN.md).

## 10. Infra

| O que falta | Opções | Recomendação |
| :--- | :--- | :--- |
| Biblioteca e referência do `RPMI` | `libRPMI` com o QEMU; implementação própria | `libRPMI` |
| Suporte do Linux ao `CBQRI` pela `RQSC` | Série de *patches* do `resctrl`, a conferir | Conferir antes do passo SRV.14 |
| Conferir as tabelas | `acpica-tools`; `dmidecode`; *Firmware Test Suite* | As três, a conferir o que cobrem da `BRS` |
| Firmware `UEFI` e tabelas | EDK2; `acpica-tools` (`iasl`); U-Boot com `UEFI` | EDK2 |
| Referência de plataforma | QEMU, máquina RISC-V com `AIA`, PCIe e IOMMU, a conferir | QEMU |
| Verificação de PCIe | `cocotbext-pcie`; IP comercial | `cocotbext-pcie` |
| Raiz de confiança | OpenTitan; Caliptra | Avaliar as duas como IP externo |

## 11. Notas

1. <a id="nota-1"></a>[*RISC-V Server Platform Specification* 1.0](https://docs.riscv.org/reference/server-platform/_attachments/riscv-server-platform.pdf).
2. <a id="nota-2"></a>[*RISC-V Server SoC Specification* 1.0](https://docs.riscv.org/reference/server-soc/_attachments/riscv-server-soc.pdf), capítulo 2.
3. <a id="nota-3"></a>[*RISC-V Boot and Runtime Services* 1.0](https://docs.riscv.org/reference/brs/_attachments/riscv-brs-spec.pdf). Receitas no capítulo 2, `SBI` no 4, `UEFI` no 5, `ACPI` no 6, `SMBIOS` no 7 e orientação no 8. A extensão `SBI` está em [03-LINUX-RV32.md](03-LINUX-RV32.md), seção 4.
4. <a id="nota-4"></a>[*RISC-V UEFI Protocol* 1.0.0](https://docs.riscv.org/reference/uefi/_attachments/RISCV_UEFI_PROTOCOL-spec.pdf), capítulo 3.
5. <a id="nota-5"></a>[*RISC-V Functional Fixed Hardware* 1.0.1](https://docs.riscv.org/reference/acpi-ffh/_attachments/riscv-ffh.pdf), capítulos 2 e 3.
6. <a id="nota-6"></a>[*RISC-V Platform Management Interface* 1.0](https://docs.riscv.org/reference/rpmi/_attachments/riscv-rpmi.pdf). Transporte no capítulo 2, mensagens no 3, grupos no 4 e `MPXY` no 5.
7. <a id="nota-7"></a>[*RISC-V Capacity and Bandwidth QoS Register Interface* 1.0](https://docs.riscv.org/reference/cbqri/_attachments/riscv-cbqri.pdf). Identificadores no capítulo 2, capacidade no 3, banda no 4 e IOMMU no 5.
8. <a id="nota-8"></a>[*RISC-V Quality of Service Controllers Table* 1.0.0](https://docs.riscv.org/reference/rqsc/_attachments/riscv-rqsc.pdf), capítulo 2.
9. <a id="nota-9"></a>[*RISC-V IO Mapping Table*](https://docs.riscv.org/reference/acpi-rimt/_attachments/rimt-spec.pdf). Estrutura e nós no capítulo 2, exemplos no 3.

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
