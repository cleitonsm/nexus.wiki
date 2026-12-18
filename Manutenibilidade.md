# Manutenibilidade

Quão fácil é mudar o Nexus sem quebrá-lo, medido pelas subcaracterísticas de manutenibilidade da **ISO/IEC 25010** (analisabilidade, modularidade, reusabilidade, testabilidade e modificabilidade) em três frentes: código, qualidade dos testes e processo.

| Onde | O quê |
|---|---|
| [`docs/qa/relatorios/manutenibilidade/`](https://github.com/cleitonsm/nexus/tree/main/docs/qa/relatorios/manutenibilidade) | Um relatório por release, comparado com o anterior |
| [`scripts/metrics/`](https://github.com/cleitonsm/nexus/tree/main/scripts/metrics) | Scripts de medição (README com os limites de cada métrica) |
| Job `maintainability` do CI | Medição de cada PR, com comentário e portão (SPEC-020) |
| Perfil `qualidade` do Compose | SonarQube local, para dívida técnica (ADR 0016) |
| Skill `measuring-nexus-maintainability` | Como medir e comparar, para o Claude Code e o Cursor |

## Linha de base (2026-12-15, v2.3.0)

**Em uma frase:** o código é simples por função e bem testado, as fronteiras da Clean Architecture se sustentam, e o ponto fraco estava no processo e em poucos arquivos centrais que concentram mudança e complexidade.

| Subcaracterística | Métrica | Valor |
|---|---|---|
| Analisabilidade | Complexidade ciclomática por função | backend: média 2,57, 25 de 1.486 funções acima de 10, nenhuma acima de 20; frontend: média 1,61, 3 acima de 10 |
| Analisabilidade | Índice de manutenibilidade (MI, 0 a 100) | backend 42,9 em média; 1 módulo abaixo de 10 (`repositories.py`, 3,5) |
| Modularidade | Violações de camada | backend: 2, as duas pelo `langgraph` na aplicação (exceção RNF-11); frontend: 2 |
| Reusabilidade | Duplicação | backend 2,19%; frontend 0,14% |
| Testabilidade | Cobertura de domínio + aplicação | **96,0%** |
| Testabilidade | Mutation score | domínio **78,8%**; aplicação **72,5%** |
| Modificabilidade | Entregas corrigidas depois do merge | **5 de 12 (42%)** |
| Dívida técnica | SonarQube (SQALE) | 185 min, nota A; duplicação 0,1%; 10 code smells, 6 bugs, 0 vulnerabilidades (primeira leitura, 2026-12-15) |

**Depois da SPEC-021 (16/12/2026):** violações de camada no backend 2 → **0**; `ChatWithAssistantUseCase` com WMC 98 → **36** e o arquivo com MI 14,4 → **43,7**; mutação dos módulos do chat 80,4% → **86,4%**; `infer_assistant.py`, que não tinha teste, com **86,4%**.

**Depois da SPEC-024 (17/12/2026):** mutação do domínio 78,8% → **92,4%** e da aplicação 74,3% → **88,3%** (metas 85% e 80%), cobertura 97,3%, só com testes. 316 dos mutantes mortos a mais vêm de um teste de regra (`frozen` e `slots` em todo dataclass, ADR 0002); os testes de fronteira mataram outros 97. Sem a regra, ficaria 83,4% e 76,3%. Cinco equivalentes aprovados pelo autor; o resultado não depende deles ([validação](https://github.com/cleitonsm/nexus/blob/main/docs/qa/relatorios/2026-12-16-spec-024/LEIAME.md)).

**Depois da SPEC-022 (18/12/2026):** a fatia NgRx única `nexus.*`, com 100 eventos, reducer de 869 linhas e effects de 906, virou 6 fatias por assunto (`ui`, `home`, `admin`, `documents`, `assistants` e `conversations`), cada uma com o serviço HTTP próprio. O frontend ficou com **0** violações de pasta (eram 2), **0** funções acima de ciclomática 10 ou cognitiva 15 (eram 3) e o maior arquivo da store com **322** linhas. Nenhuma tela, texto ou chamada HTTP mudou ([validação](https://github.com/cleitonsm/nexus/blob/main/docs/qa/relatorios/2026-12-17-spec-022-pr6/LEIAME.md)).

**Depois da SPEC-023 (17/12/2026):** os dois maiores hotspots do backend foram divididos sem mudar comportamento. `interfaces.py` virou `domain/ports/` com 5 módulos, e `repositories.py` virou 5 módulos por agregado. As 28 funções acima de ciclomática 10 ou cognitiva 15 caíram para 0, e o menor MI de módulo subiu de 3,5 para **11,1**. A duplicação da `api` caiu de 5,83% para **2,17%**; a da infraestrutura agora é medida sem as migrações, que não podem ser editadas, e ficou em 1,93%. A mutação ficou em 92,5% no domínio e 88,5% na aplicação ([validação](https://github.com/cleitonsm/nexus/blob/main/docs/qa/relatorios/2026-12-17-spec-023/LEIAME.md)).

Relatório completo: [`2026-12-15-7af9e11/resumo.md`](https://github.com/cleitonsm/nexus/blob/main/docs/qa/relatorios/manutenibilidade/2026-12-15-7af9e11/resumo.md).

### O que a medição mostrou

- **A violação de camada é antiga.** O `langgraph` na aplicação vem do MVP; nenhuma violação nova surgiu em 19 SPECs, e o domínio nunca importou framework. A SPEC-021 a eliminou: desde 16/12/2026 o backend tem zero violações.
- **Poucos arquivos concentram o risco.** `domain/interfaces.py`, `infrastructure/database/repositories.py`, a loja NgRx (`nexus.effects`, `nexus.reducer`) e o caso de uso do chat juntam muita mudança e muita complexidade.
- **A loja NgRx é única.** Os cinco arquivos dela mudam juntos em 81% a 97% dos commits: toda SPEC com tela mexe em todos.
- **Os limites quase não têm teste de fronteira.** O mutante que mais sobrevive troca uma constante (tamanho máximo, valor padrão).
- **O processo era o ponto fraco.** As correções depois do merge vieram todas de validação feita tarde, com até 46 dias de exposição.

## Medição contínua (SPEC-020)

Cada PR roda o job `maintainability`, que mede o código, compara com o último resultado da `main` e escreve **um** comentário no PR, atualizado a cada push. O comentário é escrito pelo próprio job, sem IA.

| Situação | O job |
|---|---|
| Violação de camada nova | **bloqueia** |
| Cobertura de domínio + aplicação abaixo de 80% | **bloqueia** |
| Função nova ou alterada com complexidade ciclomática acima de 20 | **bloqueia** |
| Ciclomática de 11 a 20, cognitiva acima de 15, MI baixo, duplicação subindo | comenta |
| Mutação dos módulos alterados abaixo da meta (85% domínio, 80% aplicação) | comenta |

Só regressões objetivas bloqueiam: o que já estava na linha de base não trava ninguém, e o que depende de julgamento fica no comentário. O job leva cerca de 2,5 minutos e usa só scripts próprios, sem dependência nova.

**A cada release**, o relatório de manutenibilidade é gerado e versionado, com a comparação com o anterior e a leitura do SonarQube (seção 4 da skill `measuring-nexus-maintainability`).

**SonarQube local** ([ADR 0016](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0016-sonarqube-como-perfil-opcional-de-qualidade.md)): fica fora do CI, num perfil opcional do Compose, acessível só em `127.0.0.1`. Para usar: crie um *User Token* em http://127.0.0.1:9000 e rode `SONAR_TOKEN=<token> scripts/metrics/sonar.sh <pasta>`. O token de análise não serve, porque não lê a API de medidas.

## Plano de melhoria ([#69](https://github.com/cleitonsm/nexus/issues/69))

| Etapa | SPEC | Situação |
|---|---|---|
| 1 | SPEC-020 Medição contínua e portão de qualidade | ✅ Implementada e validada (PR #74) |
| 2 | SPEC-024 Testes de fronteira e reforço da mutação | ✅ Implementada e validada (PR #79) |
| 3 | SPEC-023 Hotspots do backend | ✅ Implementada e validada (PR #82) |
| 4 | SPEC-021 LangGraph atrás de uma porta e decomposição do chat | ✅ Implementada e validada (PR #77), antes das etapas 2 e 3 por escolha do autor |
| 5 | SPEC-022 Store NgRx por fatia e fronteiras do frontend (pode correr em paralelo às etapas 2 a 4) | ✅ Implementada e validada (PRs #85 a #90 e #92) |

Metas e detalhes no [[Roteiro]]. No processo, a resposta ao achado principal já vale: o merge só acontece com todos os casos de teste validados (ver [[Processo de Desenvolvimento]]).
