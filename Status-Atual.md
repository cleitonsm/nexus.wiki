# Status Atual

**Atualizado em 2026-12-16** · `main` em `5d01105` (merge do PR #77)

## Resumo

| Área | Situação |
|---|---|
| MVP | ✅ Concluído |
| Evolução RAG Enterprise (SPEC-001 a 009) | ✅ Concluída e validada (`rc8`/`rc9`, 2026-10-25) |
| Evolução do produto (SPEC-010 a 019) | 🟢 10 implementadas e validadas |
| Manutenibilidade (SPEC-020 a 024, [#69](https://github.com/cleitonsm/nexus/issues/69)) | 🟢 SPEC-020 a 024 implementadas e validadas ([[Manutenibilidade]]) |
| Nexus DevOps (ADR 0015) | ✅ Em uso; ADR aceita em 2026-12-15 |
| CI (`ci.yml`) | Lint (ruff), testes unitários do backend, testes e build do frontend, validação das skills e job `maintainability` (bloqueia só regressão objetiva) |

## Especificações

| SPEC | Tema | Status | Pendências |
|---|---|---|---|
| [001](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-001-avaliacao-e-linha-de-base.md) | Avaliação e linha de base | ✅ Implementada | — |
| [002](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-002-recuperacao-semantica.md) | Recuperação semântica | ✅ Implementada | — |
| [003](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-003-busca-hibrida-reranking-citacoes.md) | Busca híbrida, reranking e citações | ✅ Implementada | — |
| [004](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-004-autenticacao-e-controle-de-acesso.md) | Autenticação e controle de acesso | ✅ Implementada | — |
| [005](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-005-ingestao-e-ciclo-de-vida.md) | Ingestão e ciclo de vida | ✅ Implementada | — |
| [006](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-006-operacao-e-governanca.md) | Operação e governança | ✅ Implementada | — |
| [007](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-007-endurecimento.md) | Endurecimento | ✅ Implementada | — |
| [008](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-008-configuracao-do-llm.md) | Configuração do LLM | ⚪ Substituída pela 013 | — |
| [009](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-009-robustez-llm-grupos-qdrant.md) | Robustez do LLM, grupos, Qdrant | ✅ Implementada | — |
| [010](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-010-navegacao-e-menu-de-administracao.md) | Navegação e menu de Administração | ✅ Implementada | — |
| [011](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-011-tema-de-login-do-keycloak.md) | Tema de login do Keycloak | ✅ Implementada | — |
| [012](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-012-dispositivos-normativos-e-formato-de-resposta.md) | Dispositivos normativos | ✅ Implementada | — |
| [013](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-013-chaves-de-llm-e-parametros-por-assistente.md) | Chaves de LLM e parâmetros por assistente | ✅ Implementada e validada | — |
| [014](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-014-exclusao-de-assistente-e-modal-de-confirmacao.md) | Exclusão de assistente | ✅ Implementada | — |
| [015](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-015-barra-lateral-no-padrao-gemini.md) | Barra lateral compacta | ✅ Implementada e validada | — |
| [016](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-016-acesso-rapido-a-assistentes-na-tela-inicial.md) | Acesso rápido na tela inicial | ✅ Implementada e validada | — |
| [017](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-017-edicao-de-nome-descricao-e-prompt-do-assistente.md) | Edição do assistente | ✅ Implementada e validada | — |
| [018](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-018-resumidor-de-documentos.md) | Resumidor de documentos | ✅ Implementada e validada | — |
| [019](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-019-continuacao-dispositivos-normativos.md) | Norma fora da base, redação antiga e ADCT (continuação da 012) | ✅ Implementada e validada | — |
| [020](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-020-medicao-continua-de-manutenibilidade.md) | Medição contínua de manutenibilidade e portão de qualidade | ✅ Implementada e validada | — |
| [021](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-021-langgraph-atras-de-porta-e-decomposicao-do-chat.md) | LangGraph atrás de uma porta e decomposição do chat | ✅ Implementada e validada | — |
| [022](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-022-store-ngrx-por-fatia-e-fronteiras-do-frontend.md) | Store NgRx por fatia e fronteiras do frontend | ✅ Implementada e validada |
| [023](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-023-hotspots-do-backend.md) | Hotspots do backend: repositórios, portas e funções complexas | ✅ Implementada e validada |
| [024](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-024-testes-de-fronteira-e-reforco-de-mutacao.md) | Testes de fronteira e reforço da mutação | ✅ Implementada e validada |

Fonte: [`docs/especificacao/specs/README.md`](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/README.md).

## Qualidade medida (campanha final; última RC: `rc9`)

A campanha final rodou sobre commits congelados e marcados com tags (RC = *release candidate*). A `rc1` a `rc7` pararam por defeitos do roteiro e das ferramentas; a **`rc8`** (`1bfc1fe`, 24/10/2026) passou pelas etapas V0 a V8, e a **`rc9`** (`400ae33`, 25/10/2026), a última RC, mediu a cobertura e validou o frontend no Angular 20 e o ponta a ponta. O backend não mudou entre as duas. Cada linha indica em que RC o número foi medido. Como cada métrica é calculada e onde é validada: [[Validações|Validacoes]].

| Indicador | Meta | Resultado | Medido em |
|---|---|---|---|
| recall@5 | ≥ 0,80 | 0,984 nas 3 execuções | `rc8`, V6 |
| Fidelidade das respostas | média ≥ 0,90, nenhuma < 0,88 | média 0,994 (mínimo 0,983) | `rc8`, V6 |
| Fallback correto fora do escopo | ≥ 0,90 | 0,90 | `rc8`, V6 |
| Respostas geradas com citação | 1,0 | 1,0 | `rc8`, V6 |
| Vazamentos entre grupos (todos os usuários do realm) | 0 | 0 | `rc8`, V3 (CT-56) |
| RNF-01, tempo até o primeiro texto, p95 (100 mil trechos) | ≤ 30 s | 7,4 s | `rc8`, V7 |
| RNF-16, busca híbrida com rerank, p95 | ≤ 3 s | 0,98 s | `rc8`, V7 |
| Cobertura de testes do backend (RNF-30) | ≥ 80% | 95% | `rc9`, V2 |

**Medição mais recente** (16/12/2026, branch da SPEC-021 em `4f5775a`, conjunto piloto `nexus-docs`): recall@5 1,0, fidelidade 1,0, fallback 1,0, sem regressão contra a linha de base.

Na SPEC-018: resumo gravado devolvido em menos de 1 s (RNF-37); documento de cerca de 40 mil tokens resumido em 134,9 s com os resumos em paralelo (D44), 2,7 min do envio ao "Resumir" (RNF-40, meta de 300 s; antes da D44, 357,6 s).

## Limitações aceitas

- Tabelas em PDF saem como texto corrido (tabelas de DOCX são preservadas).
- Limite de uso não atômico: duas perguntas simultâneas no limite podem passar.
- `/metrics` na porta 8000, só em `127.0.0.1` no ambiente local.
- Backup diário só no volume local (7 dias de retenção).
- Sem tela de versões substituídas de documentos.
- Indexação de documentos grandes em CPU: 10 MB (~300 páginas) em 92 a 126 s, contra meta de 60 s.
- Nota mínima de relevância (0,10) calibrada com amostra pequena.

Detalhes e justificativas: README, seção [Limitações conhecidas](https://github.com/cleitonsm/nexus/blob/main/README.md#limitações-conhecidas).

## Riscos em acompanhamento

| Risco | Situação |
|---|---|
| R12 Falha na aplicação das permissões | Tratado (0 vazamentos), mas permanente a cada mudança no filtro |
| R15 Conteúdo sensível enviado ao LLM externo | Permanece; mitigado com projeto pago que não usa o conteúdo para treino |
| R16 Injeção de prompt por documentos | Tratado no prompt; o Nexus DevOps também analisa alertas de suspeita |
| R22 Fim de suporte do Angular | Novo; ciclo 2 |
| R23 LangGraph na camada de aplicação | ✅ Tratado pela SPEC-021: porta `WorkflowEngine`, só a infraestrutura importa o `langgraph` |
| R24 Vazão da ingestão em CPU (~33 trechos/s) | Novo; ciclo 2 |

Registro completo: [`docs/gestao-riscos/`](https://github.com/cleitonsm/nexus/tree/main/docs/gestao-riscos).

## Últimas entregas

| Data | PR | Entrega |
|---|---|---|
| 2026-12-18 | [#85](https://github.com/cleitonsm/nexus/pull/85) a [#90](https://github.com/cleitonsm/nexus/pull/90), [#92](https://github.com/cleitonsm/nexus/pull/92) | SPEC-022: `nexus.*` (reducer de 869 linhas, effects de 906) dividido nas fatias `ui`, `home`, `admin`, `documents`, `assistants` e `conversations`, cada uma com o serviço HTTP próprio; violações de pasta 2 → **0**; funções acima dos limites 3 → **0**; maior arquivo da store **322** linhas; nenhuma tela mudou |
| 2026-12-17 | [#82](https://github.com/cleitonsm/nexus/pull/82) | SPEC-023: `interfaces.py` em `domain/ports/` e `repositories.py` (MI 3,5) em módulos por agregado, com os imports antigos mantidos; 28 funções acima dos limites → 0; menor MI do backend **11,1**; duplicação da `api` 5,83% → **2,17%** |
| 2026-12-17 | [#79](https://github.com/cleitonsm/nexus/pull/79) | SPEC-024: testes de fronteira e a regra de registros imutáveis levam a mutação do domínio de 78,8% a **92,4%** e da aplicação de 74,3% a **88,3%**, sem mudar código de produção; `mutate.py --sempre` para testes de regra |
| 2026-12-16 | [#77](https://github.com/cleitonsm/nexus/pull/77) | SPEC-021: o chat e a inferência montam seus fluxos pela porta `WorkflowEngine` e o LangGraph fica só na infraestrutura (zero violações de camada no backend); o caso de uso do chat foi dividido em serviços (WMC 98 → 36, MI 14,4 → 43,7), sem mudar o comportamento. 10 de 10 CTs |
| 2026-12-16 | [#76](https://github.com/cleitonsm/nexus/pull/76) | Correção no relatório de validação da SPEC-020 |
| 2026-12-15 | [#74](https://github.com/cleitonsm/nexus/pull/74) | SPEC-020: job `maintainability` no CI (mede cada PR, comenta a variação e bloqueia só regressão objetiva), perfil `qualidade` com SonarQube local (ADR 0016) e relatório de manutenibilidade a cada release. 8 de 8 CTs, 6 achados corrigidos antes do merge |
| 2026-12-15 | [#73](https://github.com/cleitonsm/nexus/pull/73) | ADR 0015 (Nexus DevOps) aceita (#54) |
| 2026-12-15 | [#71](https://github.com/cleitonsm/nexus/pull/71) | Skills do Claude Code reorganizadas pelo guia de boas práticas: processo SDD de ponta a ponta (`conducting-nexus-specs`), nomes no padrão, SWEBOK 4.0 mapeado |
| 2026-12-15 | [#70](https://github.com/cleitonsm/nexus/pull/70) | Primeira medição de manutenibilidade (ISO/IEC 25010), plano de melhoria e SPECs 020 a 024 em rascunho |
| 2026-12-13 | [#30](https://github.com/cleitonsm/nexus/pull/30) | SPEC-019: registro da reindexação das bases de leis no ambiente (Departamento Financeiro/Contábil e Recursos Humanos). Só documentação |
| 2026-12-13 | [#29](https://github.com/cleitonsm/nexus/pull/29) | SPEC-018: ressalva fechada (RNF-40 com a D44, avaliação sem regressão, CT-152) e correções da auditoria e do card de LLM do resumidor |
| 2026-12-13 | [#28](https://github.com/cleitonsm/nexus/pull/28) | SPEC-013: CT-112 aprovado com duas credenciais Gemini reais |
| 2026-12-12 | [#27](https://github.com/cleitonsm/nexus/pull/27) | Leva para a `main` a SPEC-015 (CT-122) e a SPEC-019, aprovadas nos PRs #24 e #25 |
| 2026-12-12 | [#26](https://github.com/cleitonsm/nexus/pull/26) | SPEC-017: CT-138 aprovado e resumo do evento "Assistente alterado" na auditoria |
| 2026-12-12 | [#25](https://github.com/cleitonsm/nexus/pull/25) | SPEC-019: norma fora da base, redação antiga e ADCT (chegou à `main` pelo #27) |
| 2026-12-12 | [#24](https://github.com/cleitonsm/nexus/pull/24) | SPEC-015: CT-122 aprovado no Playwright (chegou à `main` pelo #27) |
| 2026-12-12 | [#23](https://github.com/cleitonsm/nexus/pull/23) | SPEC-010: registro como implementada e verificação visual do menu |
| 2026-11-17 | #22 | Ajustes do Nexus DevOps após as primeiras execuções reais |
| 2026-11-17 | #18 | Nexus DevOps: diagnóstico de falhas e análise de alertas com GenAI |
| 2026-11-17 | #17 | SPEC-018: resumidor de documentos |
| 2026-10-29 | #16 | SPEC-017: edição de nome, descrição e prompt |

Em 2026-12-11 a SPEC-010 foi registrada como Implementada: CT-78 a CT-80 no Vitest e CT-81 a CT-84 no Playwright, aprovados em 2026-10-28 na validação da SPEC-013 (E2E 17 de 17). Registro no PR #23, mesclado em 2026-12-12.

Também em 2026-12-11 a SPEC-019 fechou as pendências D11 a D13 da SPEC-012: norma pedida fora da base não recebe o texto de outra norma, de um dispositivo repetido fica a redação em vigor, o ADCT tem numeração própria e dispositivos com sufixo ("§ 4º-A", "Art. 29-A") deixaram de se misturar. Validada no Docker (testes unitários no container, avaliação sem regressão de recuperação, Constituição real e um PDF fictício com ADCT e redação antiga). Na `main` desde 2026-12-12 (PR #27); as bases de leis do ambiente foram reindexadas em 2026-12-13 (registro no PR #30).

Ainda em 2026-12-11 a SPEC-017 passou no CT-138 (roteiro manual, passos 46 a 55). O passo 52 achou vazia, em `/admin/audit`, a coluna de detalhes do evento "Assistente alterado"; a tela passou a mostrar os campos alterados, o nome antes e depois e o tamanho e o início do SHA-256 da descrição e do prompt, sem o texto (PR #26). Relatório: [`docs/qa/relatorios/2026-12-11-spec-017/`](https://github.com/cleitonsm/nexus/blob/main/docs/qa/relatorios/2026-12-11-spec-017/LEIAME.md).

Em 2026-12-13 o CT-112 da SPEC-013 rodou pela tela com duas credenciais Gemini reais (sem chave da OpenAI, por decisão do autor): teste das duas credenciais, um assistente com credencial própria e outro seguindo a padrão, troca da padrão com a lista de quem recua (D11) e o recuo na pergunta seguinte, conferidos pelo log do backend, sem chave no log. Relatório: [`docs/qa/relatorios/2026-12-13-spec-013/`](https://github.com/cleitonsm/nexus/blob/main/docs/qa/relatorios/2026-12-13-spec-013/LEIAME.md).

Também em 2026-12-13 a SPEC-018 fechou a ressalva de 2026-11-04: o resumo do PDF fictício de cerca de 40 mil tokens caiu de 335 s para 134,9 s com os resumos em paralelo, a avaliação do assistente piloto não regrediu e o CT-152 passou com contrato, relatório com OCR e ata fictícios. A validação corrigiu a auditoria do resumidor (rótulos e motivo da exclusão) e o 403 que a curadora recebia na página do resumidor. Relatório: [`docs/qa/relatorios/2026-12-13-spec-018/`](https://github.com/cleitonsm/nexus/blob/main/docs/qa/relatorios/2026-12-13-spec-018/LEIAME.md).

PRs #19 e #20 foram falhas controladas (caos) para exercitar o Nexus DevOps, fechadas sem merge.
