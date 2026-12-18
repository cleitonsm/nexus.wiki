# Releases

O Nexus usa **versionamento semântico** e agrupa as entregas por **data de entrega**. Cada release tem um milestone no GitHub, uma tag e uma página de release com as notas. Cada SPEC tem uma issue que liga a SPEC, os PRs e o relatório de validação.

**Onde acompanhar**
- Quadro do projeto: [Nexus — Roadmap](https://github.com/users/cleitonsm/projects/5), com as visões Tabela por release, Quadro (por status) e Roadmap (linha do tempo).
- Notas de cada versão: [GitHub Releases](https://github.com/cleitonsm/nexus/releases) e o [`CHANGELOG.md`](https://github.com/cleitonsm/nexus/blob/main/CHANGELOG.md).
- Horas de cada entrega e o parâmetro de estimativa: [[Esforço e Planejamento]].

## Versões publicadas

| Release | Data | Conteúdo | Issues | Horas | Notas |
|---|---|---|---|---|---|
| v1.0.0 — MVP | 01/05/2026 | Chat RAG com uma base por assistente | [#50](https://github.com/cleitonsm/nexus/issues/50) | 4,8 | [release](https://github.com/cleitonsm/nexus/releases/tag/v1.0.0) |
| v2.0.0 — RAG Enterprise | 23/10/2026 | SPEC-001 a 009 e campanha final (`rc8`/`rc9`) | [milestone](https://github.com/cleitonsm/nexus/milestone/2?closed=1) | 22,6 | [release](https://github.com/cleitonsm/nexus/releases/tag/v2.0.0) |
| v2.1.0 — Administração e experiência | 29/10/2026 | SPEC-010 a 017 | [milestone](https://github.com/cleitonsm/nexus/milestone/3?closed=1) | 17,9 | [release](https://github.com/cleitonsm/nexus/releases/tag/v2.1.0) |
| v2.2.0 — Resumidor e Nexus DevOps | 17/11/2026 | SPEC-018 e ADR 0015 | [milestone](https://github.com/cleitonsm/nexus/milestone/4?closed=1) | 7,8 | [release](https://github.com/cleitonsm/nexus/releases/tag/v2.2.0) |
| v2.3.0 — Normativos e fechamento das validações | 13/12/2026 | SPEC-019 e validações de dezembro (PRs #23 a #30) | [milestone](https://github.com/cleitonsm/nexus/milestone/5?closed=1) | 7,5 | [release](https://github.com/cleitonsm/nexus/releases/tag/v2.3.0) |

A v2.0.0 foi marcada no merge do PR #1, um dia antes da campanha final. A campanha validou o mesmo código depois, sem mudá-lo.

## Próxima: v2.4.0

[Milestone v2.4.0](https://github.com/cleitonsm/nexus/milestone/6), sem data. Pendências levantadas nas validações:

| Issue | Item | Estimativa |
|---|---|---|
| [#53](https://github.com/cleitonsm/nexus/issues/53) | CT-88: seletor de idioma no login | até 1 h |
| [#54](https://github.com/cleitonsm/nexus/issues/54) | Aprovar ou ajustar a ADR 0015 | ✅ aceita em 2026-12-15 (PR #73) |
| [#72](https://github.com/cleitonsm/nexus/issues/72) | SPEC-020, medição contínua de manutenibilidade | ✅ entregue em 2026-12-15 (PR #74); 5,0 h estimadas, 3,1 h realizadas |
| [#60](https://github.com/cleitonsm/nexus/issues/60) | SPEC-021, LangGraph atrás de uma porta e decomposição do chat | ✅ entregue em 2026-12-16 (PR #77); 6,3 h estimadas, 2,6 h realizadas |
| [#78](https://github.com/cleitonsm/nexus/issues/78) | SPEC-024, testes de fronteira e reforço da mutação | ✅ entregue em 2026-12-17 (PR #79); 5,0 h estimadas, 2,9 h realizadas (mínimo) |
| [#84](https://github.com/cleitonsm/nexus/issues/84) | SPEC-022, store NgRx por fatia e fronteiras do frontend | ✅ entregue em 2026-12-18 (PRs #85 a #90 e #92); 5,7 h estimadas, 3,8 h realizadas |
| [#81](https://github.com/cleitonsm/nexus/issues/81) | SPEC-023, hotspots do backend | ✅ entregue em 2026-12-17 (PR #82); 4,4 h estimadas, 4,2 h realizadas |
| [#55](https://github.com/cleitonsm/nexus/issues/55) | Citações do resumidor em documento pequeno | até 4 h |
| [#56](https://github.com/cleitonsm/nexus/issues/56) | 401/402 do provedor de LLM como falha definitiva | até 4 h |
| [#57](https://github.com/cleitonsm/nexus/issues/57) | Título das conversas do resumidor nos Recentes | até 2 h |
| [#58](https://github.com/cleitonsm/nexus/issues/58) | Pré-condição do roteiro de boas-vindas do resumidor | até 1 h |

Os candidatos do Ciclo 2 estão nas issues [#59 a #67](https://github.com/cleitonsm/nexus/issues?q=is%3Aissue+label%3Abacklog+no%3Amilestone), sem milestone, na coluna "Ideias (Ciclo 2)" do quadro.

## Como uma entrega nova entra no rastreio

1. **Issue**: abra pelo modelo **SPEC** (`.github/ISSUE_TEMPLATE/spec.md`), com as horas estimadas e o porte calculados pela regra de [[Esforço e Planejamento]].
2. **SPEC**: escreva e aprove a SPEC em `docs/especificacao/specs/` antes do código (SDD).
3. **Quadro**: coloque a issue no milestone da release e no [projeto](https://github.com/users/cleitonsm/projects/5); o Status passa de Backlog para Em andamento.
4. **PR**: cite a issue no PR (`Closes #NN`); ao mesclar, a issue fecha e o Status vai para Concluído.
5. **Fechamento**: registre a data de entrega e as horas realizadas na issue e no quadro.
6. **Release**: com o milestone completo, crie a tag e a release no GitHub e acrescente a seção no `CHANGELOG.md`.
