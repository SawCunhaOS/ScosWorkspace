---
title: 'Story 4.2: Skill `scos-query` com a tabela única de roteamento'
type: feature
ticket: '2'
status: done
---

# Skill `scos-query` com a tabela única de roteamento

O registro de construção v6 desta story não existe no repositório. O status vem do `sprint-status.yaml` da v6.


## Critérios originais (epics.md, v6)

As a agente (Claude Code),
I want uma skill curta que me diga qual subcomando chamar para cada pergunta,
So that eu use o CLI primeiro e deixe `Read` do fato bruto como último recurso.

**Acceptance Criteria:**

**Given** `.claude/skills/scos-query/SKILL.md`
**When** a suíte conta tamanho
**Then** a descrição tem no máximo 300 caracteres e o corpo (sem frontmatter) no máximo 30 linhas e 2.000 caracteres
**And** o corpo contém só: regra de chamar o CLI direto, comando literal (`python3 ferramentas/scos-map/scos-map-query.py <subcomando> ...`), a tabela de roteamento, o aviso de `--all` e uma linha para perguntas abertas (ler `index.json`, `_reactor.json` e o `layout.json` dos maiores módulos).

**Given** a tabela de roteamento
**When** o teste a compara com o registro
**Then** tem exatamente 13 linhas, os `NOME` e as `PERGUNTA` do registro (`arestas` separada de `bytecode`), e divergência falha a suíte (AD-8)
**And** linha sem subcomando só vale com exceção motivada na própria tabela
**And** traz o aviso do tamanho dos fatos grandes (ex.: `config.json` ≈ 142KB) e o fallback `grep`/`awk` para TSV, nunca `Read` do TSV inteiro.
