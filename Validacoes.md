# Validações

Esta página reúne todas as validações do Nexus em dois grupos:

- **Parte A — Qualidade e testes**: o que mede o sistema antes da entrega (métricas do RAG, varreduras, desempenho, testes, CI). Roda fora do uso normal.
- **Parte B — Validações no fluxo em execução**: as regras checadas a cada login, pergunta ou upload. São elas que decidem que informação chega ao usuário.

Para cada uma: o que garante, o algoritmo, onde fica no código, como é testada e o resultado medido. Os números de qualidade vêm da campanha final (ver [[Status Atual]], seção "Qualidade medida").

## O caminho de uma pergunta

```mermaid
flowchart TD
    A[Pergunta no chat] --> B{Token válido?<br/>RS256 + JWKS do Keycloak}
    B -- não --> X1[401]
    B -- sim --> C{Pode usar o assistente?<br/>AccessPolicy}
    C -- não --> X2[403 + auditoria]
    C -- sim --> D{Dentro do limite de uso?<br/>janelas de 60 s e 24 h}
    D -- não --> X3[429 + auditoria]
    D -- sim --> E[Reescreve a pergunta com o histórico]
    E --> F[Busca híbrida no Qdrant<br/>filtro user_groups + active]
    F --> G[Reranking dos 30 candidatos]
    G --> H{Algum trecho com nota ≥ 0,10?}
    H -- não --> X4[Não encontrei<br/>sem chamar o LLM]
    H -- sim --> I[Orçamento de tokens<br/>contexto e histórico]
    I --> J[Verificação de injeção de prompt<br/>sinaliza e audita]
    J --> K[LLM gera com trechos numerados]
    K --> L{Citações apontam para<br/>trechos enviados?}
    L -- não --> X4
    L -- sim --> M[Resposta com fontes + auditoria]
```

---

## Parte A — Qualidade e testes

### A1. Avaliação de qualidade do RAG (SPEC-001)

- **Garante**: que o sistema encontra o trecho certo, não inventa, admite quando não sabe e cita a fonte.
- **Onde**: `scripts/eval.sh` / `scripts\eval.ps1` → `application/use_cases/evaluate_assistant.py`; métricas em `domain/evaluation.py`; juiz em `infrastructure/evaluation/llm_answer_judge.py`.
- **Conjuntos de referência** (`backend/tests/evaluation/datasets/`, cada item validado por um curador):
  - `nexus-docs`: 27 perguntas (22 dentro e 5 fora do escopo), assistente piloto.
  - `nexus-docs-ampliado`: 82 perguntas (62 dentro e 20 fora), com termos exatos, continuação de conversa e tabelas de DOCX fictícios.
  - `normativo-ficticio`: 16 perguntas sobre normas fictícias (artigo, inciso, parágrafo).
- **Métricas e algoritmos**:

| Métrica | Algoritmo | Por quê |
|---|---|---|
| recall@5 | Para cada pergunta, a posição do primeiro trecho de um documento esperado depois do reranking; conta as que ficam entre as 5 primeiras e divide pelo total | Se o trecho certo não chega ao LLM, nenhuma resposta fica certa |
| MRR | Média de 1/posição do primeiro trecho certo | Mede se o trecho certo vem no topo, não só se aparece |
| Fidelidade | *LLM-as-a-judge*: o LLM recebe pergunta, resposta e trechos e uma rubrica fixa ("todas as afirmações são sustentadas pelo contexto? SIM ou NÃO"); proporção de SIM | Detecta alucinação, que não se mede comparando palavras |
| Fallback fora do escopo | Proporção das perguntas fora do escopo que terminam em "não encontrei" | Honestidade acima de alucinação (ADR 0007) |
| Respostas com citação | Proporção das respostas geradas com ao menos uma citação válida (RN-18) | Toda resposta precisa ser conferível |

- **Resultado** (`rc8`, 3 execuções): recall@5 0,984; MRR 0,90; fidelidade média 0,994; fallback 0,90; citação 1,0. Última medição do piloto (13/12/2026): recall@5, fidelidade e fallback em 1,0.
- **Limitação**: o juiz é o mesmo LLM, com temperatura 0,2. Por isso a meta exige média e piso, e a campanha roda 3 vezes.

### A2. Calibração da nota mínima (CT-22)

- **Garante**: que a nota de corte (0,10) foi escolhida com dados, não por palpite.
- **Algoritmo**: `scripts\calibrate.ps1` varre a nota de 0,05 a 0,95 com as notas reais do reranker, sem chamar o LLM. Para cada valor mostra quanto das perguntas respondíveis ainda acha a fonte e quanto das fora do escopo termina em fallback; o ponto de equilíbrio orienta a escolha.
- **Onde**: `application/use_cases/calibrate_relevance.py`; resultado em `reports/<conjunto>/calibracao.json`.

### A3. Portão de regressão (V8, CT-48)

- **Garante**: que nenhuma mudança piora a qualidade sem ninguém perceber.
- **Algoritmo**: cada avaliação é comparada com a linha de base versionada; queda maior que **0,02** em qualquer métrica encerra o comando com código 1.
- **Onde**: `application/use_cases/compare_evaluation_reports.py`; `scripts/quality-gate.sh`. O CT-48 simula uma regressão de propósito e confirma que ela é barrada.

### A4. Varredura de vazamento por grupo (CT-56)

- **Garante**: a regra central do Nexus, ou seja, nenhum usuário recebe trecho de documento de grupo ao qual não pertence.
- **Algoritmo**: cria um assistente com documentos fictícios, cada um restrito a um grupo e com um marcador único. Entra com **cada usuário do realm** e pergunta sobre **todos** os documentos. Procura o marcador proibido nas citações, no texto da resposta e no conteúdo que seria enviado ao LLM. Controle: os documentos permitidos precisam ser encontrados, senão o teste passaria por não achar nada.
- **Onde**: `scripts/validation/leakage_scan.py`, no container do backend.
- **Resultado**: 0 vazamentos (`rc8`).

### A5. Desempenho (V7)

- **Garante**: tempos aceitáveis com uma base grande.
- **Algoritmo**: corpus sintético determinístico (semente fixa, `scripts/perf/corpus.py`) carregado até 100 mil trechos com vetores reais. Cada cenário grava uma linha por requisição; `scripts/perf/report.py` calcula p50, p95, p99 e máximo. O percentil é **por posto mais próximo**, conservador (nunca subestima). Usa-se o p95 porque a média esconde as requisições lentas.

| Requisito | Script | Critério | Resultado (`rc8`) |
|---|---|---|---|
| RNF-01 tempo até o primeiro texto do chat | `ttft.py` (100 perguntas, Gemini real) | p95 ≤ 30 s | 7,4 s |
| RNF-03 busca densa | `retrieval_latency.py dense` (200) | todas ≤ 2 s | 0,013 s |
| RNF-16 busca híbrida com rerank | `retrieval_latency.py hybrid` (200) | p95 ≤ 3 s | 0,98 s |
| RNF-17 upload de 25 MB | `upload_latency.py` (20) | todas ≤ 2 s | máx. 1,36 s |
| RNF-02 indexação de 10 MB | `indexing_time.py` (20) | todas ≤ 60 s | 92 a 126 s (limitação aceita) |
| RNF-18 busca durante a reindexação | `reindex_under_load.py` | 0 erros | 0 erros |

### A6. Testes automatizados

| Camada | Ferramenta | O que cobre | Onde roda |
|---|---|---|---|
| Domínio e aplicação | `unittest` + `coverage.py` (`--fail-under=80`) | Regras de negócio, casos de uso com dublês | CI e container; cobertura 95% (`rc9`) |
| Integração | `unittest` com PostgreSQL, Qdrant e Keycloak reais | Rotas, repositórios, filtros no Qdrant, migrações | Container (`backend/tests/integration`) |
| Dados sensíveis (CT-46) | `test_sensitive_data_leak` | Logs, trechos e métricas sem token, chave nem texto | CI |
| Frontend | Vitest | Regras puras, reducers, effects, pipes | CI (`npm test`) |
| Ponta a ponta | Playwright | Login, navegação, chat, resumidor, acesso | Pilha do Compose |

### A7. CI, Nexus DevOps e guardas do desenvolvimento

- **`ci.yml`** (todo push e PR): `ruff` (nomes indefinidos, imports sem uso, sintaxe), testes unitários, CT-46, Vitest e build do frontend, realm do Keycloak válido, Compose válido, sintaxe dos scripts e ensaio de backup e restauração.
- **Job `maintainability`** (no `ci.yml`, SPEC-020): mede cada PR e comenta a variação contra o último resultado da `main`; bloqueia só violação de camada nova, cobertura de domínio + aplicação abaixo de 80% ou função com complexidade ciclomática acima de 20. Validado num PR descartável (#75) com uma importação de `sqlalchemy` injetada no domínio: o job ficou vermelho. Ver [[Manutenibilidade]].
- **`nexus-devops.yml`** (ADR 0015): lint e testes; a IA diagnostica falhas, resume PRs verdes e analisa alertas. **A IA só comenta, nunca bloqueia.**
- **Hooks do Claude Code** (`.claude/settings.json`): `guard.py` bloqueia leitura e escrita de `.env` e a edição de migração existente; `ruff_check.py` roda o `ruff` depois de cada edição de `.py`.
- **Subagentes de revisão**: `architecture-guard` (fronteiras da Clean Architecture e ADRs) e `rag-quality-reviewer` (pipeline RAG).

### A8. Backup, consistência e roteiros manuais

- **Backup e restauração (CT-47)**: `backup.sh` e `restore.sh` ensaiados no CI e na campanha.
- **Consistência PostgreSQL × Qdrant**: `python -m src.cli.check_consistency` compara, por assistente, os trechos esperados com os gravados e aponta divergências (código de saída 1).
- **Roteiros manuais**: `docs/qa/validacao-manual-rag-enterprise.md` (passos visuais por SPEC: telas a 360 e 1280 px, teclado, cenários com usuários do realm). Cada execução gera um relatório em `docs/qa/relatorios/`.

---

## Parte B — Validações no fluxo em execução

### B1. Autenticação

- **Garante**: só quem tem sessão válida no Keycloak usa a API.
- **Algoritmo**: o token JWT é conferido com a chave pública do realm (JWKS); só **RS256** é aceito, com emissor, público e validade verificados. Os papéis (administrador, curador, usuário) e os grupos vêm do token.
- **Onde**: `infrastructure/auth/keycloak_token_verifier.py`.

### B2. Autorização por papel e grupo

- **Garante**: cada ação só por quem pode (ex.: só o administrador configura chaves de LLM; o curador gerencia a base dos assistentes dos grupos dele).
- **Algoritmo**: `AccessPolicy` (funções puras `can_*`) aplicada em **todo** caso de uso de rota, antes de qualquer busca; negativa vira 403 e evento "Acesso negado" na auditoria. Conversa de outra pessoa responde 404, para não revelar que existe.
- **Onde**: `domain/access.py`; testes em `tests/unit/test_access_control.py` e `tests/integration/test_access_control_api.py`.

### B3. Filtro de conhecimento no Qdrant

- **Garante**: o isolamento de conhecimento, isto é, a busca nunca devolve trecho de documento restrito a outro grupo nem de documento desativado.
- **Algoritmo**: toda consulta leva um filtro obrigatório `must` com `active = true` e `user_groups` (o documento sem restrição segue o acesso do assistente). No resumidor, `PersonalScope` exige dono e conversa; sem eles, nenhum trecho pessoal volta (**falha fechada**, ADR 0014).
- **Onde**: `infrastructure/vector_store/qdrant_store.py` (`_filter`, `_access_filter`), `domain/document_summary.py`. Comprovado pelo CT-56 (A4).

### B4. Limite de uso

- **Garante**: que um usuário não esgota o LLM (custo e disponibilidade).
- **Algoritmo**: **janelas deslizantes** de 60 s e de 24 h sobre os horários das perguntas do usuário; padrão de 20 por minuto e 500 por dia, configurável na tela. Bloqueada, a resposta informa quando a pergunta volta a ser aceita.
- **Onde**: `domain/usage.py` (`evaluate_usage_limits`). Limitação aceita: a contagem não é atômica, então duas perguntas simultâneas no limite podem passar.

### B5. Upload e ingestão

- **Garante**: só arquivo aceito entra na base, sem duplicata.
- **Algoritmo**: extensão e tipo de conteúdo conferidos (`.txt`, `.md`, `.markdown`, `.pdf`, `.doc`, `.docx`); tamanho máximo de 25 MB; **hash SHA-256** do conteúdo bloqueia o mesmo arquivo duas vezes no assistente. O processamento é assíncrono, com até 3 tentativas e limite de 10 min por tarefa; PDF digitalizado passa por OCR. No resumidor, o texto acima de **40 mil tokens** é recusado com a contagem.
- **Onde**: `application/use_cases/ingest_document.py`, `infrastructure/documents/text_extraction.py`, `domain/document_summary.py`.

### B6. Recuperação: busca híbrida, reranking e nota mínima

- **Garante**: que só trechos relevantes chegam ao LLM; sem eles, o sistema admite que não sabe.
- **Algoritmo**:
  1. A pergunta é reescrita como consulta autônoma usando o histórico (RF-36).
  2. Vetor denso (`paraphrase-multilingual-MiniLM-L12-v2`, 384 dimensões, sentido) e vetor esparso **BM25** (`k1 = 1,2`, `b = 0,75`, palavras exatas).
  3. O Qdrant consulta os dois e junta as listas por **RRF** (*Reciprocal Rank Fusion*), que combina pela posição, sem calibrar escalas diferentes.
  4. Um *cross-encoder* (`mmarco-mMiniLMv2-L12-H384-v1`) reordena os **30** candidatos lendo pergunta e trecho juntos.
  5. Ficam os **5** melhores com nota **≥ 0,10**. Se nenhum passar, resposta "não encontrei" **sem chamar o LLM**.
- **Por quê**: a busca só densa falha em siglas, códigos e nomes; o reranking é preciso mas caro, por isso só sobre 30 candidatos; tudo roda localmente, sem enviar trechos para fora (ADR 0004 e 0007). Parâmetros ajustáveis por assistente (SPEC-013).
- **Onde**: `application/services/retrieval.py`, `infrastructure/embeddings/`, `infrastructure/reranking/`.

### B7. Caminho estrutural de normas (SPEC-012 e 019)

- **Garante**: que "explique o art. 5" traz o artigo inteiro da norma certa, com redação em vigor.
- **Algoritmo**: na indexação, o texto normativo é quebrado por artigo, parágrafo, inciso e alínea (inclusive sufixos como "29-A" e o ADCT como parte própria); de um dispositivo repetido fica a redação marcada como em vigor. Na pergunta, a referência é reconhecida em grafias diferentes ("art. 5º", "artigo 5", "Art 7o") e o artigo é buscado pelo metadado, não pela semelhança. Norma pedida que não está na base não recebe o texto de outra; o LLM recebe um aviso com os documentos lidos.
- **Onde**: `domain/legal_references.py`, `infrastructure/documents/structured_extraction.py`, `application/services/retrieval.py`, `application/services/grounded_answer.py`.

### B8. Orçamento de tokens

- **Garante**: que contexto e histórico cabem no modelo sem cortar a pergunta.
- **Algoritmo**: os trechos entram na ordem de relevância até somar **2.000 tokens** (até **16.000** no caminho estrutural de normas); do histórico ficam as mensagens mais recentes, contíguas, até **1.500 tokens** (RN-19).
- **Onde**: `application/services/grounded_answer.py` (`fit_context`, `trim_history`).

### B9. Injeção de prompt em documento

- **Garante**: que um documento malicioso não dá ordens ao LLM.
- **Algoritmo**: a defesa principal é estrutural, com os trechos delimitados e tratados como dados, fora das instruções de sistema (RN-31). Além disso, o texto normalizado (minúsculas, sem acentos) passa por **expressões regulares** de cinco padrões: ignorar instruções, revelar o prompt, troca de papel, delimitador falso e "novas instruções". Um padrão encontrado **sinaliza e audita**, não bloqueia.
- **Onde**: `domain/prompt_injection.py`. Risco residual registrado como R16.

### B10. Citações válidas

- **Garante**: que toda fonte mostrada existe de fato.
- **Algoritmo**: os trechos vão ao LLM numerados; o marcador `[n]` da resposta só vira citação se apontar para um trecho enviado. Marcadores inventados são descartados; resposta sem nenhuma citação válida é tratada como "não encontrei" (RN-18).
- **Onde**: `domain/citations.py` (`resolve_citations`). No frontend, o Markdown da resposta passa pelo `DomSanitizer` do Angular (`shared/pipes/markdown.pipe.ts`), contra XSS (FE-04).

### B11. Chamada ao LLM

- **Garante**: resiliência a falhas momentâneas do provedor.
- **Algoritmo**: até 3 tentativas, com espera de 1 s e de 3 s, para 429, 500, 502, 503, 504 e provedor inacessível. Pendente no backlog: tratar 401 e 402 como falha definitiva, sem as tentativas.
- **Onde**: `infrastructure/llm/http_chat_llm.py`.

### B12. Perfil do assistente e auditoria

- **Perfil** (RN-51): nome até 80, descrição até 500 e prompt até 4.000 caracteres, conferidos no domínio e na tela.
- **Auditoria**: trilha somente de inclusão com quem fez o quê; **nunca guarda o texto** de perguntas, respostas, documentos ou prompts (o prompt entra como tamanho e SHA-256).
- **Onde**: `domain/assistant_profile.py`, `domain/audit.py`; tela em `/admin/audit`.

---

Fontes: [especificações](https://github.com/cleitonsm/nexus/tree/main/docs/especificacao/specs), [ADRs](https://github.com/cleitonsm/nexus/tree/main/docs/arquitetura/adrs), [avaliação](https://github.com/cleitonsm/nexus/blob/main/backend/tests/evaluation/README.md) e [RESUMO da validação final](https://github.com/cleitonsm/nexus/blob/main/docs/qa/relatorios/2026-10-24-rc8/RESUMO-validacao-final.md).
