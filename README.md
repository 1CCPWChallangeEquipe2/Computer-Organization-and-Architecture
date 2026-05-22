# ⚡ ChargeGrid Intelligence — Contador de kWh por Sessão

> **EV Challenge 2026 | FIAP × GoodWe | Sprint 1 — Arquitetura de Computadores Sustentável**

---

## 👥 Integrantes

| Nome | RM |
|---|---|
| Arthur Micarelli Domingos | 571476 |
| Enzo Yudi de Oliveira Hino | 570173 |
| Felipe Elze da Silva | 572024 |
| Henrique Eduardo da Silva | 571803 |
| Inaldo Pereira Freitas | 569672 |

---

## 🔍 Problema

Eletropostos comerciais não registram com precisão a energia entregue por sessão de recarga. Sem esse dado:

- Não é possível cobrar o usuário de forma justa e proporcional ao consumo real
- Não há como calcular o impacto de energia renovável utilizada em cada sessão
- O operador perde visibilidade sobre o uso da infraestrutura de recarga

Além disso, a maioria dos sistemas de eletropostos utiliza **software de alto nível e hardware genérico**, gerando:

- Consumo desnecessário de energia computacional
- Baixa eficiência no processamento (autenticação, controle de carga, leitura de sensores)
- Desperdício de recursos que poderiam ser executados em microcontroladores de baixo consumo

> **Problema central:** Como medir e registrar o consumo de energia de cada sessão de recarga de forma precisa e com o menor custo computacional possível?

---

## 💡 Justificativa

Usar software de alto nível (Python, Node.js) para acumular e registrar Wh gera overhead desnecessário em vários níveis:

- **Nível de instruções:** uma operação simples em Python percorre ~2.000 instruções (runtime, SO, bibliotecas). Em Assembly x86, a mesma operação usa menos de 20 instruções diretas.
- **Nível de hardware:** um script Python exige um Raspberry Pi (~3.500 mW). O mesmo firmware em Assembly roda num microcontrolador de ~45 mW — redução de 98,7% no consumo.
- **Nível de latência:** software de alto nível leva ~100 ms para ler um sensor. Assembly opera em menos de 1 ms — resposta em tempo real para controle de carga.
- **Nível de custo:** hardware para rodar Python custa R$ 200–500. Um microcontrolador para rodar Assembly custa menos de R$ 15.

Em escala — 100 eletropostos operando 24h por dia — a diferença entre Assembly e Python representa mais de **3.000 kWh economizados por ano** só em computação, sem alterar nada no hardware de carga elétrica.

---

## 🛠️ Proposta de Solução

Firmware em Assembly x86 (NASM) que simula o comportamento de um microcontrolador embarcado no eletroposto, realizando:

| Etapa | O que faz | Instrução principal |
|---|---|---|
| 1 — Ler potência | Carrega valor de W do array de leituras via endereçamento indexado | `mov eax, [potencias + ebx * 4]` |
| 2 — Converter W→Wh | Divide W por 3600 via instrução `div` nativa do x86 | `div ecx` (ecx = 3600) |
| 3 — Acumular | Soma Wh ao total da sessão diretamente na memória | `add [total_wh], eax` |
| 4 — Exibir | Imprime ciclo, potência, consumo individual e acumulado via syscall | `int 0x80` (syscall write) |

---

## 🖥️ Arquitetura Utilizada

### x86 (32 bits) — CISC — NASM

A arquitetura x86 em Assembly puro oferece controle total sobre registradores, pilha e chamadas de sistema. Sem SO, sem runtime, sem overhead.

| Conceito | Aplicação no código |
|---|---|
| **Registradores** | `eax`, `ebx`, `ecx`, `edx` usados diretamente para cálculo e I/O — sem variáveis intermediárias |
| **Divisão nativa (CISC)** | Instrução `div ecx` divide `eax` por 3600 em 1 instrução — em RISC precisaria de subtração repetida |
| **Pilha (stack)** | `push eax` / `pop eax` para preservar consumo individual entre chamadas de impressão |
| **Syscalls Linux** | `int 0x80` para escrita no console — sem biblioteca padrão, sem overhead de runtime |
| **Endereçamento indexado** | `[potencias + ebx * 4]` percorre o array de potências sem loop extra |

### Pipeline e Ciclos de Clock

O x86 moderno executa instruções em pipeline — várias instruções em estágios simultâneos (fetch, decode, execute, write-back). O código foi escrito para minimizar dependências de dados entre instruções consecutivas, reduzindo bolhas no pipeline:

- `xor edx, edx` antes do `div` é mais curto e mais rápido que `mov edx, 0` — gera opcode menor, menor pressão no cache de instruções
- O uso de `[esp]` para ler sem remover da pilha evita uma instrução extra de `push` antes do `print_int`
- Cada ciclo do loop principal usa um número mínimo de instruções — menos ciclos de clock por iteração

### Cache de Instruções

O firmware inteiro cabe em poucos kilobytes — bem abaixo do cache L1 de qualquer microcontrolador moderno. Isso significa que, uma vez carregado, o código roda inteiramente do cache, sem acesso à memória principal. Em hardware embarcado, isso se traduz diretamente em menor consumo por ciclo.

### CISC vs RISC — Por que x86 aqui?

| | x86 (CISC) | MIPS/RISC-V (RISC) |
|---|---|---|
| Divisão inteira | 1 instrução `div` | Implementação manual (subtrações) |
| Tamanho do código | Menor (instruções ricas) | Maior (mais instruções simples) |
| Pressão no cache | Menor | Maior |
| Disponibilidade de simuladores | Alta (OnlineGDB, DOSBOX) | Alta (MARS, Ripes) |

Para este firmware, a instrução `div` nativa do x86 é o ponto central da solução — o que torna CISC vantajoso neste caso específico.

---

## 💻 Código Assembly — Trecho Principal

```nasm
; Cálculo de energia com divisão inteira e arredondamento para cima
mov eax, [potencias + ebx * 4]  ; carrega potência do ciclo (endereçamento indexado)
xor edx, edx                     ; zera parte alta do dividendo (mais rápido que mov edx, 0)
mov ecx, 3600
div ecx                          ; eax = Wh deste ciclo, edx = resto

cmp edx, 0                       ; verifica se há resto
je  .sem_resto
inc eax                          ; arredonda para cima (garante que não subestima consumo)

.sem_resto:
push eax                         ; salva consumo individual na pilha
add [total_wh], eax              ; acumula no total da sessão

; ...imprime ciclo, potência...

mov eax, [esp]                   ; lê consumo do topo da pilha sem remover
call print_int                   ; imprime consumo individual

; ...imprime acumulado...

pop eax                          ; limpa pilha antes do próximo ciclo
inc ebx                          ; avança no array de potências
inc edi                          ; incrementa contador de ciclos
jmp loop_principal
```

---

## ▶️ Como Rodar

1. Acesse **https://www.onlinegdb.com/**
2. Selecione a linguagem **Assembly (x86, NASM)**
3. Cole o conteúdo do arquivo `chanllange.txt`
4. Clique em **Run**

### Saída esperada (valores reais do código)

```
=== ChargeGrid Intelligence ===
Iniciando sessao de recarga...

Ciclo 1 | Potencia: 7000 W | Consumo: 2 Wh | Acumulado: 2 Wh
Ciclo 2 | Potencia: 6500 W | Consumo: 2 Wh | Acumulado: 4 Wh
Ciclo 3 | Potencia: 6000 W | Consumo: 2 Wh | Acumulado: 6 Wh
Ciclo 4 | Potencia: 5500 W | Consumo: 2 Wh | Acumulado: 8 Wh
Ciclo 5 | Potencia: 4000 W | Consumo: 2 Wh | Acumulado: 10 Wh

--- Sessao encerrada ---
Total consumido: 10 Wh
================================
```

---

## 📈 Impactos Esperados

- **Registro preciso** de energia por sessão → base para cobrança justa por kWh consumido
- **Consumo individual por ciclo** → permite identificar variações de potência em tempo real
- **Base para smart charging** → o acumulador alimenta algoritmos de peak shaving e priorização solar
- **Baixo custo computacional** → lógica que roda em microcontrolador (< R$ 15), sem SO
- **Escalabilidade** → 100 postos operando com Assembly consomem ~39 kWh/ano em computação vs ~3.066 kWh com software comum

---

## 🌱 Relação com Sustentabilidade e Energias Renováveis

- Saber o kWh exato consumido por sessão permite cruzar com dados de geração solar do inversor GoodWe
- Com esse dado, o operador sabe **quanto da recarga veio de energia limpa** — essencial para relatórios de ESG
- A escolha de Assembly reduz o consumo computacional da solução: **menos instruções → menos ciclos de clock → menos energia → menos CO₂**
- O firmware cabe inteiro no cache L1 do microcontrolador — sem acesso à RAM externa, menos energia por ciclo
- A eficiência do código embarcado é o **primeiro elo da cadeia de sustentabilidade** do eletroposto

| Impacto | Com software comum | Com Assembly x86 |
|---|---|---|
| Consumo computacional | ~3.500 mW | ~45 mW (−98,7%) |
| Custo de hardware | R$ 200–500 | < R$ 15 |
| Latência de leitura | ~100 ms | < 1 ms |
| Energia computacional/ano (100 postos) | ~3.066 kWh | ~39 kWh |

> **Código enxuto → menos instruções → menos ciclos de clock → menos energia consumida → menos CO₂**

---

## 📁 Arquivos do Repositório

```
chargegrid-intelligence/
├── chanllange.txt   # Firmware em Assembly x86 (NASM) — código-fonte principal
└── README.md        # Este documento
```

---

*ChargeGrid Intelligence — EV Challenge 2026 | FIAP × GoodWe | Sprint 1*
