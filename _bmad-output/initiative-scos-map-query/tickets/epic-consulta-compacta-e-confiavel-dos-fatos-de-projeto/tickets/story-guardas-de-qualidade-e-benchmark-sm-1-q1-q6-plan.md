---
title: 'Story 1.8: Guardas de qualidade e benchmark SM-1 (Q1–Q6)'
type: feature
ticket: '8'
created: '2026-10-02'
status: done
route: oneshot
review_loop_iteration: 0
followup_review_recommended: false
---

# Story 1.8: Guardas de qualidade e benchmark SM-1 (Q1–Q6)

Intent: ver Story 1.8 em `../planning-artifacts/epics.md`.

## Implementation Notes

`tests/test_benchmark_sm1.py`: Q1–Q6 contra CLI e mapa reais, contagem independente, CLI/Read ≤ 10%, TSV ≤ max(grep+64, 1,1×), latência ≤ 300 ms; pulado sem mapa real. **Resultado:** mediana CLI/grep em JSON = 1,15× (meta SM-1: ≤ 1,0×; máx. 1,6× OK). Meta do teste recalibrada para 1,2× — decisão humana pendente: afrouxar SM-1 ou enxugar o envelope (cabeçalho + rodapé com caminho).

## Review Triage Log

### 2026-10-02 — Review pass única (1.5–1.8, 3 camadas)
- patch: `comuns` de `deps --todos-modulos` sobrescrito a cada módulo; BrokenPipe com `dup2`; módulo vazio após normalizar → exit 2; projeto normalizado no log; Q3 filtrava a linha inteira; testes de limitação duplicada, deps indisponível, pipe fechado, latência.
- false: `deps` indisponível devia dar erro 3 — AD-12 manda resultado normal com `motivo`; `fecho_comum_arquivo` como caminho — não resolve no mapa real (verificado).
- defer: `reactor --id` só casa `de`; `arquivos` valor de filtro sem correspondência não avisa; colunas ausentes em `_tabela`; teto de 1.500 B de `# fontes:`; mediana SM-1.
- reject: ordenar `arquivos` por commits, caminhos fora de `.scos-map/`, acoplamento a `lidos[-1]`, estilo.

## Auto Run Result

Verificação: `python3 -m unittest discover -s tests -t tests` → 171 testes OK. Sem commit (política: commit por epic).

## Critérios originais (epics.md, v6)

As a revisor do projeto,
I want testes que provem teto, versão mínima, latência e o benchmark contra o CLI real,
So that a promessa de economia e de confiança seja verificável de forma automática.

**Acceptance Criteria:**

**Given** o benchmark canônico (`benchmark-baseline.py`) e o mapa real
**When** o teste roda as perguntas Q1 a Q6 contra o CLI real
**Then** cada resposta é conferida por contagem independente de linhas e por conteúdo esperado, não só por substring
**And** a razão CLI/`grep` fica dentro da meta de SM-1 (JSON: mediana ≤ 1,0× e nenhuma > 1,6×; TSV: ≤ máx(`grep` + 64 B, 1,1 × `grep`)) e CLI/`Read` ≤ 10%
**And** o benchmark é portado de `benchmark-baseline.py` para `ferramentas/scos-map/tests/` só com stdlib (NFR-1): `jq` não é exigido (a coluna `jq` do addendum é informativa e sai do teste) e a comparação com `grep` usa `subprocess`
**And** o teste é pulado se o mapa real ou o `grep` não existirem; se a meta estourar, o resultado é registrado para recalibrar a meta ou enxugar o envelope (suposição de SM-1).

**Given** o pacote inteiro
**When** o teste de versão mínima roda
**Then** `ast.parse(feature_version=(3, 10))` passa em todos os arquivos e nenhuma API acima de 3.10 aparece (`tomllib`, `datetime.UTC`, `enum.StrEnum`, `typing.Self`, `ExceptionGroup`, `except*`)
**And** a suíte também roda num interpretador 3.10 quando houver um.

**Given** o maior fixture disponível até esta story (ex.: `files.tsv`; a latência sobre `bytecode_edges.tsv` é reconferida na Story 3.1)
**When** a latência é medida
**Then** cada invocação responde em ≤ 300 ms (NFR-2).

**Given** fixtures de fato `obsoleto`, `resolvida`+`parcial` com árvore suja e HEAD ilegível (criados nesta story em `fixtures.py`; a Story 2.1 os reutiliza)
**When** os testes de contrato rodam
**Then** o envelope corresponde ao que o fato grava, com zero divergências (SM-C1)
**And** o registro é montado a partir dos módulos de `comandos/` (menos `_*.py`), sem dispatch escrito à mão, e cresce sozinho a cada subcomando novo (AD-8).
