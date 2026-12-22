---
type: initiative
title: 'scos-map-query: consulta compacta sobre o scos-map'
sources:
- _bmad-output/initiative-scos-map-query/prd-SawCunhaOS-Workspace-2026-09-14/prd-SawCunhaOS-Workspace-2026-09-14.md
companions:
- _bmad-output/initiative-scos-map-query/prd-SawCunhaOS-Workspace-2026-09-14/addendum.md
- _bmad-output/initiative-scos-map-query/architecture-scos-map-query-2026-10-02/architecture-scos-map-query-2026-10-02.md
status: done
risk: low
---

# scos-map-query: consulta compacta sobre o scos-map

## Description

CLI Python de consulta entre o agente e o `.scos-map/`. Recebe um tipo de fato e devolve texto compacto, com envelope de confiança e teto de saída, sem abrir o fato bruto inteiro.

## Outcome

O agente responde perguntas de organização de código dos repositórios SCOS gastando menos contexto do que com o `Read` do fato, sem perder o sinal de confiança.

## Requirements

- R1 (FR-1): Consulta por fato via subcomando dedicado.
- R2 (FR-2): Filtros e flags (conjunto fechado).
- R3 (FR-3): Conflitos de versão cruzados.
- R4 (FR-4): Frescor de SNAPSHOT local.
- R5 (FR-5): Envelope de confiança em toda saída.
- R6 (FR-6): Contrato de saída estável.
- R7 (FR-7): Roteamento aponta para o CLI primeiro. Única tabela de 13 linhas (uma por subcomando; `arestas` separada de `bytecode`) só na skill `scos-query`; `AGENTS.md` perde a tabela e ganha uma linha apontando para a skill; fonte única = constante `PERGUNTA` de cada módulo de `comandos/` (alimenta também o `--help` geral); teste: tabela da skill = `NOME`/`PERGUNTA` do registro; exceção só se listada com motivo; fallback TSV = `grep`/`awk` com colunas do `--help`, nunca `Read` do TSV inteiro; aviso do tamanho dos fatos grandes (ex.: `config.json` ≈142KB).
- R8 (FR-8): Log de custo por chamada.
- R9 (FR-9): Teto de saída.
- R10 (FR-10): Consulta de arestas de bytecode (Tier 2 e 3).
- R11 (FR-11): Skills finas de consulta.
- R12 (FR-12): Consulta de testes.
- R13 (FR-13): Consulta de dependências no bytecode.
- R14 (FR-14): Consulta de callgraph (Tier 3).
- R15 (NFR-1): Dependências, comando e localização. Só stdlib, Python ≥ 3.10 (sem recursos mais novos); vive em `ferramentas/scos-map/` (entry fino `scos-map-query.py` + pacote `scos_map_query/` com `modelo.py`, `fatos.py`, `render.py`, `cli.py`, `comandos/`); comando literal `python3 ferramentas/scos-map/scos-map-query.py <subcomando> ...` (uma regra de allowlist cobre tudo); não importa `scos-map.py`.
- R16 (NFR-2): Latência. ≤ 300 ms por invocação em máquina local (protótipo ≈ 10 ms).

## Constraints

- Valem as decisões AD-1 a AD-12 da arquitetura.
- Somente leitura do mapa: o CLI não gera fatos, não compila e não escreve em `.scos-map/`.

## Done when

- SM-1: no benchmark de 12 perguntas, mediana CLI/`grep` ≤ 1,0× em JSON, sem nenhuma acima de 1,6×.
- SM-C1: zero saídas sem o envelope correspondente ao fato.
- SM-C2: sessão de 5 perguntas ≤ 10% do total via `Read`.
- SM-2 (pós-adoção): ≥ 90% de 20 perguntas em 5 sessões sem `Read` de fato bruto.

## Boundaries

- Non-goal: delegar a consulta a subagent.
- Non-goal: gerar fatos ou escalar tiers.
- Non-goal: substituir `grep` na busca em código-fonte bruto.

## References

- prd — {project-root}/_bmad-output/initiative-scos-map-query/prd-SawCunhaOS-Workspace-2026-09-14/prd-SawCunhaOS-Workspace-2026-09-14.md
- companion — {project-root}/_bmad-output/initiative-scos-map-query/prd-SawCunhaOS-Workspace-2026-09-14/addendum.md
- companion — {project-root}/_bmad-output/initiative-scos-map-query/architecture-scos-map-query-2026-10-02/architecture-scos-map-query-2026-10-02.md

## Notes

- Unknown: não há registro nesta árvore de que a verificação pós-adoção SM-2 tenha sido feita.
