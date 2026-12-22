---
title: 'Story 4.1: `--help` geral e `--help confianca`'
type: feature
ticket: '1'
status: done
---

# `--help` geral e `--help confianca`

O registro de construção v6 desta story não existe no repositório. O status vem do `sprint-status.yaml` da v6.


## Critérios originais (epics.md, v6)

As a agente (Claude Code),
I want ler a legenda do envelope e a lista de subcomandos direto do CLI,
So that a skill não precise carregar formato, exemplos nem legenda.

**Acceptance Criteria:**

**Given** o registro dos módulos de `comandos/` (menos `_*.py`)
**When** o agente roda `--help`
**Then** lista os 13 subcomandos com a `PERGUNTA` de cada um, sem dispatch escrito à mão (AD-8).

**Given** `--help confianca`
**When** é lido
**Then** traz a legenda de `confianca`, `estado` (incluindo `desconhecido`), `completude`, `desvios`, `base` e `nao_aplicavel` como resultado legítimo, em no máximo 2.500 bytes
**And** o `--help` de cada subcomando tem no máximo 1.500 bytes, com teste.

**Given** as regras do inventário que dependem do `--help` (`docs`, `arquivos`, `deps`, `conflitos`, `snapshots`, `tests`, `bytecode`, `callgraph`)
**When** a suíte roda
**Then** cada `--help` cobre as regras que o inventário do addendum atribui a ele.
