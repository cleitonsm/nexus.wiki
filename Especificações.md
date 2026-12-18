# Especificações (SPECs)

Índice das especificações SDD. O status vivo de cada uma está em [[Status Atual]]; o índice versionado, em [`specs/README.md`](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/README.md).

## Documentos de base

- [Requisitos funcionais](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/requisitos-funcionais.md) · [não funcionais](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/requisitos-nao-funcionais.md) · [regras de negócio](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/regras-de-negocio.md)
- [Histórias de usuário](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/historias-de-usuario.md) · [casos de uso](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/casos-de-uso.md) · [critérios de aceitação](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/criterios-de-aceitacao.md)
- [Estratégia de testes](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/estrategia-de-testes.md)
- Negócio: [visão do produto](https://github.com/cleitonsm/nexus/blob/main/docs/negocio/visao-produto.md) · [problema e solução](https://github.com/cleitonsm/nexus/blob/main/docs/negocio/problema-e-solucao.md) · [público-alvo](https://github.com/cleitonsm/nexus/blob/main/docs/negocio/publico-alvo.md) · [escopo do MVP](https://github.com/cleitonsm/nexus/blob/main/docs/negocio/escopo-mvp.md) · [escopo RAG Enterprise](https://github.com/cleitonsm/nexus/blob/main/docs/negocio/escopo-rag-enterprise.md) · [glossário](https://github.com/cleitonsm/nexus/blob/main/docs/negocio/glossario.md)

## Evolução RAG Enterprise

| SPEC | Tema | Requisitos | Plano |
|---|---|---|---|
| [001](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-001-avaliacao-e-linha-de-base.md) | Avaliação e linha de base | RF-24 a 27 | — |
| [002](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-002-recuperacao-semantica.md) | Recuperação semântica | RF-28 a 32 | [plano](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-002-plano-de-implementacao.md) |
| [003](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-003-busca-hibrida-reranking-citacoes.md) | Busca híbrida, reranking e citações | RF-33 a 39 | [plano](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-003-plano-de-implementacao.md) |
| [004](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-004-autenticacao-e-controle-de-acesso.md) | Autenticação e controle de acesso | RF-40 a 47 | [plano](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-004-plano-de-implementacao.md) |
| [005](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-005-ingestao-e-ciclo-de-vida.md) | Ingestão e ciclo de vida | RF-48 a 55 | [plano](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-005-plano-de-implementacao.md) |
| [006](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-006-operacao-e-governanca.md) | Operação e governança | RF-56 a 63 | [plano](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-006-plano-de-implementacao.md) |
| [007](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-007-endurecimento.md) | Endurecimento | RF-64 a 67 | — |
| [008](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-008-configuracao-do-llm.md) | Configuração do LLM (substituída pela 013) | RF-68 a 72 | — |
| [009](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-009-robustez-llm-grupos-qdrant.md) | Robustez do LLM, grupos e Qdrant | RF-73, 74 | — |

## Evolução do produto

| SPEC | Tema | Requisitos | Plano |
|---|---|---|---|
| [010](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-010-navegacao-e-menu-de-administracao.md) | Navegação e menu de Administração | RF-75 a 78 | — |
| [011](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-011-tema-de-login-do-keycloak.md) | Tema de login do Keycloak | RF-79 a 81 | — |
| [012](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-012-dispositivos-normativos-e-formato-de-resposta.md) | Dispositivos normativos e formato da resposta | RF-82 a 86 | [plano](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-012-plano-de-implementacao.md) |
| [013](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-013-chaves-de-llm-e-parametros-por-assistente.md) | Chaves de LLM e parâmetros por assistente | RF-87 a 95 | [plano](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-013-plano-de-implementacao.md) |
| [014](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-014-exclusao-de-assistente-e-modal-de-confirmacao.md) | Exclusão de assistente e modal de confirmação | RF-96 a 99 | — |
| [015](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-015-barra-lateral-no-padrao-gemini.md) | Barra lateral compacta | RF-100 a 102 | — |
| [016](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-016-acesso-rapido-a-assistentes-na-tela-inicial.md) | Acesso rápido na tela inicial | RF-103 a 107 | [plano](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-016-plano-de-implementacao.md) |
| [017](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-017-edicao-de-nome-descricao-e-prompt-do-assistente.md) | Edição do assistente | RF-108 a 111 | [plano](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-017-plano-de-implementacao.md) |
| [018](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-018-resumidor-de-documentos.md) | Resumidor de documentos | RF-112 a 120 | [plano](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-018-plano-de-implementacao.md) |
| [019](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-019-continuacao-dispositivos-normativos.md) | Norma fora da base, redação antiga e ADCT | RF-121 a 124 | — |
| [020](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-020-medicao-continua-de-manutenibilidade.md) | Medição contínua de manutenibilidade e portão de qualidade | RF-125 a 128, RNF-42 | [plano](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-020-plano-de-implementacao.md) |
| [021](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-021-langgraph-atras-de-porta-e-decomposicao-do-chat.md) | LangGraph atrás de uma porta e decomposição do chat | RNF-43, RNF-44 | [plano](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-021-plano-de-implementacao.md) |
| [022](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-022-store-ngrx-por-fatia-e-fronteiras-do-frontend.md) | Store NgRx por fatia e fronteiras do frontend | RNF-45 | [plano](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-022-plano-de-implementacao.md) · [validação](https://github.com/cleitonsm/nexus/blob/main/docs/qa/relatorios/2026-12-17-spec-022-pr6/LEIAME.md) |
| [023](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-023-hotspots-do-backend.md) | Hotspots do backend: repositórios, portas e funções complexas | RNF-46 | [plano](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-023-plano-de-implementacao.md) · [validação](https://github.com/cleitonsm/nexus/blob/main/docs/qa/relatorios/2026-12-17-spec-023/LEIAME.md) |
| [024](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-024-testes-de-fronteira-e-reforco-de-mutacao.md) | Testes de fronteira e reforço da mutação | RNF-47 | [plano](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-024-plano-de-implementacao.md) · [validação](https://github.com/cleitonsm/nexus/blob/main/docs/qa/relatorios/2026-12-16-spec-024/LEIAME.md) |

Nova SPEC: siga o ciclo em [[Processo de Desenvolvimento]]. No Claude Code, a skill `conducting-nexus-specs` conduz o fluxo completo, do pedido à release, e cobra cada portão.
