# Esforço e Planejamento

Quanto tempo de trabalho efetivo o Nexus levou, como esse tempo se dividiu entre as entregas e qual parâmetro usar para estimar as próximas evoluções.

> **Hora efetiva** = hora de sessão de trabalho ativa no projeto, do autor ou da IA sob a condução dele. Dias sem desenvolvimento não contam.

## Resumo

| Indicador | Valor |
|---|---|
| **Horas efetivas do projeto** | **≈ 61 h** (faixa de 47 a 72 h) |
| Dias com trabalho | 28, em 228 dias de calendário (30/04 a 13/12/2026) |
| Média por dia trabalhado | ≈ 2,2 h |
| Mês mais intenso | outubro/2026: ≈ 44 h (72% do total) |
| Parâmetro de estimativa | **0,36 h por caso de teste (CT)** da SPEC, × 1,75 para a entrega completa |

O número é uma **estimativa calibrada**, apresentada com faixa. A seção "Método" explica de onde vem e o que ele não enxerga.

## Por release

| Release | Conteúdo | Horas (faixa) |
|---|---|---|
| v1.0.0 | MVP | 4,8 (3,4 a 5,7) |
| v2.0.0 | SPEC-001 a 009, RAG Enterprise | 22,6 (16,2 a 28,2) |
| v2.1.0 | SPEC-010 a 017 e campanha final (`rc1` a `rc9`) | 17,9 (14,4 a 21,7) |
| v2.2.0 | SPEC-018 e Nexus DevOps | 7,8 (6,6 a 8,9) |
| v2.3.0 | SPEC-019 e validações de dezembro | 7,5 (6,4 a 8,4) |

## Por feature

| Feature | Horas | Faixa | % |
|---|---:|---|---:|
| RAG Enterprise, parte comum (plano, testes, validação) | 10,8 | 8,1 a 13,0 | 18% |
| Campanha de validação final | 9,1 | 6,4 a 11,7 | 15% |
| SPEC-013 Chaves de LLM e parâmetros por assistente | 6,0 | 4,9 a 6,9 | 10% |
| SPEC-018 Resumidor de documentos | 5,4 | 4,9 a 5,9 | 9% |
| MVP | 5,3 | 3,8 a 6,3 | 9% |
| Gestão e documentação (wiki) | 4,1 | 2,7 a 5,7 | 7% |
| SPEC-019 Norma fora da base, redação antiga e ADCT | 2,9 | 2,7 a 3,2 | 5% |
| SPEC-011 Tema de login do Keycloak | 2,2 | 1,9 a 2,4 | 4% |
| SPEC-016 Acesso rápido na tela inicial | 2,1 | 1,7 a 2,5 | 3% |
| Nexus DevOps (ADR 0015) | 2,0 | 1,5 a 2,3 | 3% |
| SPEC-017 Edição do assistente | 1,6 | 1,1 a 1,9 | 3% |
| SPEC-010 Navegação e menu Administração | 1,4 | 1,1 a 1,6 | 2% |
| Infra e manutenção | 1,1 | 0,8 a 1,3 | 2% |
| SPEC-014 Exclusão de assistente | 0,8 | 0,5 a 1,0 | 1% |
| Gestão de riscos e requisitos | 0,8 | 0,5 a 1,0 | 1% |
| SPEC-012 Dispositivos normativos | 0,6 | 0,5 a 0,8 | 1% |
| SPEC-015 Barra lateral compacta | 0,4 | 0,3 a 0,5 | 1% |
| SPEC-001 a 009 (marcadas individualmente) | 4,1 | 3,2 a 5,0 | 7% |

As SPEC-001 a 009 foram entregues juntas no PR #1: só os commits que citam a SPEC entram na linha dela, e o resto fica em "parte comum". Para comparar com as outras, a v2.0.0 deve ser lida como um bloco de cerca de 22 h para nove SPECs.

## Linha do tempo

| Mês | Horas | Dias com trabalho | O que aconteceu |
|---|---:|---:|---|
| abr/2026 | 3,6 | 1 | MVP |
| mai/2026 | 1,7 | 2 | Ajustes do MVP, v1.0.0 |
| jul/2026 | 0,8 | 2 | Gestão de riscos e requisitos |
| out/2026 | 43,9 | 17 | SPEC-001 a 017, campanha final, v2.0.0 e v2.1.0 |
| nov/2026 | 3,2 | 2 | SPEC-018 e Nexus DevOps |
| dez/2026 | 7,5 | 3 | Validações pendentes, SPEC-019, releases |

Dias mais longos: 20/10 (5,3 h, campanha final), 30/10 (4,6 h, resumidor), 28/10 e 27/10 (4,2 e 4,1 h) e 11/12 (4,1 h).

```mermaid
pie showData
    title Horas por release (valor central)
    "v1.0.0 MVP" : 4.8
    "v2.0.0 RAG Enterprise" : 22.6
    "v2.1.0 SPEC-010 a 017 + campanha" : 17.9
    "v2.2.0 Resumidor + DevOps" : 7.8
    "v2.3.0 SPEC-019 + validações" : 7.5
```

## Depois da v2.3.0

| Dia | Horas (faixa) | O que aconteceu |
|---|---:|---|
| 15/12/2026 | 4,7 (3,6 a 5,4) | Medição de manutenibilidade e plano de melhoria (PR #70), skills reorganizadas (PR #71), ADR 0015 aceita (PR #73) e SPEC-020 (PR #74) |
| 15–16/12/2026 | 2,0 (1,6 a 2,3) | SPEC-021 (PR #77); relógio da sessão: 2,6 h |
| 16/12/2026 | 2,9 (mínimo) | SPEC-024 (PR #79); relógio da sessão, só os blocos comprovados |
| 17/12/2026 | 4,2 | SPEC-023 (PR #82); relógio da sessão, das 09:41 às 13:52 |
| 17 e 18/12/2026 | 3,8 | SPEC-022 (PRs #85 a #90 e #92); sessão ativa, sem as 2 h de espera pelo autor |

**SPEC-020, primeiro teste do parâmetro no processo novo.** Estimada em **5,0 h** (8 CTs × 0,36 × 1,75, porte M); realizada em **3,1 h** de relógio da sessão (13:42 a 16:49), com a validação completa antes do merge. Pelo modelo de commits, a SPEC soma só 1,0 h (0,6 a 1,2): a mutação completa (18 min), as rodadas do CI e a análise do SonarQube não geram commit, e o modelo não as enxerga. É a limitação "tempo sem commit não aparece", descrita no Método. Por isso, a partir da SPEC-020, a issue registra as horas de relógio.

**SPEC-021, refatoração.** Estimada em **6,3 h** (10 CTs × 0,36 × 1,75, porte M); realizada em **2,6 h**. A diferença vem do tipo de trabalho: os testes do chat já existiam e não mudaram, e a maior parte do tempo foi mover código e conferir. Para refatoração com rede de testes pronta, o parâmetro de 0,36 h por CT superestima; vale acompanhar nas SPECs 022 a 024 antes de ajustar.

**SPEC-022, store por fatia.** Estimada em **5,7 h** (9 CTs × 0,36 × 1,75, porte M); realizadas **3,8 h** (−33%). A divisão foi mecânica, com um script que movia eventos, estado, efeitos e seletores de cada assunto, e o CI fez o papel dos testes locais. Quase metade do tempo (1,7 h) foi validação: 6 rodadas na pilha Docker, uma por PR. Lição para SPECs de refatoração com script: a conta por CT superestima o código, e o que pesa é o número de rodadas de validação.

**SPEC-023, refatoração de hotspots.** Estimada em **4,4 h** (7 CTs × 0,36 × 1,75, porte M); realizadas **4,2 h**. Metade do tempo (2,0 h) foi validação na pilha Docker, em duas rodadas: a segunda serviu para separar o ruído do juiz LLM de uma regressão real. Ao contrário das SPECs 021 e 024, a conta por CT acertou, porque a validação pesou mais que o código.

**SPEC-024, só testes.** Estimada em **5,0 h** (8 CTs × 0,36 × 1,75, porte M); registradas **2,9 h** como mínimo comprovado (10:16 a 11:55 e 18:20 a 19:30). O intervalo entre os blocos misturou a escrita dos testes com uma pausa da sessão e ficou fora da conta, então o real fica entre 2,9 h e a estimativa. Boa parte do tempo foi máquina: cada mutação completa de domínio e aplicação leva cerca de 20 minutos.

As horas de 15 e 16/12 ainda não entram nas tabelas acima, que vão até a v2.3.0. Elas passam a contar no fechamento da v2.4.0.

## Padrão para estimar as próximas evoluções

**Horas por caso de teste.** Nas features entregues com commits ao longo do trabalho (SPEC-010, 011, 013, 016, 018 e 019), a mediana é **0,36 h por CT** (de 0,17 a 0,49). O CT é um bom estimador porque é definido na SPEC, antes do código. Linhas de código variam demais (de 0,5 a 3,3 h por mil linhas): tela e tema custam mais por linha que backend.

**Custo fixo da entrega.** Do total, 43% não é de nenhuma feature específica: plano e testes comuns, campanha de validação, wiki, infra e gestão. Por isso a estimativa da entrega completa multiplica as horas da feature por **1,75**.

| Porte | Casos de teste | Horas da feature | Entrega completa (× 1,75) | Exemplos |
|---|---|---|---|---|
| **P** | até 6 | até 2,2 h | até 4 h | SPEC-011, 015, 019 |
| **M** | 7 a 10 | 2,5 a 3,6 h | 4,5 a 6,5 h | SPEC-010, 014, 016, 017 |
| **G** | 11 ou mais, ou com migração | 4 a 6 h | 7 a 10 h | SPEC-013, 018 |

**Como estimar uma nova SPEC**

1. Conte os casos de teste da estratégia de testes da SPEC.
2. Horas da feature ≈ 0,36 × CTs; entrega completa ≈ × 1,75.
3. Confira com a tabela de porte e com a SPEC parecida mais próxima (estimativa por analogia).
4. Registre na issue as horas **estimadas**; ao fechar, as **realizadas**. A cada release, recalcule a mediana: o parâmetro melhora com o uso.

## Método

**Fontes**

- **Commits do repositório** (252, sem os de merge) e **da wiki** (38): horário de cada um, PR e branch.
- **Reflog do Git** no computador do autor (338 eventos, de 06/10 a 13/12): checkouts, commits, rebases e merges.
- **Calibração**: os horários reais das sessões de 11 a 13/12/2026 (marcas da sessão de trabalho na nuvem e horários de arquivos alterados). O histórico local do Claude Code não tem sessões do Nexus, porque o projeto foi desenvolvido em sessões na nuvem.

**Cálculo**

1. Os eventos são agrupados em **sessões**: um intervalo de até 30 a 45 min sem evento continua a mesma sessão; um intervalo maior abre outra.
2. Dentro da sessão, conta o tempo entre eventos; cada sessão ganha de 15 a 30 min antes do primeiro evento, para o trabalho que precede o primeiro commit. É o método do *git-hours*, com os parâmetros ajustados para reproduzir os dias de calibração.
3. Cada commit pertence a uma feature (pelo PR, pela SPEC citada na mensagem ou pelo período). O tempo de cada trecho da sessão vai para a feature do commit que o encerra; eventos da wiki e do reflog herdam a feature do commit mais próximo na mesma sessão.
4. As quatro combinações aceitas dos parâmetros dão a faixa; o valor central é a média delas.

**Limitações**

- **Feature commitada de uma vez fica subestimada.** O trabalho antes do primeiro commit só aparece como 15 a 30 min. Exemplos: SPEC-012 (2 commits, 2 mil linhas de código), SPEC-014 e SPEC-015. Por isso essas ficam fora do cálculo do padrão.
- **Tempo sem commit nem evento não aparece**: leitura, conversa de planejamento e execuções longas no Docker. Na calibração, o modelo ficou perto do observado, mas o próprio observado é um piso. O total real tende a ficar na metade de cima da faixa.
- **Horas do autor e da IA não são separadas**: a medida é da sessão de trabalho.

**Para medir melhor daqui em diante**

- Registrar horas estimadas e realizadas em cada issue do [quadro do projeto](https://github.com/users/cleitonsm/projects/5).
- Commits menores e frequentes, com a SPEC no início da mensagem (`feat(spec-020): …`).
- Uma branch por SPEC, mesmo com PRs empilhados.

Dados e scripts da medição: `tmp/` no computador do autor (não versionados). Regras das validações: [[Validações|Validacoes]].
