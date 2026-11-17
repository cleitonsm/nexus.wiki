# Arquitetura

**Monólito modular** num monorepo, com todo o ambiente em Docker Compose ([ADR 0001](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0001-monorepo-docker-only.md)). O backend segue **Clean Architecture** ([ADR 0002](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0002-clean-architecture-fastapi.md)).

## Contêineres

```mermaid
flowchart LR
    User[Usuário] --> FE[Frontend<br/>Angular 20 + NgRx]
    FE -->|OIDC| KC[Keycloak 26]
    FE -->|REST + token| API[Backend<br/>FastAPI]
    API --> PG[(PostgreSQL 16)]
    API --> QD[(Qdrant)]
    API -->|pergunta + trechos| LLM[Provedor de LLM<br/>OpenAI-compatível / Gemini]
    API -->|valida grupos| KC
    W[Worker de ingestão] --> PG
    W --> QD
    API -.->|fila em PostgreSQL| W
    API -.-> OBS[Jaeger · Prometheus · Grafana<br/>perfil opcional]
```

| Contêiner | Papel |
|---|---|
| `frontend` | SPA Angular com NgRx e Tailwind; login pelo Keycloak |
| `backend` | API FastAPI: assistentes, documentos, chat, administração, auditoria |
| `worker` | Ingestão assíncrona: extração, OCR (Tesseract + Poppler), fragmentação, embeddings, indexação, resumos |
| `postgres` | Assistentes, conversas, documentos, fila de jobs, uso, auditoria, credenciais de LLM cifradas |
| `qdrant` | Vetores denso e esparso, uma collection versionada por assistente |
| `keycloak` | Identidade, papéis e grupos; tema de login próprio |

Diagramas C4: [contexto](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/c4-contexto.md) · [contêineres](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/c4-containers.md) · [componentes do backend](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/c4-componentes-backend.md) · [componentes do frontend](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/c4-componentes-frontend.md).

## Backend em camadas

| Camada | Responsabilidade | Pode depender de |
|---|---|---|
| `domain` | Entidades, value objects, regras e portas (interfaces) | nada externo |
| `application` | Casos de uso; consulta a `AccessPolicy` | `domain` |
| `infrastructure` | PostgreSQL (SQLAlchemy + Alembic), Qdrant, embeddings, reranker, LLM, LangGraph, OCR | `domain`, `application` |
| `api` | Rotas FastAPI, schemas, injeção de dependências, autenticação | todas |

Regra que não se negocia: `src/domain` não importa framework, ORM, Qdrant, LangGraph nem SDK de LLM. Ressalva conhecida: dois casos de uso da aplicação importam o LangGraph (RNF-11, risco R23, candidato do [[Roteiro]]).

Mais em [`clean-architecture-backend.md`](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/clean-architecture-backend.md).

## Frontend

Angular 20 com componentes standalone e lazy loading, estado no NgRx 20 (actions, reducers, effects) e Tailwind CSS. Áreas: chat, assistentes, documentos, administração (chaves de LLM, uso, auditoria) e resumidor. Ver [`frontend-angular-ngrx.md`](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/frontend-angular-ngrx.md).

## Papéis e permissões

| Papel | Pode |
|---|---|
| Administrador | Tudo: criar e excluir assistentes, credenciais de LLM, grupos, uso e auditoria |
| Curador (por assistente) | Enviar, substituir e remover documentos; editar nome, descrição, prompt e recuperação do assistente |
| Usuário | Conversar com os assistentes dos seus grupos; usar o resumidor com os próprios documentos |

O conteúdo das conversas é privado também para administradores. Modelo completo na [ADR 0008](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0008-keycloak-e-modelo-de-permissoes.md).

## Operação

- **Migrações versionadas** com Alembic; migração existente nunca é editada ([ADR 0011](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0011-migracoes-versionadas-de-banco.md)).
- **Observabilidade**: logs estruturados sem conteúdo sensível, spans por nó do grafo, métricas em `/metrics` ([ADR 0010](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0010-observabilidade-e-avaliacao-continua.md)).
- **Governança**: limite de 20 perguntas por minuto e 500 por dia (ajustável), custo estimado por modelo, avaliação útil/não útil, trilha de auditoria.
- **Backup** diário com 7 dias de retenção e script de restauração ensaiado no CI.

Infraestrutura: [`docs/infraestrutura/`](https://github.com/cleitonsm/nexus/tree/main/docs/infraestrutura) — serviços, variáveis de ambiente, observabilidade, backup e troubleshooting.
