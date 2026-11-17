# RAG e Isolamento de Conhecimento

## Ingestão

1. Upload validado (PDF, DOC, DOCX, TXT e Markdown; até 25 MB) e verificação de duplicidade pelo hash no assistente.
2. Original guardado em volume local; documento registrado como pendente e job enfileirado no PostgreSQL ([ADR 0009](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0009-ingestao-assincrona.md)).
3. No worker: extração estruturada, com **OCR** para páginas digitalizadas.
4. Fragmentação por estrutura, em trechos de até **128 tokens** (limite do modelo) com uma frase de sobreposição e prefixo de seção.
5. Vetores **denso** (384 dimensões) e **esparso** (BM25) gerados localmente.
6. Gravação na collection do assistente; documento marcado como indexado. Até 3 tentativas por job.

A reindexação cria uma nova versão da collection (`assistant-{id}-v{n}`), confere as contagens e troca o alias atomicamente, sem parar o chat.

## Fluxo de uma pergunta (LangGraph)

```mermaid
flowchart TD
    Start[Pergunta do usuário autenticado] --> Access[Verificar acesso e limite de uso]
    Access -->|negado| Deny[403 / 429]
    Access -->|permitido| Runtime[Resolver credencial, modelo e parâmetros do assistente]
    Runtime --> History[Carregar histórico]
    History --> Rewrite[Reescrever pergunta com o histórico]
    Rewrite --> Retrieve[Busca híbrida com filtro de grupos e ativos]
    Retrieve --> Rerank[Reranking local]
    Rerank --> Evaluate{Nota mínima atingida?}
    Evaluate -->|sim| Budget[Montar contexto no orçamento de tokens]
    Evaluate -->|não| Fallback[Fallback sem chamar o LLM]
    Budget --> Generate[Gerar resposta com citações]
    Generate --> Validate{Citações válidas?}
    Validate -->|sim| Persist[Persistir resposta, fontes e consumo]
    Validate -->|não| Fallback
    Fallback --> Persist
    Persist --> Audit[Auditoria]
```

- **Busca híbrida**: denso + BM25 com fusão RRF ([ADR 0007](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0007-busca-hibrida-e-reranking.md)).
- **Reranker**: `cross-encoder/mmarco-mMiniLMv2-L12-H384-v1`, local.
- **Pontos de partida**: 30 candidatos, 5 trechos, nota mínima 0,10; 2.000 tokens de contexto e 1.500 de histórico. Desde a SPEC-013, candidatos, top k, nota mínima e a parte BM25 são ajustáveis por assistente; filtros de segurança e reranker não.
- **Dispositivos normativos** (SPEC-012): perguntas como "explique o artigo 5" leem o dispositivo inteiro.
- **Fallback é decisão de produto**: sem evidência suficiente, o assistente diz que não encontrou base, sem inventar.

## Três níveis de isolamento

| Nível | Como |
|---|---|
| Entre assistentes | Collection própria por assistente ([ADR 0003](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0003-qdrant-por-assistente.md)) |
| Dentro do assistente | Filtro obrigatório por `allowed_groups` e `active` **na própria consulta** ao Qdrant, com índice de payload; acesso ao assistente verificado antes ([ADR 0008](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0008-keycloak-e-modelo-de-permissoes.md)) |
| Documento pessoal | Na collection do resumidor, a busca exige também dono e conversa (`PersonalScope`) e **falha fechada** sem eles, em duas camadas ([ADR 0014](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0014-documento-pessoal-e-assistente-de-sistema.md)) |

Prova: varredura com todos os usuários do realm, 0 vazamentos (CT-56).

## Resumidor de documentos (SPEC-018)

Assistente de sistema presente para todos. O usuário envia um Word, PDF ou TXT, visível só a ele, por 30 dias. Depois da indexação, um job gera mini-resumos de lotes de 4 a 8 mil tokens (até 4 chamadas em paralelo) e um resumo consolidado de 300 a 1.000 palavras com citações, postado na conversa. Perguntas seguintes usam o RAG sobre aquele documento. Teto de 40.000 tokens por documento e 10 documentos por dia.

## Privacidade

Embeddings, BM25, reranking e OCR são locais ([ADR 0004](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0004-embedding-local-sem-llm.md), [ADR 0006](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0006-embeddings-reais-e-reindexacao.md)): nenhum documento sai do ambiente na indexação. Só a pergunta e os trechos recuperados vão ao provedor de LLM (risco R15). Trechos entram no prompt delimitados como dados, contra injeção de prompt.

## Qualidade medida

Toda mudança na recuperação passa por avaliação contra o conjunto de referência (`scripts/eval.ps1` ou `scripts/eval.sh`), comparada à linha de base com tolerância de 0,02. Ver [`backend/tests/evaluation/README.md`](https://github.com/cleitonsm/nexus/blob/main/backend/tests/evaluation/README.md) e [[Status Atual]].
