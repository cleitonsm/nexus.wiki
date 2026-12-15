# Nexus — Wiki do projeto

> Plataforma RAG corporativa: cada assistente responde **só** com trechos da própria base de documentos, filtrados pelos grupos de quem pergunta, e cita as fontes.

Esta wiki reúne num só lugar **para onde o projeto vai** (roteiro), **onde ele está** (status) e **como ele funciona** (documentação do software). O repositório continua sendo a fonte de verdade: cada página aponta para os documentos versionados em `docs/`.

## Comece por aqui

| Quero... | Página |
|---|---|
| Saber o que vem depois | [[Roteiro]] |
| Ver o que está pronto, pendente e em risco | [[Status Atual]] |
| Rodar o Nexus na minha máquina | [[Guia de Início Rápido]] |
| Entender a arquitetura | [[Arquitetura]] |
| Entender como o RAG e o isolamento funcionam | [[RAG e Isolamento de Conhecimento]] |
| Saber como uma mudança entra no projeto | [[Processo de Desenvolvimento]] |
| Consultar as decisões técnicas | [[Decisões de Arquitetura]] |
| Consultar as especificações | [[Especificações]] |
| Ver a qualidade do código e como ela é medida | [[Manutenibilidade]] |

## O Nexus em uma tela

- **Assistentes por área** — cada assistente tem base, prompt, modelo de LLM e parâmetros de recuperação próprios.
- **Respostas verificáveis** — citações `[n]` com documento, seção e página; sem evidência suficiente, o assistente diz que não sabe (fallback explícito).
- **Conhecimento protegido** — login corporativo pelo Keycloak; toda busca filtra os grupos do usuário e só documentos ativos.
- **Base viva** — curadores enviam, substituem e removem documentos; a ingestão é assíncrona, com OCR.
- **Qualidade medida** — conjunto de referência, linha de base e avaliação de não regressão (recall@5 0,984 e fidelidade 0,983 na validação final); manutenibilidade medida a cada PR, com portão no CI.
- **Privacidade na vetorização** — embeddings, busca esparsa, reranking e OCR rodam localmente; só a pergunta e os trechos recuperados vão ao LLM.
- **Resumidor de documentos** — assistente de sistema que resume Word, PDF e TXT pessoais e responde perguntas sobre eles.

## Situação em uma linha

**MVP e Evolução RAG Enterprise concluídos** (validação final `rc8`/`rc9`, 2026-10-25). Desde então o produto evolui por SPECs curtas: 24 especificadas, 19 implementadas, 1 substituída e 4 em rascunho (plano de melhoria da manutenibilidade). Detalhes em [[Status Atual]].

## Stack

FastAPI · SQLAlchemy 2 · PostgreSQL 16 · Qdrant · sentence-transformers · LangGraph · Keycloak 26 · Angular 20 + NgRx 20 · Tailwind CSS · Docker Compose · Jaeger / Prometheus / Grafana (perfil opcional).

---
Construído em ciclos incrementais, com documentação antes do código e cada decisão registrada como ADR.
