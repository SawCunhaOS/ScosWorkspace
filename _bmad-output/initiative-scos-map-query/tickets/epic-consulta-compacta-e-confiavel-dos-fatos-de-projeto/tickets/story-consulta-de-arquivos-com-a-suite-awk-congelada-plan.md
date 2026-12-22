---
title: 'Story 1.6: Consulta de `arquivos` com a suíte `awk` congelada'
type: feature
ticket: '6'
created: '2026-10-02'
status: done
route: oneshot
review_loop_iteration: 0
followup_review_recommended: false
---

# Story 1.6: Consulta de arquivos com a suíte awk congelada

Intent: ver Story 1.6 em `../planning-artifacts/epics.md`.

## Implementation Notes

`comandos/arquivos.py` (`--em-modulo`, `--kind`, `--commits-90d-min`), `Mapa.arquivos`. Teste de compatibilidade com os awk de FR-2 no fixture; no mapa real: 302 e 18 linhas, iguais ao awk.

## Review Triage Log

### 2026-10-02 — Review pass única (1.5–1.8, 3 camadas)
- patch: `comuns` de `deps --todos-modulos` sobrescrito a cada módulo; BrokenPipe com `dup2`; módulo vazio após normalizar → exit 2; projeto normalizado no log; Q3 filtrava a linha inteira; testes de limitação duplicada, deps indisponível, pipe fechado, latência.
- false: `deps` indisponível devia dar erro 3 — AD-12 manda resultado normal com `motivo`; `fecho_comum_arquivo` como caminho — não resolve no mapa real (verificado).
- defer: `reactor --id` só casa `de`; `arquivos` valor de filtro sem correspondência não avisa; colunas ausentes em `_tabela`; teto de 1.500 B de `# fontes:`; mediana SM-1.
- reject: ordenar `arquivos` por commits, caminhos fora de `.scos-map/`, acoplamento a `lidos[-1]`, estilo.

## Auto Run Result

Verificação: `python3 -m unittest discover -s tests -t tests` → 171 testes OK. Sem commit (política: commit por epic).

## Critérios originais (epics.md, v6)

As a agente (Claude Code),
I want filtrar `files.tsv` por módulo, tipo e número de commits,
So that eu ache arquivos quentes ou de um módulo sem rodar `awk` sobre o TSV inteiro.

**Acceptance Criteria:**

**Given** um fixture de `files.tsv`
**When** o agente roda `arquivos <projeto>` sem filtro
**Then** a saída traz `path \t kind \t module \t commits_90d`, limitada pelo teto de FR-9, com `# aviso:` "histórico de arquivo não está no mapa".

**Given** as três consultas `awk` congeladas de FR-2
**When** são reproduzidas como `--em-modulo organization --kind codigo` e `--commits-90d-min 6`
**Then** cada uma devolve exatamente as linhas que o `awk` equivalente devolveria sobre o mesmo fixture (teste de compatibilidade)
**And** `--commits-90d-min` aceita comparação numérica e `--em-modulo` filtra a coluna `module`, sem escolher o módulo do fato.

**Given** coluna ou valor de filtro inválido
**When** o comando roda
**Then** sai erro de uma linha, sem traceback, e o rodapé de truncamento sugere uma flag desta tabela.
