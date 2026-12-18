# Métricas de Fluxo

Lead time, cycle time e throughput do Nexus medidos em **horas de trabalho ativo**, não em dias corridos. O projeto foi construído em momentos espaçados (de maio a setembro de 2026 quase não houve desenvolvimento), e dias corridos misturam espera com trabalho. As horas vêm do mesmo modelo de sessões da página [[Esforço e Planejamento]].

**Conversão para dias**: 1 dia = **8 h de trabalho ativo** (dia útil). No ritmo real do projeto, um dia com trabalho teve em média 2,2 h; para saber quantos dias de calendário cabem uma estimativa nesse ritmo, divida as horas por 2,2.

## Definições

| Métrica | Começa | Termina | Unidade |
|---|---|---|---|
| **Lead time até o merge** | início do dia em que a SPEC foi aprovada | merge do PR de código na `main` | horas ativas → dias de 8 h |
| **Lead time total** | início do dia em que a SPEC foi aprovada | fim do dia da última validação (inclusive testes manuais) | horas ativas → dias de 8 h |
| **Esforço** | horas atribuídas à própria SPEC | — | horas ativas |
| **Eficiência de fluxo** | esforço ÷ lead time total | — | % |
| **Cycle time do PR** | PR aberto | PR mesclado | horas ativas |
| **Throughput** | SPECs entregues ÷ horas da release | — | SPECs por dia de 8 h |

Horas ativas entre dois momentos = soma das sessões de trabalho do projeto (de qualquer feature) que caem no intervalo. Por isso o lead time de uma SPEC pode ser maior que o esforço dela: inclui o trabalho em outras frentes feito enquanto ela esperava.

## Resumo

| Indicador | SPEC-001 a 009 (bloco) | SPEC-010 a 019 (uma por vez) |
|---|---|---|
| Lead time até o merge (mediana) | 19,6 h = **2,5 dias** | 3,1 h = **0,4 dia** |
| Lead time total (mediana) | 24,2 h = **3,0 dias** | 11,0 h = **1,4 dia** |
| Lead time total (faixa) | 20,5 a 25,9 h | 4,1 a 26,9 h |
| Cycle time do PR (mediana, todos os 28) | 0,2 h ativa (corrido: 0,9 h) | — |
| Throughput do projeto | **2,5 SPECs por dia de 8 h** (19 SPECs em 60,6 h) | — |

Em dias corridos, as mesmas SPECs-010 a 019 mostravam até 48 dias de lead time. Em horas ativas, o maior é 26,9 h (3,4 dias de 8 h): a diferença é calendário sem trabalho.

## Lead time por SPEC

| SPEC | Release | Até o merge (h) | Total (h) | Total (dias de 8 h) | Esforço (h) | Eficiência | Dias corridos (total) |
|---|---|---:|---:|---:|---:|---:|---:|
| SPEC-001 | v2.0.0 | 21,4 | 25,9 | 3,2 | 0,3 | * | 19 |
| SPEC-002 | v2.0.0 | 21,4 | 25,9 | 3,2 | 0,6 | * | 19 |
| SPEC-003 | v2.0.0 | 21,4 | 25,9 | 3,2 | 0,4 | * | 19 |
| SPEC-004 | v2.0.0 | 21,4 | 25,9 | 3,2 | 0,5 | * | 19 |
| SPEC-005 | v2.0.0 | 19,6 | 24,2 | 3,0 | 0,5 | * | 18 |
| SPEC-006 | v2.0.0 | 19,6 | 24,2 | 3,0 | 0,5 | * | 18 |
| SPEC-007 | v2.0.0 | 16,0 | 20,5 | 2,6 | 0,4 | * | 12 |
| SPEC-008 | v2.0.0 | 16,0 | 20,5 | 2,6 | 0,4 | * | 12 |
| SPEC-009 | v2.0.0 | 16,0 | 20,5 | 2,6 | 0,5 | * | 12 |
| SPEC-010 | v2.1.0 | 1,5 | 26,9 | 3,4 | 1,4 | 5% | 48 |
| SPEC-011 | v2.1.0 | 1,8 | 4,1 | 0,5 | 2,2 | 54% | 2 |
| SPEC-012 | v2.1.0 | 2,2 | 5,9 | 0,7 | 0,6 | 10% | 2 |
| SPEC-013 | v2.1.0 | 5,6 | 26,1 | 3,3 | 6,0 | 23% | 48 |
| SPEC-014 | v2.1.0 | 2,5 | 4,2 | 0,5 | 0,8 | 19% | 1 |
| SPEC-015 | v2.1.0 | 3,8 | 18,7 | 2,3 | 0,4 | 2% | 45 |
| SPEC-016 | v2.1.0 | 4,6 | 6,7 | 0,8 | 2,1 | 31% | 2 |
| SPEC-017 | v2.1.0 | 2,4 | 14,5 | 1,8 | 1,6 | 11% | 44 |
| SPEC-018 | v2.2.0 | 5,2 | 15,3 | 1,9 | 5,4 | 35% | 45 |
| SPEC-019 | v2.3.0 | 4,4 | 7,5 | 0,9 | 2,9 | 39% | 3 |
| SPEC-020 | v2.4.0 | 4,7 | 4,7 | 0,6 | 3,1 † | 66% | 1 |
| SPEC-021 | v2.4.0 | 2,6 | 2,6 | 0,3 | 2,6 ‡ | 100% | 1 |

‡ Horas de relógio da sessão (issue #60); a rodada de validação no Docker rodou sozinha à noite, fora das horas ativas, por isso a eficiência sai 100%. O modelo de commits dá 2,0 h.

† Horas de relógio da sessão registradas na issue #72; o modelo de commits dá 1,0 h (ver [[Esforço e Planejamento]]). O lead time vem do modelo de sessões, como nas outras linhas.

\* SPEC-001 a 009 foram desenvolvidas como um bloco (PR #1): o esforço individual não é separável, e a eficiência só faz sentido para o bloco todo.

```mermaid
xychart-beta
    title "Lead time total em horas ativas (SPEC-010 a 019)"
    x-axis ["010", "011", "012", "013", "014", "015", "016", "017", "018", "019"]
    y-axis "Horas ativas" 0 --> 30
    bar [26.9, 4.1, 5.9, 26.1, 4.2, 18.7, 6.7, 14.5, 15.3, 7.5]
    bar [1.5, 1.8, 2.2, 5.6, 2.5, 3.8, 4.6, 2.4, 5.2, 4.4]
```

Barra maior: lead time total; barra menor: lead time até o merge. A distância entre as duas é a espera pela validação.

```mermaid
xychart-beta
    title "Mesmo lead time em dias corridos"
    x-axis ["010", "011", "012", "013", "014", "015", "016", "017", "018", "019"]
    y-axis "Dias corridos" 0 --> 50
    bar [48, 2, 2, 48, 1, 45, 2, 44, 45, 3]
```

## Por release e por porte

| Release | SPECs | Horas da release | Throughput (SPECs por dia de 8 h) | Lead time até o merge (mediana) | Lead time total (mediana) |
|---|---:|---:|---:|---|---|
| v2.0.0 | 9 | 22,6 | 3,2 | 19,6 h (2,5 dias) | 24,2 h (3,0 dias) |
| v2.1.0 | 8 | 17,9 | 3,6 | 2,5 h (0,3 dia) | 10,6 h (1,3 dia) |
| v2.2.0 | 1 | 7,8 | 1,0 | 5,2 h (0,7 dia) | 15,3 h (1,9 dia) |
| v2.3.0 | 1 | 7,5 | 1,1 | 4,4 h (0,6 dia) | 7,5 h (0,9 dia) |

```mermaid
xychart-beta
    title "Throughput por release (SPECs por dia de 8 h)"
    x-axis ["v2.0.0", "v2.1.0", "v2.2.0", "v2.3.0"]
    y-axis "SPECs / 8 h" 0 --> 4
    bar [3.2, 3.6, 1.0, 1.1]
```

| Porte (SPEC-010 a 019) | SPECs | Lead time até o merge (mediana) | Lead time total (mediana) |
|---|---:|---|---|
| P | 3 | 3,8 h (0,5 dia) | 7,5 h (0,9 dia) |
| M | 5 | 2,4 h (0,3 dia) | 6,7 h (0,8 dia) |
| G | 2 | 5,4 h (0,7 dia) | 20,7 h (2,6 dias) |

## Cycle time dos PRs

Mediana de **0,2 h ativa** (13 min) entre abrir e mesclar; 85% dos PRs em até 0,7 h; o maior, PR #17 (SPEC-018), teve 4,6 h ativas, embora tenha ficado 13 dias aberto. O PR quase não espera revisão: o tempo é gasto antes de abri-lo.

## Leitura

- **O trabalho flui rápido; a validação espera.** Nas SPECs-010 a 019, o código chegou à `main` em 3,1 h ativas (mediana). As que deixaram testes manuais para depois (010, 013, 015, 017, 018) acumularam de 14 a 27 h ativas de outras frentes antes de fechar, com eficiência de fluxo entre 2% e 35%.
- **Em dias de 8 h**, uma SPEC pequena ou média sai em menos de 1 dia; uma grande, em 2 a 3 dias, se a validação não ficar para depois.
- **A SPEC-022 validou cada um dos 6 PRs antes do merge**, mas os PRs empilhados #86 a #90 foram mesclados nas branches de base, e não em `main`. O código chegou a `main` por um PR a mais (#92), sem mudança. Lição: em PR empilhado, mudar a base para `main` antes de cada merge.
- **A SPEC-023 validou em duas rodadas antes do merge.** A rodada 1 acusou queda de fidelidade num item da avaliação e três falhas do Playwright; a rodada 2 mostrou que eram ruído do juiz LLM e instabilidade do login, e o merge saiu no mesmo dia, sem correção depois.
- **A SPEC-024 também validou antes do merge** (mutação e unitários na branch), com merge no dia seguinte por decisão do autor. Como as horas ativas só têm o mínimo comprovado (2,9 h), ela fica fora da tabela acima.
- **A SPEC-021 repetiu o padrão:** validada antes do merge, de novo sem espera entre o merge e a validação. Fez 10 CTs em 2,6 h, abaixo das 6,3 h estimadas: refatoração com os testes já existentes como rede custa menos que funcionalidade nova.
- **A SPEC-020 foi a primeira com validação antes do merge.** O lead time total ficou igual ao lead time até o merge (4,7 h ativas, mesmo dia): não houve espera pela validação, que era a maior perda das SPECs 010 a 019. Uma SPEC só não confirma a tendência; o indicador será acompanhado nas SPECs 021 a 024.
- **Throughput de 2,5 SPECs por dia de 8 h** vale para SPECs do tamanho das que o Nexus teve. Para planejar uma release: horas estimadas (0,36 h por CT × 1,75) ÷ 8 = dias de trabalho; ÷ 2,2 = dias de calendário no ritmo atual.

## Método

- **Sessões**: commits do repositório e da wiki e reflog do computador do autor, agrupados com intervalo de 30 a 45 min e 15 a 30 min antes do primeiro evento (as quatro combinações dão a faixa; o valor central é a média). Totais idênticos aos de [[Esforço e Planejamento]].
- **Datas**: aprovação e validação vêm da própria SPEC (precisão de dia); merge e abertura dos PRs vêm do GitHub (precisão de segundo). Aprovação conta do início do dia; validação, até o fim do dia.
- **Limitações**: o trabalho sem commit nem evento não aparece, então os valores são um piso; a aprovação no dia inclui o tempo de escrever a SPEC naquele dia.
- **Daqui em diante**: o quadro [Nexus — Roadmap](https://github.com/users/cleitonsm/projects/5) guarda os campos de lead time e a aba Insights mostra os gráficos; ao fechar cada SPEC, registre as horas e as datas na issue.
