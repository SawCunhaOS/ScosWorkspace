---
title: 'Story 1.4: Consulta de `config` e `docs`'
type: feature
ticket: '4'
created: '2026-10-02'
status: done
route: oneshot
review_loop_iteration: 0
context:
- '{project-root}/_bmad-output/initiative-scos-map-query/archive-v6/epic-1-context.md'
- '{project-root}/_bmad-output/initiative-scos-map-query/architecture-scos-map-query-2026-10-02/architecture-scos-map-query-2026-10-02.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** achar onde mora a configuração ou a documentação de um módulo exige abrir `config.json` (≈142KB) ou `docs.json` inteiros.

**Approach:** subcomandos `config <projeto> <módulo> [--prefixo]` (`path`, `bytes`; valores nunca aparecem) e `docs <projeto> <módulo> [--texto] [--prefixo]` (`path`, `título`, `subtipo`; `--texto` sem diferenciar maiúsculas em path ou título), com `# aviso:` ≤ 100 B em `docs`, `# limitacao:` pela `completude` parcial, `--help` com `EXEMPLO` de 3–5 linhas (e subtipos e regra de documento antigo em `docs`), sem resultado = cabeçalho + zero linhas + rodapé, filtro inválido = uma linha de erro.

</frozen-after-approval>

## Implementation Notes

- Novos: `comandos/config.py`, `comandos/docs.py`; `Mapa.config`/`Mapa.docs` em `fatos.py`; fixtures `CONFIG_APP`/`DOCS_APP`; goldens `config.txt`/`docs.txt`. Suíte: 144 testes OK; smoke no mapa real (`flow-organization-boot` tem `config`, não tem `docs` → erro 3 por AD-12).
- `total` da seção = linhas que casam com o filtro (AD-2), então com `--prefixo`/`--texto` o cabeçalho mostra `(m de m)`.

## Review Triage Log

- medium (corrigido): `EXEMPLO` mostrava `(2 de 3)`/`(2 de 4)`, incompatível com AD-2 — exemplos ajustados.
- medium (corrigido): `--texto "-"` casava o placeholder de título ausente — filtro agora usa o título cru.
- low (corrigido): cópia inútil da lista em `config.py`.
- false: TSV quebrado por tab/newline no título — `render.montar` aplica `tsv_clean` a toda célula.
- false: regra de documento antigo sem dados — AC pede só que o `--help` a explique.
- low (rejeitado): `fonte=mapa.lidos[-1]` frágil, subtipos copiados à mão, testes extras de caminhos de falha e `completude` em `config`, prefixo sensível a caixa e relativo à raiz do repo — sem caso real hoje.

## Critérios originais (epics.md, v6)

As a agente (Claude Code),
I want listar arquivos de configuração e documentação por prefixo ou termo,
So that eu ache onde mora a config ou a doc sem abrir `config.json` (≈142KB) nem `docs.json`.

**Acceptance Criteria:**

**Given** um fixture de `config.json`
**When** o agente roda `config <projeto> <módulo>`
**Then** a saída traz `path \t bytes` por arquivo, valores nunca aparecem, e `--prefixo` filtra por prefixo de `path`
**And** o golden e o `EXEMPLO` real de 3–5 linhas no `--help` passam.

**Given** um fixture de `docs.json`
**When** o agente roda `docs <projeto> <módulo>`
**Then** a saída traz `path \t título \t subtipo`, `--texto` filtra por termo em `path` ou título sem diferenciar maiúsculas e `--prefixo` filtra por prefixo
**And** a saída traz a linha `# aviso:` de até 100 bytes ("frontmatter lido literalmente; sem status não é rascunho") e a `completude` parcial gera `# limitacao:` (FR-5)
**And** o `--help docs` explica os subtipos e a regra de documento antigo ao lado de código recente.

**Given** um filtro sem resultado ou inválido
**When** o comando roda
**Then** o sem resultado traz cabeçalho, zero linhas e rodapé com as fontes consultadas, e o inválido sai em uma linha de erro, sem traceback (FR-2).
