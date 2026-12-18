# Roteiro

O Nexus avança em **ciclos**. Cada ciclo é planejado em documentos versionados e cada entrega passa por uma SPEC aprovada antes do código (ver [[Processo de Desenvolvimento]]). Esta página mostra o caminho percorrido e o que está à frente.

**Acompanhamento**: o planejamento e o histórico ficam no quadro [Nexus — Roadmap](https://github.com/users/cleitonsm/projects/5) (milestones por release, issues por SPEC e backlog). As versões publicadas e as notas estão em [[Releases]].

> Os itens de "Próximos passos" e "Ciclo 2" são **candidatos** levantados nas validações e na gestão de riscos. Não têm data comprometida: cada um vira SPEC quando o autor decidir priorizá-lo.

## Linha do tempo

```mermaid
timeline
    title Nexus
    MVP : Fundação documental e ADRs : Docker Compose : Domínio e persistência : Ingestão e RAG : LangGraph : Angular + NgRx : E2E do MVP
    Evolução RAG Enterprise (out/2026) : SPEC-001 Avaliação e linha de base : SPEC-002 Recuperação semântica : SPEC-003 Híbrida, reranking e citações : SPEC-004 Keycloak e acesso por grupos : SPEC-005 Ingestão assíncrona e ciclo de vida : SPEC-006 Operação e governança : Validação final rc8/rc9
    Evolução do produto (out-dez/2026) : SPEC-010 a 017 Navegação, tema, normativos, chaves de LLM, exclusão, barra lateral, acesso rápido, edição : SPEC-018 Resumidor de documentos : SPEC-019 Norma fora da base, redação antiga e ADCT
    DevOps com GenAI (nov-dez/2026) : ADR 0015 Nexus DevOps (aceita em dez/2026)
    Manutenibilidade (dez/2026) : Medição ISO/IEC 25010 : Processo SDD com validação antes do merge : SPEC-020 Medição contínua e portão de qualidade : SPEC-021 LangGraph atrás de uma porta : SPEC-024 Testes de fronteira e mutação : SPEC-023 Hotspots do backend : SPEC-022 Store NgRx por fatia
    Ciclo 2 : Desempenho da indexação : Arquitetura e manutenção : Lacunas aceitas
```

## Concluído

### MVP
Criar assistente → enviar documentos → conversar com respostas ancoradas no conteúdo → retomar o histórico. Plano: [`plano-incremental.md`](https://github.com/cleitonsm/nexus/blob/main/docs/plano-incremental.md) (etapas 1 a 8).

### Evolução RAG Enterprise
De "demonstrar que funciona" para "poder ser adotado por uma organização". Seis fases (SPEC-001 a 006) mais endurecimento e robustez (SPEC-007 a 009), validadas na campanha final:
- `validacao-final-rc8` (2026-10-24): V0 a V8 aprovadas;
- `validacao-final-rc9` (2026-10-25): cobertura de 95%, Angular 20 e E2E aprovados.

Resultado: 86 requisitos verificados, 84 aprovados, RNF-02 como limitação aceita e RNF-11 com ressalva. Ver [`plano-de-conclusao.md`](https://github.com/cleitonsm/nexus/blob/main/docs/plano-de-conclusao.md) e o [RESUMO da validação](https://github.com/cleitonsm/nexus/blob/main/docs/qa/relatorios/2026-10-24-rc8/RESUMO-validacao-final.md).

### Evolução do produto
| SPEC | Entrega |
|---|---|
| 010 | Navegação da barra lateral e menu de Administração |
| 011 | Tema de login do Keycloak no padrão visual do Nexus |
| 012 | Dispositivos normativos (artigos, incisos) na recuperação e formato da resposta |
| 013 | Várias chaves de LLM; modelo e parâmetros de recuperação por assistente |
| 014 | Exclusão de assistente com a base vetorial e modal de confirmação padrão |
| 015 | Barra lateral compacta com ícones e tooltips |
| 016 | Acesso rápido a assistentes na tela inicial |
| 017 | Edição de nome, descrição e prompt do assistente |
| 018 | Resumidor de documentos (assistente de sistema e documento pessoal) |
| 019 | Continuação dos normativos: norma fora da base, redação antiga e ADCT |

### Nexus DevOps (GenAI no CI/CD)
Workflow `nexus-devops` que diagnostica falhas de lint/testes, resume PRs verdes e analisa alertas de observabilidade. A IA **só comenta, nunca bloqueia**. Entregue nos PRs #18 e #22; a [ADR 0015](https://github.com/cleitonsm/nexus/blob/main/docs/arquitetura/adrs/0015-genai-no-pipeline-de-ci-cd.md) foi **aceita** em 2026-12-15 (PR #73).

### Manutenibilidade, etapa 1
A primeira medição (2026-12-15) mostrou código simples e bem testado, com o ponto fraco no processo: 5 de 12 entregas voltaram para correção depois do merge. Em resposta, o processo passou a exigir a validação de todos os casos de teste antes do merge, e a SPEC-020 colocou a medição no CI (PR #74). Detalhes em [[Manutenibilidade]].

## Próximos passos (fechar o que está aberto)

1. **Teste pendente**: CT-88 (troca de idioma no login, SPEC-011: o realm em execução deixou de mostrar o seletor de idioma) ([#53](https://github.com/cleitonsm/nexus/issues/53)). O CT-112 (SPEC-013) foi aprovado em 2026-12-13 com duas credenciais Gemini (PR #28).
2. **Decidir sobre as citações do resumidor em documento pequeno** (SPEC-018): o resumo cita o lote de 4 a 8 mil tokens (RN-62 e RN-63), então um documento que cabe num lote só sai com uma citação única, mesmo para conteúdo de outras páginas ([#55](https://github.com/cleitonsm/nexus/issues/55)).
3. Tratar respostas 401/402 do provedor de LLM como falha definitiva, sem as três tentativas ([#56](https://github.com/cleitonsm/nexus/issues/56)).
4. Observações da validação da SPEC-018: título das conversas do resumidor nos Recentes ([#57](https://github.com/cleitonsm/nexus/issues/57)) e pré-condição do roteiro de boas-vindas ([#58](https://github.com/cleitonsm/nexus/issues/58)).

Esses itens formam o milestone [v2.4.0](https://github.com/cleitonsm/nexus/milestone/6), junto com a SPEC-020 (entregue).

## Plano de melhoria da manutenibilidade ([#69](https://github.com/cleitonsm/nexus/issues/69))

SPECs em rascunho, à espera das decisões do autor. Cada uma ataca um achado da medição e tem meta mensurável. Ordem do épico: 024, 023, 021; a 022 pode correr em paralelo.

| SPEC | Ataca | Meta |
|---|---|---|
| [021](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-021-langgraph-atras-de-porta-e-decomposicao-do-chat.md) | `langgraph` na camada de aplicação (RNF-11, risco R23) e o caso de uso do chat (WMC 98) | zero violações de camada no backend ✅ entregue (PR #77) |
| [022](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-022-store-ngrx-por-fatia-e-fronteiras-do-frontend.md) | Loja NgRx única: cinco arquivos mudam juntos em 81% a 97% dos commits | store por fatia; zero violações no frontend; ✅ feito: 6 fatias, 0 violações e 0 funções acima dos limites (PRs #85 a #90 e #92) |
| [023](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-023-hotspots-do-backend.md) | `repositories.py` (MI 3,5), `interfaces.py` e funções complexas | nenhum módulo com MI abaixo de 10; ✅ feito: menor MI 11,1 e 0 funções acima dos limites (PR #82) |
| [024](https://github.com/cleitonsm/nexus/blob/main/docs/especificacao/specs/SPEC-024-testes-de-fronteira-e-reforco-de-mutacao.md) | Limites sem teste de fronteira (operador de constante é o que mais sobrevive) | mutação de 85% no domínio e 80% na aplicação; ✅ feito: 92,4% e 88,3% (PR #79) |

## Ciclo 2 (candidatos)

Cada candidato tem uma issue de backlog sem milestone ([#59 a #67](https://github.com/cleitonsm/nexus/issues?q=is%3Aissue+label%3Abacklog+no%3Amilestone)), na coluna "Ideias (Ciclo 2)" do quadro.

| Tema | Candidato | Origem |
|---|---|---|
| Desempenho | Indexação mais rápida em CPU: fragmentação sem recontagem de tokens, modelo de embedding otimizado (ONNX/quantizado) ou GPU | RNF-02, PC-D11, riscos R10 e R24 |
| Arquitetura | ~~Colocar o LangGraph atrás de uma porta~~: feito na SPEC-021 (PR #77) | RNF-11, risco R23 |
| Manutenção | Acompanhar o fim de suporte do Angular 20 | Risco R22, PC-D12 |
| Ingestão | Extrair tabelas de PDF com estrutura | D11 da SPEC-005 |
| Governança | Limite de uso atômico | C2 |
| Operação | Backup replicado fora do host; `/metrics` protegido fora do ambiente local | D5 da SPEC-006, C9 |
| Curadoria | Tela de versões substituídas de documentos | D5 da SPEC-005 |
| Qualidade | Recalibrar a nota mínima de relevância com o conjunto ampliado e dados reais | README, Limitações |
| Interface | Migrar a confirmação inline de exclusão de documentos para o modal padrão | SPEC-014 |

## Como propor um item

Abra uma [issue](https://github.com/cleitonsm/nexus/issues) descrevendo o problema (não a solução). Se priorizado, o item ganha uma SPEC em `docs/especificacao/specs/` e entra nesta página.
