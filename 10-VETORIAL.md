# Fase 10: extensão vetorial (V)

## 1. O que entra

A extensão `V` exige vetores de pelo menos 128 bits (`Zvl128b`) e o subconjunto `Zve64d`, que exige `D`. O ponto flutuante vem pronto da fase 6. A implementação passa primeiro pelo `Zve32x`, o subconjunto só de inteiros.

| Parâmetro | Liga | Significado | Padrão |
| :--- | :--- | :--- | :--- |
| `ISA_ZVE32X` | `ISA_ZICSR` | Vetor de inteiros com elementos de até 32 bits | `false` |
| `ISA_V` | `ISA_ZVE32X` e `ISA_D` | Vetor completo | `false` |
| `ISA_ZVFH`, `ISA_ZVFHMIN` | `Zve32f` e `ISA_ZFHMIN` (`Zvfh`); `Zve32f` (`Zvfhmin`) | Vetor em meia precisão | `false` |
| `ISA_ZVFBFMIN`, `ISA_ZVFBFWMA` | `Zve32f`; o `Zvfbfwma` exige também `ISA_ZFBFMIN` e `ISA_ZVFBFMIN` | Vetor em `BF16` | `false` |
| `ISA_ZVE32F`, `ISA_ZVE64X`, `ISA_ZVE64F`, `ISA_ZVE64D` | Cada um liga o anterior; `Zve32f` exige `F` e `Zve64d` exige `D` | Subconjuntos do passo 10.4 | `false` |
| `VLEN` | nenhum | Bits de cada registrador vetorial; o `V` exige 128 ou mais | 128 |

Cada linha tem verificação no pacote de configuração e no Tools.

## 2. O que o núcleo ganha<sup>[1](#nota-1)</sup>

| Parte | Conteúdo |
| :--- | :--- |
| Estado | 32 registradores de `VLEN` bits e os CSRs `vstart`, `vl`, `vtype`, `vlenb`, `vxrm`, `vxsat` e `vcsr` |
| Configuração | `vsetvli`, `vsetivli` e `vsetvl` |
| Memória | Acessos contíguos, com passo, indexados e por segmentos |
| Cálculo | Inteiros, ponto fixo, ponto flutuante, máscaras, reduções e permutações |
| Traps | Exceção precisa, com retomada pelo `vstart` |

A multiplicação e a divisão vetoriais usam os circuitos parametrizáveis (FPGA e ASIC) das fases 1 e 5, e o ponto flutuante vetorial usa as unidades da fase 6.

## 3. Valores

### 3.1. `vtype`

| Campo | Bits | Valores |
| :--- | :--- | :--- |
| `vlmul` | 2 a 0 | 0 = 1, 1 = 2, 2 = 4, 3 = 8, 5 = 1/8, 6 = 1/4, 7 = 1/2 |
| `vsew` | 5 a 3 | 0 = 8, 1 = 16, 2 = 32, 3 = 64 bits |
| `vta` | 6 | 0 mantém a cauda; 1, cada elemento mantém o valor ou recebe todos os bits em 1 |
| `vma` | 7 | o mesmo, para os elementos mascarados |
| `vill` | `XLEN - 1` | configuração inválida |

### 3.2. `vxrm`

| Valor | Arredondamento |
| :--- | :--- |
| 0 | `rnu` |
| 1 | `rne` |
| 2 | `rdn` |
| 3 | `rod` |

`mstatus.VS` usa os mesmos valores do `FS`: 0 desligado, 1 inicial, 2 limpo e 3 sujo.

### 3.3. Restrições

- Gravar zero ou outro valor nos elementos de cauda ou mascarados é ilegal. Manter sempre é uma implementação válida.
- `vlmul` = 4 e `vsew` de 4 a 7 são reservados. Os bits 8 a `XLEN - 2` do `vtype` são zero, e com `vill` = 1 os demais também.
- Os subconjuntos `Zve64*` não incluem `vmulh` nem `vsmul` com elementos de 64 bits, que o `V` inclui. Com `XLEN` = 32 não há índice de 64 bits.
- Loads e stores vetoriais usam os opcodes `LOAD-FP` e `STORE-FP`, e não o `OP-V`.

## 4. Passos e portões

O portão `PN.M` é o critério de pronto do passo N.M. Uma decisão citada por número é uma escolha que o usuário aprova antes do passo; a lista está em [FASES-E-PORTOES.md](FASES-E-PORTOES.md). O ACT4 é a suíte oficial de testes de arquitetura validada contra o Sail (`sail_riscv_sim`) no `Certification` (unitário por extensão nova `Zve*`/`V`/`Zvf*` e integrado no perfil completo), todo bloco novo deve manter o fluxo ASIC verde no CI, e o Spike atua na regressão rápida.

### 4.1. Passo 10.0: Estado vetorial

Constantes, CSRs e `vset*`.

- **Parâmetros:** `ISA_ZVE32X`, `VLEN`
- **Depende de:** F9, decisão 2
- **Repositórios:** Common-Components, Tools, Core
- **Pronto quando (P10.0):** `vset*` confere com o Spike

### 4.2. Passo 10.1: Acessos contíguos

Registradores vetoriais e loads e stores.

- **Parâmetros:** `VLEN = 128`
- **Depende de:** P10.0
- **Repositórios:** Core
- **Pronto quando (P10.1):** Cópia de blocos confere

### 4.3. Passo 10.2: Aritmética

Inteiros, máscaras, multiplicação, divisão e ponto fixo.

- **Parâmetros:** `vxrm` e `vxsat`
- **Depende de:** P10.1
- **Repositórios:** Core
- **Pronto quando (P10.2):** Testes em cada `MUL_IMPL`

### 4.4. Passo 10.3: Demais instruções

Reduções, permutações e outros acessos.

- **Parâmetros:** `ISA_ZVE32X` completo
- **Depende de:** P10.2
- **Repositórios:** Core
- **Pronto quando (P10.3):** Todo o `Zve32x`

### 4.5. Passo 10.4: 64 bits e float

Subconjuntos até o `Zve64d`.

- **Parâmetros:** `Zve32f`, `Zve64x`, `Zve64f`, `Zve64d`
- **Depende de:** P10.3
- **Repositórios:** Core
- **Pronto quando (P10.4):** Cada subconjunto confere

### 4.6. Passo 10.5: Zfbfmin

Conversões `BF16`.

- **Parâmetros:** `ISA_ZFBFMIN`
- **Depende de:** F9
- **Repositórios:** Core, Tools
- **Pronto quando (P10.5):** Conversões conferem

### 4.7. Passo 10.6: V completo

`Zvl128b`, meia precisão, `BF16`, trace de dados vetorial e o porte do FreeRTOS, que passa a salvar o estado vetorial.

- **Parâmetros:** `ISA_V`, `ISA_ZVFH`, `ZVFHMIN`, `ZVFBFMIN`, `ZVFBFWMA`
- **Depende de:** P10.4 e P10.5
- **Repositórios:** Tools, Certification, Core, FreeRTOS
- **Pronto quando (P10.6):** Testes de vetor, programa com intrínsecos, o trace de dados mostra os acessos vetoriais, e duas tarefas do FreeRTOS usam vetor sem se corromper

### 4.8. Passo 10.7: Síntese e placa

Mede o banco vetorial.

- **Parâmetros:** meta de 100 MHz
- **Depende de:** P10.6
- **Repositórios:** Insper-RISC-V
- **Pronto quando (P10.7):** ALMs, blocos, DSP e Fmax registrados

### 4.9. Passo 10.8: Intrínsecos de vetor em C e C++<sup>[2](#nota-2)</sup>

Confere que o compilador e a biblioteca das imagens atendem a especificação de intrínsecos 1.0. O cabeçalho é o `riscv_vector.h`, e a macro `__riscv_v_intrinsic` vale ao menos 1000000. Os nomes começam com `__riscv_` e carregam a largura do elemento, o agrupamento de registradores, a máscara e a política de cauda, que por padrão é agnóstica. Quais intrínsecos existem depende do `-march`; com `Zve32x`, por exemplo, não há elementos de 64 bits.

- **Parâmetros:** `-march` com `Zve*` ou `V`
- **Depende de:** P10.6
- **Repositórios:** Infra, Tools, Tests
- **Pronto quando (P10.8):** Uma amostra de cada família de intrínsecos, explícita e sobrecarregada, compila em C e C++ e dá no núcleo o mesmo resultado que no Spike

O passo 10.6 começa conferindo quais testes o ACT4 oferece. A GPU em modo SIMD, que usa estas instruções, é do passo G.10 da [trilha da GPU](TRILHA-GPU.md).

## 5. Fechamento da fase (portão F10)

A fase só termina quando o hardware e o software passam. A seguinte começa depois do F10. Em Rust, `asm!` enquanto não houver intrínsecos estáveis.

| Metade | O que se testa | Onde |
| :--- | :--- | :--- |
| Hardware | `vset*`, memória, aritmética, reduções e permutações em cada largura | Testes por instrução, ACT4 (Sail, unitário e integrado por extensão), `riscv-vector-tests`, Spike, fluxo ASIC, simulação e placa |
| C | Soma e produto escalar com intrínsecos RVV e com autovetorização | Simulação e placa, depurado no GDB |
| C++ | O mesmo programa | Simulação e placa, depurado no GDB |
| Rust | O mesmo programa | Simulação e placa, depurado no `rust-gdb` |

Os três programas dão o mesmo resultado e ficam versionados no repositório de testes, rodando no CI. As regras de cada linguagem estão em [TOOLCHAIN.md](TOOLCHAIN.md).

## 6. Infra

| O que falta | Opções | Recomendação |
| :--- | :--- | :--- |
| Variantes de biblioteca com `Zve*` e `V` | Novas variantes no GCC e na picolibc; só `-march` e intrínsecos | Uma variante por perfil testado |
| Testes de vetor | ACT4, se cobrir; `riscv-vector-tests` (CHIPS Alliance) | Conferir o ACT4 primeiro |
| Simulação de um projeto grande | GHDL (atual); NVC; Verilator sobre o Verilog gerado pelo GHDL | Medir NVC contra GHDL |

## 7. Notas

1. <a id="nota-1"></a>[Manual RISC-V, volume I (não privilegiado)](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf), edição 20260120, capítulos 25 (`BF16`) e 31 (`V`): seções 31.3 (modelo de programação), 31.6 (`vset*`), 31.7 (memória), 31.17 (exceções) e 31.18 (subconjuntos `Zve*`). Exemplos em assembly no apêndice C e a convenção de chamada do estado vetorial no apêndice D, que o próprio manual marca como não normativa.
2. <a id="nota-2"></a>[*RVV C Intrinsic Specification* 1.0](https://docs.riscv.org/reference/vector-c-intrinsics/_attachments/v-intrinsic-spec.pdf). Nomes no capítulo 6, tipos no 7, cuidados no 9. Ver [REFERENCIAS.md](REFERENCIAS.md).

---

Copyright 2026 Insper. Licenciado sob a [Apache License, Version 2.0](LICENSE).
