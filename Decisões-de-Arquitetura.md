# Decisões de Arquitetura (ADRs)

Cada decisão técnica relevante é registrada como ADR em [`docs/arquitetura/adrs/`](https://github.com/cleitonsm/nexus/tree/main/docs/arquitetura/adrs), com contexto, decisão, alternativas e consequências. ADR aceita não é editada para mudar de ideia: uma nova ADR a substitui ou complementa.

| ADR | Decisão | Status |
|---|---|---|
| [0001](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0001-monorepo-docker-only.md) | Monorepo e ambiente local só via Docker | Aceita |
| [0002](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0002-clean-architecture-fastapi.md) | Clean Architecture com FastAPI | Aceita; emendada em 2026-12-16 (SPEC-021): orquestração atrás da porta `WorkflowEngine`, sem exceção à regra de camadas |
| [0003](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0003-qdrant-por-assistente.md) | Uma collection do Qdrant por assistente | Aceita |
| [0004](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0004-embedding-local-sem-llm.md) | Embeddings locais, sem chamada a LLM | Aceita |
| [0005](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0005-api-key-global-criptografada.md) | Chave de API global cifrada no backend | Substituída em parte pela 0013 |
| [0006](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0006-embeddings-reais-e-reindexacao.md) | Embeddings semânticos locais e reindexação versionada | Aceita (SPEC-002) |
| [0007](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0007-busca-hibrida-e-reranking.md) | Busca híbrida e reranking locais | Aceita (SPEC-003) |
| [0008](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0008-keycloak-e-modelo-de-permissoes.md) | Keycloak e modelo de permissões por grupos | Aceita (SPEC-004) |
| [0009](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0009-ingestao-assincrona.md) | Ingestão assíncrona com fila em PostgreSQL | Aceita (SPEC-005) |
| [0010](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0010-observabilidade-e-avaliacao-continua.md) | Observabilidade e avaliação contínua de qualidade | Aceita (SPEC-001/006) |
| [0011](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0011-migracoes-versionadas-de-banco.md) | Migrações versionadas com Alembic | Aceita |
| [0012](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0012-tema-de-login-do-keycloak.md) | Tema de login próprio e imagem derivada do Keycloak | Aceita (SPEC-011) |
| [0013](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0013-credenciais-de-llm-e-configuracao-por-assistente.md) | Várias credenciais de LLM e configuração por assistente | Aceita (SPEC-013) |
| [0014](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0014-documento-pessoal-e-assistente-de-sistema.md) | Documento pessoal e assistente de sistema | Aceita (SPEC-018) |
| [0015](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0015-genai-no-pipeline-de-ci-cd.md) | GenAI no pipeline de CI/CD (Nexus DevOps) | Aceita em 2026-12-15 (#54) |
| [0016](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0016-sonarqube-como-perfil-opcional-de-qualidade.md) | SonarQube como perfil opcional e local de qualidade | Aceita (SPEC-020) |

## Como propor uma ADR

1. Copie a estrutura de uma ADR recente e numere com o próximo número livre.
2. Status `Proposta`; descreva contexto, decisão, alternativas consideradas e consequências.
3. Ligue a ADR à SPEC que a motivou.
4. Na aprovação, mude o status para `Aceita em AAAA-MM-DD` e atualize esta tabela.
