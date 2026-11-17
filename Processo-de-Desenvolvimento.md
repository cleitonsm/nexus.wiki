# Processo de Desenvolvimento

## Spec-Driven Development (SDD)

Nenhuma mudança de comportamento entra no código antes de estar numa SPEC aprovada em [`docs/especificacao/specs/`](https://github.com/cleitonsm/nexus/tree/main/docs/especificacao/specs).

```mermaid
flowchart LR
    A[Pedido / issue] --> B[SPEC em rascunho]
    B --> C[Revisão e decisões D1..Dn]
    C --> D[SPEC aprovada]
    D --> E[Testes primeiro]
    E --> F[Implementação]
    F --> G[Verificação: CI, Docker, E2E, avaliação]
    G --> H[Refatoração]
    H --> I[Documentação]
    I --> J[SPEC implementada]
```

Status de uma SPEC: `Rascunho` → `Em revisão` → `Aprovada` → `Implementada`. A aprovação é registrada no próprio arquivo, com data e responsável. Cada SPEC traz: contexto e problema, requisitos funcionais e não funcionais, critérios de aceite em Gherkin, design, impacto arquitetural, estratégia de testes, riscos e decisões pendentes. As maiores ganham um **plano de implementação** com etapas P1..Pn.

Decisões que cruzam várias SPECs viram [[Decisões de Arquitetura]].

## Rastreabilidade

| Artefato | Numeração | Onde |
|---|---|---|
| Requisito funcional | RF-01 a RF-120 (do RF-64 em diante, nas próprias SPECs) | [`requisitos-funcionais.md`](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/requisitos-funcionais.md) |
| Requisito não funcional | RNF-01 a RNF-41 (RNF-37 a 41 na SPEC-018) | [`requisitos-nao-funcionais.md`](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/requisitos-nao-funcionais.md) |
| Regra de negócio | RN-01 a RN-67 | [`regras-de-negocio.md`](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/regras-de-negocio.md) |
| Caso de teste | CT-01 a CT-152 | Nas SPECs e em [`estrategia-de-testes.md`](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/estrategia-de-testes.md) |
| Evidência de validação | por data e rodada | [`docs/qa/relatorios/`](https://github.com/cleitonsm/nexus/tree/main/docs/qa/relatorios) |

## Regras que não se negociam

- `src/domain` não importa framework, ORM, Qdrant, LangGraph nem SDK de LLM.
- Toda busca no Qdrant filtra `user_groups` e `active`; todo caso de uso de rota consulta a `AccessPolicy`.
- Mudança de esquema = nova migração numerada; migração existente nunca é editada.
- Nunca versionar `.env`, segredo, token ou documento real. Dados de exemplo são fictícios.
- Nenhuma dependência nova sem decisão registrada.

## Testes e qualidade

| Nível | Ferramenta |
|---|---|
| Unitário do backend | `unittest` (sem pytest) |
| Integração | `unittest` no container do backend, com PostgreSQL, Qdrant e Keycloak reais |
| Frontend | Vitest |
| Ponta a ponta | Playwright |
| Qualidade do RAG | Avaliação contra o conjunto de referência e a linha de base (recall, fidelidade, fallback, citações) |

## Integração contínua

- **`ci`** (bloqueia o merge): ruff, testes unitários, verificação de vazamento de dados sensíveis em logs (CT-46), Vitest, build de produção, validação do realm e do Compose, ensaio de backup e restauração.
- **`nexus-devops`** (só comenta, nunca bloqueia; [ADR 0015](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0015-genai-no-pipeline-de-ci-cd.md), proposta): diagnóstico de falhas em linguagem natural no PR, resumo de PRs verdes com sugestões de documentação e análise de alertas de observabilidade. Usa uma chave própria (`GENAI_API_KEY`), separada das credenciais do Nexus. Guia: [`nexus-devops.md`](https://github.com/cleitonsm/nexus/blob/main/docs/infraestrutura/nexus-devops.md).

## Desenvolvimento assistido por IA

O repositório traz configuração para o Claude Code: o [`CLAUDE.md`](https://github.com/cleitonsm/nexus/blob/main/CLAUDE.md), a skill `desenvolvedor-nexus`, os comandos `/spec-to-code`, `/new-migration` e `/prompts-testes-integracao`, os subagentes `architecture-guard` e `rag-quality-reviewer`, e hooks que bloqueiam `.env` e edição de migrações existentes.

## Branches e commits

Uma branch por entrega (`feat/spec-0NN-...`, `fix/...`, `docs/...`), PR para a `main` com CI verde. Commits no padrão Conventional Commits, citando a SPEC: `feat(spec-018): ...`.
