# Guia de Início Rápido

## Pré-requisitos

- Docker Desktop (ou Docker Engine + Compose v2) com pelo menos **8 GB** de memória para o Docker — a pilha completa usa cerca de 7,7 GiB.
- Git.
- Uma chave de API de um provedor de LLM compatível (OpenAI, Gemini ou outro endpoint `/chat/completions`), cadastrada depois na tela **Chaves de LLM**.

## Subir o ambiente

```bash
git clone https://github.com/cleitonsm/nexus.git
cd nexus
cp .env.example .env          # Windows: copy .env.example .env
docker compose up -d --build
```

A primeira construção baixa os modelos locais (embeddings e reranker) e demora alguns minutos.

| Serviço | Endereço |
|---|---|
| Frontend | http://localhost:4200 (leva ao login do Keycloak) |
| Keycloak | http://localhost:8080 |
| API (documentação) | http://localhost:8000/docs |
| API (saúde) | http://localhost:8000/health |

Observabilidade opcional (Jaeger, Prometheus, Grafana): ver [`observabilidade.md`](https://github.com/cleitonsm/nexus/blob/main/docs/infraestrutura/observabilidade.md).

## Usuários de desenvolvimento

Todos fictícios, com a senha `nexus-dev`:

| Usuário | Papel |
|---|---|
| `admin.nexus` | Administrador |
| `curadora.rh` | Curadora |
| `usuario.rh` | Usuário do grupo RH |
| `usuario.financeiro` | Usuário do grupo Financeiro |
| `diretora` | Usuária dos grupos RH e Diretoria |

Detalhes do realm: [`infra/keycloak/README.md`](https://github.com/cleitonsm/nexus/blob/main/infra/keycloak/README.md).

## Primeiro uso (5 minutos)

1. Entre como `admin.nexus` e cadastre uma chave em **Administração → Chaves de LLM**, marcando-a como padrão.
2. Crie um assistente, vinculando-o a um grupo (por exemplo, RH).
3. Envie um documento fictício e acompanhe o estado até **indexado**.
4. Entre como `usuario.rh` e pergunte algo coberto pelo documento: a resposta traz citações `[n]`.
5. Pergunte algo fora do documento: o assistente responde que não encontrou base.
6. Entre como `usuario.financeiro`: o assistente do RH não aparece.

Roteiro completo de validação: [`docker-local.md`](https://github.com/cleitonsm/nexus/blob/main/docs/infraestrutura/docker-local.md).

## Comandos do dia a dia

| O quê | Comando |
|---|---|
| Lint (igual ao CI) | `cd backend && ruff check --select F,E9 src tests` |
| Testes unitários do backend | `cd backend && python -m unittest discover -s tests/unit` |
| Testes do frontend | `cd frontend && npm test` |
| Build do frontend | `cd frontend && npm run build` |
| Avaliação do RAG | `scripts/eval.ps1` (PowerShell) ou `scripts/eval.sh` |
| Portão de qualidade local | `scripts/quality-gate.sh [--fidelidade] [conjunto]` |

Testes de integração rodam dentro do container do backend; a imagem não traz `tests`, então monte a pasta:

```bash
docker compose run --rm -e PYTHONPATH=/app:/app/integration \
  -v ./backend/tests:/app/tests -v ./backend/tests/integration:/app/integration:ro \
  backend sh -c "cd /app/tests/integration && python -m unittest <modulo> -v"
```

No Git Bash do Windows, prefixe com `MSYS_NO_PATHCONV=1`.

## Problemas comuns

Ver [`troubleshooting.md`](https://github.com/cleitonsm/nexus/blob/main/docs/infraestrutura/troubleshooting.md) e [`variaveis-ambiente.md`](https://github.com/cleitonsm/nexus/blob/main/docs/infraestrutura/variaveis-ambiente.md). Assistentes criados antes da autenticação só aparecem ao administrador até serem vinculados a um grupo.
