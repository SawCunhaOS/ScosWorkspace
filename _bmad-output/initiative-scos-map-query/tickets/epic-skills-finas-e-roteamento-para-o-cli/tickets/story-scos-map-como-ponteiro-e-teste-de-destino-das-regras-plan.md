---
title: 'Story 4.3: `scos-map` como ponteiro e teste de destino das regras'
type: feature
ticket: '3'
status: done
---

# `scos-map` como ponteiro e teste de destino das regras

O registro de construção v6 desta story não existe no repositório. O status vem do `sprint-status.yaml` da v6.


## Critérios originais (epics.md, v6)

As a mantenedor do workspace,
I want reduzir a skill `scos-map` a um ponteiro curto sem perder nenhuma regra,
So that o custo de contexto caia e as regras de alto risco continuem entregues ao agente.

**Acceptance Criteria:**

**Given** `.claude/skills/scos-map/SKILL.md`
**When** a suíte conta tamanho
**Then** a descrição tem no máximo 300 caracteres e o corpo no máximo 30 linhas e 2.000 caracteres, apontando para `scos-query` e citando `status` do `scos-map.py`.

**Given** o inventário do `SKILL.md` antigo (218 linhas) no addendum
**When** o teste de inventário roda
**Then** cobre todas as seções do `SKILL.md` antigo, cada uma com destino (CLI, `--help`, `scos-query`, `scos-map-build` ou descartada com motivo) e cada regra de "Regras que evitam conclusão errada" tem destino registrado
**And** cada regra aparece na saída do subcomando (`# aviso:` ou `# limitacao:`) ou em uma das duas skills.

**Given** as regras de alto risco ("não usa X", "está testada", "está obsoleto")
**When** o teste de destino roda
**Then** estar só no `--help` não basta: a regra aparece na saída do subcomando ou na skill.
