# Processo de Desenvolvimento

## Spec-Driven Development (SDD)

Nenhuma mudança de comportamento entra no código antes de estar numa SPEC aprovada em [`docs/especificacao/specs/`](https://github.com/cleitonsm/nexus/tree/main/docs/especificacao/specs).

Desde a SPEC-020 (dezembro de 2026), o ciclo tem onze fases, cada uma com um **portão**: a fase só termina quando o artefato dela existe (arquivo, status, relatório, PR ou issue).

```mermaid
flowchart LR
    F0[F0 Entrada: issue e tipo de manutenção] --> F1[F1 Rascunho da SPEC]
    F1 --> F2[F2 Decisões do autor: SPEC aprovada]
    F2 --> F3[F3 Plano, estimativa e branch]
    F3 --> F4[F4 Testes primeiro, vermelhos]
    F4 --> F5[F5 Implementação]
    F5 --> F6[F6 Verificação: lint, testes, métricas]
    F6 --> F7[F7 Validação de TODOS os CTs, antes do merge]
    F7 --> F8[F8 PR com a definição de pronto]
    F8 --> F9[F9 Fechamento: SPEC, docs, horas]
    F9 --> F10[F10 Release, métricas e lições]
    F7 -. achado .-> F5
```

**Por que a validação vem antes do merge.** Das 12 primeiras entregas, 5 voltaram para correção depois do merge, todas por validação feita tarde (medição de 2026-12-15, ver [[Manutenibilidade]]). A partir da SPEC-020, o PR só é mesclado com todos os casos de teste aprovados, inclusive E2E e manuais; um achado na validação volta para a implementação e ganha um teste. Na SPEC-020, a validação encontrou 6 problemas, todos corrigidos antes do merge.

O pedido é classificado pelo tipo de manutenção do SWEBOK: perfectiva (comportamento novo) e preventiva (refatoração com metas mensuráveis) viram SPEC; corretiva vira issue `bug` e, se mudar regra, SPEC; adaptativa vira SPEC se mudar comportamento; só documentação vai direto num PR `docs/`.

Status de uma SPEC: `Rascunho` → `Em revisão` → `Aprovada` → `Implementada e validada` (ou `Implementada com ressalva`, com a exceção registrada). A aprovação é registrada no próprio arquivo, com data e responsável. Cada SPEC traz: contexto e problema, requisitos funcionais e não funcionais, critérios de aceite em Gherkin, design, impacto arquitetural, estratégia de testes, riscos e decisões pendentes. As maiores ganham um **plano de implementação** com etapas P1..Pn.

Decisões que cruzam várias SPECs viram [[Decisões de Arquitetura]].

## Rastreabilidade

| Artefato | Numeração | Onde |
|---|---|---|
| Requisito funcional | RF-01 a RF-128 (do RF-64 ao RF-124, nas próprias SPECs) | [`requisitos-funcionais.md`](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/requisitos-funcionais.md) |
| Requisito não funcional | RNF-01 a RNF-44 (RNF-37 a 41 na SPEC-018; RNF-45 a 47 nas SPECs 022 a 024, em rascunho) | [`requisitos-nao-funcionais.md`](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/requisitos-nao-funcionais.md) |
| Regra de negócio | RN-01 a RN-67 | [`regras-de-negocio.md`](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/regras-de-negocio.md) |
| Caso de teste | CT-01 a CT-175 e CT-200 | Nas SPECs e em [`estrategia-de-testes.md`](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/estrategia-de-testes.md) |
| Evidência de validação | por data e rodada | [`docs/qa/relatorios/`](https://github.com/cleitonsm/nexus/tree/main/docs/qa/relatorios) |

## Regras que não se negociam

- `src/domain` não importa framework, ORM, Qdrant, LangGraph nem SDK de LLM; desde a SPEC-021, `src/application` também não importa o LangGraph (porta `WorkflowEngine`).
- Toda busca no Qdrant filtra `user_groups` e `active`; todo caso de uso de rota consulta a `AccessPolicy`.
- Mudança de esquema = nova migração numerada; migração existente nunca é editada.
- Nunca versionar `.env`, segredo, token ou documento real. Dados de exemplo são fictícios.
- Nenhuma dependência nova sem decisão registrada.
- Merge só com a definição de pronto cumprida: todos os CTs da SPEC aprovados antes do merge.

## Testes e qualidade

| Nível | Ferramenta |
|---|---|
| Unitário do backend | `unittest` (sem pytest) |
| Integração | `unittest` no container do backend, com PostgreSQL, Qdrant e Keycloak reais |
| Frontend | Vitest |
| Ponta a ponta | Playwright |
| Qualidade do RAG | Avaliação contra o conjunto de referência e a linha de base (recall, fidelidade, fallback, citações) |
| Manutenibilidade | Scripts próprios em `scripts/metrics/` (complexidade, MI, camadas, duplicação, cobertura, mutação, churn) e SonarQube local no perfil `qualidade` ([[Manutenibilidade]]) |

## Integração contínua

- **`ci`** (bloqueia o merge): ruff, testes unitários, verificação de vazamento de dados sensíveis em logs (CT-46), Vitest, build de produção, validação do realm, do Compose e das skills, ensaio de backup e restauração.
- **`maintainability`** (no `ci`, SPEC-020): mede cada PR e comenta a variação contra o último resultado da `main`, num comentário escrito pelo próprio job, sem IA. **Bloqueia só regressão objetiva**: violação de camada nova, cobertura de domínio + aplicação abaixo de 80% ou função com complexidade ciclomática acima de 20. Complexidade entre 11 e 20, cognitiva acima de 15 e mutação abaixo da meta só são comentadas.
- **`nexus-devops`** (só comenta, nunca bloqueia; [ADR 0015](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0015-genai-no-pipeline-de-ci-cd.md), aceita): diagnóstico de falhas em linguagem natural no PR, resumo de PRs verdes com sugestões de documentação e análise de alertas de observabilidade. Usa uma chave própria (`GENAI_API_KEY`), separada das credenciais do Nexus. Guia: [`nexus-devops.md`](https://github.com/cleitonsm/nexus/blob/main/docs/infraestrutura/nexus-devops.md).

## Desenvolvimento assistido por IA

O repositório traz configuração para o Claude Code (espelhada para o Cursor em `.cursor/skills/`): o [`CLAUDE.md`](https://github.com/cleitonsm/nexus/blob/main/CLAUDE.md), os subagentes `architecture-guard` e `rag-quality-reviewer`, hooks que bloqueiam `.env` e edição de migrações existentes, e cinco skills, escritas pelo [guia de boas práticas de Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/best-practices):

| Skill | Papel |
|---|---|
| `conducting-nexus-specs` | Dona do processo: conduz a mudança de F0 a F10 e cobra cada portão |
| `developing-nexus-code` | Regras de camadas, acesso, segurança e qualidade na implementação |
| `measuring-nexus-maintainability` | Métricas e comparação com a linha de base |
| `creating-nexus-migrations` | Migração Alembic numerada |
| `generating-nexus-integration-tests` | Prompts de GenAI para testes de integração |

O processo foi conferido contra as 18 áreas de conhecimento do SWEBOK 4.0 ([`swebok.md`](https://github.com/cleitonsm/nexus/blob/main/.claude/skills/conducting-nexus-specs/reference/swebok.md)).

## Branches e commits

Uma branch por entrega (`feat/spec-0NN-...`, `fix/...`, `docs/...`), PR para a `main` com CI verde. Commits no padrão Conventional Commits, citando a SPEC: `feat(spec-018): ...`.
