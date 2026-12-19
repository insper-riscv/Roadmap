# Fase 8: vários harts na plataforma

## 1. O formato

O `platform.yaml` descreve hoje um núcleo só, na seção `core`. A seção `cores` passa a listar grupos, e cada grupo gera `count` instâncias iguais.

```yaml
cores:
  - name: app
    kind: cpu
    count: 2
    type: 32
    base: I
    extensions: [M, A, Zicsr, Interrupts]
  - name: tensor
    kind: tpu
    count: 1
    type: 32
    base: I
    extensions: [M, F, D, V, Zicsr, Interrupts, Zvvm]
    tpu: {dim: 4, vlen: 128}
  - name: graphics
    kind: gpu
    count: 1
    type: 32
    base: I
    extensions: [M, Zicsr]
    gpu: {lanes: 4, warps: 1}
    window: {base: 0x40000000, size: 64K}
```

Um arquivo com a seção `core` continua valendo e significa um grupo `cpu` com `count: 1`.

Os tipos `gpu` e `tpu` dependem da [trilha da GPU](TRILHA-GPU.md) e da [fase 12](12-TPU.md).

## 2. O que é um hart<sup>[1](#nota-1)</sup>

Um *hart* é uma thread de hardware da RISC-V, com PC e registradores próprios.

| Grupo | É hart | Como o software o vê |
| :--- | :--- | :--- |
| `cpu` | sim | Executa o seu próprio fluxo, com `mhartid` próprio |
| `tpu` | sim | Um hart que também tem as instruções vetoriais e de matriz |
| `gpu` | não | Um dispositivo, com janela de registradores e linha de interrupção |

Os harts são numerados na ordem da lista, a partir de zero. A GPU tem threads próprias, que não entram nessa numeração.

## 3. O que o hardware precisa ter<sup>[2](#nota-2)</sup>

| Item | Motivo |
| :--- | :--- |
| `mhartid` com valor por instância | Hoje o CSR lê zero |
| CLINT (temporizador e interrupções de software) com `msip` e `mtimecmp` por hart | Acordar e temporizar cada um |
| PLIC (controlador das interrupções externas) com um contexto por hart | Entregar interrupção a quem a trata |
| Árbitro de memória entre núcleos | Todos usam a mesma memória de dados |
| Extensão `A` (fases 2 e 5) | Travas e operações atômicas entre harts |
| Coerência, ou cache de dados desligada | Um hart precisa enxergar o que o outro escreveu |
| Boot por hart | O hart 0 inicializa e os outros esperam uma interrupção de software |

## 4. O que o Tools valida

- Mais de um hart exige `A`.
- Mais de um hart com cache de dados exige coerência.
- A soma das instâncias precisa caber na placa.
- Cada `window` e cada linha de interrupção é única.

## 5. Caches L2 e L3

As duas são unificadas, guardando instruções e dados juntos. A separação em I e D fica só na L1.

| Nível | Quem usa | Parâmetros |
| :--- | :--- | :--- |
| L2 | Um hart ou um grupo | `MEM_L2` (padrão `false`) e `MEM_L2_BITS` |
| L3 | Todos os harts e aceleradores | `MEM_L3` (padrão `false`) e `MEM_L3_BITS` |

| Escolha | Exige | Motivo |
| :--- | :--- | :--- |
| `MEM_L2` | `MEM_BUS` igual a `AXI4` | As faces da cache são AXI4 |
| `MEM_L3` | `MEM_L2` | O terceiro nível fica abaixo do segundo |

Cada exigência tem verificação no pacote de configuração e no Tools, assim como o tamanho: potência de dois, linha igual à da L1 e nível de baixo maior que o de cima.

A L2 compartilhada é também o ponto de coerência entre os harts. A forma de manter as L1 coerentes é definida no passo 8.3.

Na DE0-CV o SoC já usa de 76 % a 94 % dos blocos de memória, então L2 fica para a DE2-115 ou ASIC, e a L3 (obrigatória no passo 8.5, não opcional) é validada em simulação e no fluxo ASIC quando não couber nos blocos de memória da FPGA.

## 6. Testes de ordenação

Os testes *litmus* são programas pequenos em que nenhum resultado proibido pelo modelo de memória pode aparecer. Com um hart eles passam sem provar nada, então cada teste desta fase roda com dois harts ou mais e registra os resultados vistos.

## 7. Passos e portões

O portão `PN.M` é o critério de pronto do passo N.M. Uma decisão citada por número é uma escolha que o usuário aprova antes do passo; a lista está em [FASES-E-PORTOES.md](FASES-E-PORTOES.md). O ACT4 é a suíte oficial de testes de arquitetura validada contra o Sail (`sail_riscv_sim`) no `Certification` (em teste unitário por extensão e integrado), o Spike atua na regressão rápida e `herd7`/`litmus7` provam a ordenação entre harts. Todo bloco novo deve manter o fluxo ASIC verde no CI.

### 7.1. Passo 8.0: Formato da plataforma

Lê `cores` e continua aceitando `core`.

- **Parâmetros:** `count`, `kind = cpu`, `gpu` ou `tpu`
- **Depende de:** F7
- **Repositórios:** Tools
- **Pronto quando (P8.0):** Plataformas atuais geram arquivos idênticos

### 7.2. Passo 8.1: Hardware de vários harts

`mhartid`, CLINT, PLIC, árbitro e o acesso exclusivo entre harts, ainda sem cache de dados.

- **Parâmetros:** `mhartid` de 0 a N-1
- **Depende de:** P8.0
- **Repositórios:** Core, Insper-RISC-V, Peripherals, Platform
- **Pronto quando (P8.1):** Dois harts sem cache de dados. Cada teste *litmus* com mais de um hart mostra os resultados permitidos e nenhum proibido, e a mesma suíte falha num hardware de teste com a barreira retirada de propósito

### 7.3. Passo 8.2: Software de vários harts

Boot e biblioteca. Sob Linux, o hart de boot liga os outros pela extensão `HSM` da SBI, e as interrupções entre harts e as `FENCE` remotas usam as extensões `sPI` e `RFNC`, com a máscara de harts. No `FreeRTOS`, habilita o modo SMP (`configNUMBER_OF_CORES > 1`, exigindo `A`) para escalonar tarefas e threads POSIX em mais de um hart.

- **Parâmetros:** hart 0 inicializa; `configNUMBER_OF_CORES > 1` no `FreeRTOS`
- **Depende de:** P8.1
- **Repositórios:** Tools, Insper-RISC-V, FreeRTOS
- **Pronto quando (P8.2):** Trabalho repartido na placa, o `FreeRTOS` SMP com threads POSIX executa em mais de um hart, e o Linux SMP dá boot com mais de um hart

### 7.4. Passo 8.3: L2, coerência, `RVWMO` e `Ztso`

Cache unificada L2 e coerência, provando a ordem de memória e as atômicas entre harts tanto em `RVWMO` (`ISA_ZTSO = false`) quanto em `Ztso` (`ISA_ZTSO = true`, obrigatório nos três perfis da fase 1).

- **Parâmetros:** `MEM_L2`, `MEM_L2_BITS`, `ISA_ZTSO`
- **Depende de:** P8.2
- **Repositórios:** Core, Memory, Platform, Tools, Certification
- **Pronto quando (P8.3):** com caches, com e sem L2, cada teste *litmus* com mais de um hart mostra apenas resultados permitidos nos modos `RVWMO` (`ISA_ZTSO = false`) e `Ztso` (`ISA_ZTSO = true`, sem nenhum resultado que o `Ztso` proíbe), a mesma suíte falha num hardware de teste com a barreira retirada de propósito, e o fluxo ASIC passa

### 7.5. Passo 8.4: Threads de hardware

Vários harts no mesmo núcleo, repartindo as unidades de execução.

- **Parâmetros:** `HARTS_PER_CORE`
- **Depende de:** P8.2
- **Repositórios:** Core, Peripherals, Platform, Tools
- **Pronto quando (P8.4):** testes *litmus* (em `RVWMO` e `Ztso`) e de interrupção passam com duas threads por núcleo, e com uma o núcleo é o de antes

### 7.6. Passo 8.5: Cache L3

Terceiro nível de cache compartilhado abaixo da L2 (obrigatório, não opcional), com a mesma coerência e propagação de `cbo.*` e barreiras. Como a L3 pode exceder os blocos de memória disponíveis nas FPGAs do laboratório, sua validação ocorre em simulação e no fluxo ASIC.

- **Parâmetros:** `MEM_L3`, `MEM_L3_BITS` (exige `MEM_L2`)
- **Depende de:** P8.3
- **Repositórios:** Memory, Platform, Tools
- **Pronto quando (P8.5):** com L3 ligada, testes de coerência e *litmus* (`RVWMO` e `Ztso`) passam em simulação e o fluxo ASIC passa; com `MEM_L3 = false`, o resultado é idêntico ao anterior

## 8. Fechamento da fase (portão F8)

A fase só termina quando o hardware e o software passam. A seguinte começa depois do F8.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | Coerência, testes *litmus* em `RVWMO` e `Ztso`, L2, L3 (em simulação e ASIC), threads de hardware, `FreeRTOS` SMP e Linux SMP, e o trace de dois harts separado pelo funil | Testes por instrução, ACT4 (Sail, unitário e integrado), `litmus7`, comparação com o Spike, fluxo ASIC, simulação e placa |
| C | Programa com threads (`pthread.h` e `threads.h`) em paralelo real em vários harts, no Linux SMP, no `FreeRTOS` SMP e sem sistema operacional | Simulação e placa, depurado no GDB |
| C++ | O mesmo programa, com `std::thread` no Linux SMP e no `FreeRTOS` SMP | Simulação e placa, depurado no GDB |
| Rust | O mesmo programa, com `std::thread` no Linux SMP e *wrapper* no `FreeRTOS` SMP | Simulação e placa, depurado no `rust-gdb` |

Os três programas dão o mesmo resultado e ficam versionados no repositório de testes, rodando no CI. As regras de cada linguagem estão em [TOOLCHAIN.md](TOOLCHAIN.md).

## 9. Infra

| O que falta | Opções | Recomendação |
| :--- | :--- | :--- |
| Testes de vários harts | `herd7` e `litmus7`; testes SMP do Linux | `litmus7` na placa |
| Simulação com muitos núcleos | NVC; Verilator sobre o Verilog gerado | A que for escolhida na fase 10 |

## 10. Notas

1. <a id="nota-1"></a>[Manual RISC-V, volume II (privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-privileged.pdf), edição 20260120, seções 3.1.5 (`mhartid`) e 3.1.9 (`mip` e `mie`); [volume I](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), capítulos 18 (`RVWMO`) e 19 (`Ztso`).
2. <a id="nota-2"></a>[*RISC-V PLIC*](https://docs.riscv.org/reference/plic/_attachments/riscv-plic.pdf), [NEORV32](https://github.com/stnolting/neorv32) (`DUAL_CORE_EN`) e manuais Terasic [DE0-CV](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=139&No=921) e [DE2-115](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=139&No=502). Ver [REFERENCIAS.md](REFERENCIAS.md).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
