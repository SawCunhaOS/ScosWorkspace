---
title: 'Story 1.7: Consulta de `deps` com união de transitivas'
type: feature
ticket: '7'
created: '2026-10-02'
status: done
route: oneshot
review_loop_iteration: 0
followup_review_recommended: false
---

# Story 1.7: Consulta de deps com união de transitivas

Intent: ver Story 1.7 em `../planning-artifacts/epics.md`.

## Implementation Notes

`comandos/deps.py` (`--ga`, `--todos-modulos`), `Mapa.deps`, `# fontes:` agrupado (máx. 12) e `# limitacao:` deduplicado no render. `--todos-modulos --ga protobuf` = 26 linhas, igual ao awk. `fecho_comum_arquivo` do gerador não é caminho confiável; o caminho do projeto é fixo.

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
I want consultar as dependências de um módulo juntando diretas e transitivas,
So that eu nunca conclua "não usa X" a partir de só uma das tabelas.

**Acceptance Criteria:**

**Given** `deps.tsv` do módulo e `facts/_transitivas_comuns.tsv` do projeto
**When** o agente roda `deps <projeto> <módulo>`
**Then** a saída une as duas fontes, com linhas `ga \t versão \t scope \t origem` e a marca `[transitiva]`, e o `_transitivas_comuns.tsv` é lido uma vez, em seção própria `transitivas` (AD-3)
**And** `--ga` filtra por coordenada (substring).

**Given** `--todos-modulos`
**When** o agente roda `deps <projeto> --todos-modulos --ga jjwt`
**Then** o comando percorre todos os módulos do projeto, substitui o módulo posicional, e reproduz o resultado do `awk` congelado de FR-2
**And** `--todos-modulos` não existe em outros subcomandos (AD-10).

**Given** o subcomando lê mais de um fato
**When** o envelope é montado
**Then** o cabeçalho mostra o pior caso de `confianca` e `estado` (ordens de AD-4) e a linha `# fontes: <arquivo>(<confianca>,<estado>) …` lista cada um, agrupada (`deps.tsv×8`) e limitada a 12 linhas e 1.500 bytes (`… +N fontes`)
**And** se qualquer fato da união estiver ausente, sai erro 3 citando qual, nunca união parcial (AD-12).

**Given** o `--help deps`
**When** o agente o lê
**Then** explica a coluna `origem` (`effective-pom`) e a armadilha das transitivas.
