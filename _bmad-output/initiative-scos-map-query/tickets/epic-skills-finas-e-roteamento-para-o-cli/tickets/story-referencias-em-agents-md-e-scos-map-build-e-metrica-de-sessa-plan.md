---
title: 'Story 4.4: Referências em `AGENTS.md` e `scos-map-build`, e métrica de sessão'
type: feature
ticket: '4'
status: done
---

# Referências em `AGENTS.md` e `scos-map-build`, e métrica de sessão

O registro de construção v6 desta story não existe no repositório. O status vem do `sprint-status.yaml` da v6.


## Critérios originais (epics.md, v6)

As a agente (Claude Code),
I want que `AGENTS.md` e `scos-map-build` apontem para `scos-query` como skill de leitura,
So that eu encontre a única tabela de roteamento e a adoção seja medida.

**Acceptance Criteria:**

**Given** o `AGENTS.md` da raiz
**When** a story é fechada
**Then** a tabela de roteamento sai e entra uma linha apontando para a skill `scos-query`, sem outras mudanças de conteúdo.

**Given** a skill `scos-map-build`
**When** a story é fechada
**Then** só a referência na descrição muda, passando a apontar para `scos-query` como skill de leitura, e o restante fica intacto.

**Given** o benchmark de sessão (Q1, Q5, Q6, Q7 e Q9, com a skill carregada uma vez, os `--help` usados e todas as saídas)
**When** é executado
**Then** o total fica em ≤ 10% do total da mesma sessão via `Read`, incluindo as 10,6KB do `SKILL.md` antigo no lado do `Read` (SM-C2)
**And** o total contra o `grep` é registrado como informação, sem meta
**And** o procedimento de verificação de SM-2 (20 perguntas em 5 sessões, por quem revisa) fica documentado para a pós-adoção.
