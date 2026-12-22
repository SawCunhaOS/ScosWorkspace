---
type: epic
title: Skills finas e roteamento para o CLI
parent: initiative-scos-map-query
covers:
- R7
- R11
sources:
- _bmad-output/initiative-scos-map-query/prd-SawCunhaOS-Workspace-2026-09-14/prd-SawCunhaOS-Workspace-2026-09-14.md
after:
- epic-consulta-compacta-e-confiavel-dos-fatos-de-projeto
- epic-consultas-cruzadas-do-workspace
- epic-consultas-profundas-de-bytecode-testes-e-callgraph-tier-2-e-3
risk: low
status: done
---

# Skills finas e roteamento para o CLI

## Description

O agente passa a usar o CLI por padrão: skill `scos-query` com a tabela única de 13 linhas, `scos-map` como ponteiro, `AGENTS.md` e `scos-map-build` apontando para ela, sem perder conteúdo do `SKILL.md` antigo.

## Outcome

O agente usa o CLI por padrão, guiado por uma única tabela de roteamento.

## Requirements

- R1 (parent R7): Roteamento aponta para o CLI primeiro. Única tabela de 13 linhas (uma por subcomando; `arestas` separada de `bytecode`) só na skill `scos-query`; `AGENTS.md` perde a tabela e ganha uma linha apontando para a skill; fonte única = constante `PERGUNTA` de cada módulo de `comandos/` (alimenta também o `--help` geral); teste: tabela da skill = `NOME`/`PERGUNTA` do registro; exceção só se listada com motivo; fallback TSV = `grep`/`awk` com colunas do `--help`, nunca `Read` do TSV inteiro; aviso do tamanho dos fatos grandes (ex.: `config.json` ≈142KB).
- R2 (parent R11): Skills finas de consulta.

## Constraints

- Valem as decisões AD-1 a AD-12 da arquitetura.
- Somente leitura do mapa: o CLI não gera fatos, não compila e não escreve em `.scos-map/`.

## Done when

- A tabela de 13 linhas existe só na skill `scos-query` e bate com o registro.
- Nenhuma regra do `SKILL.md` antigo ficou sem destino.

## References

- parent — {project-root}/_bmad-output/initiative-scos-map-query/initiative-scos-map-query.md, section Requirements
- prd — {project-root}/_bmad-output/initiative-scos-map-query/prd-SawCunhaOS-Workspace-2026-09-14/prd-SawCunhaOS-Workspace-2026-09-14.md

## Notes

- Waits on epic-consulta-compacta-e-confiavel-dos-fatos-de-projeto because: os subcomandos de projeto no registro.
- Waits on epic-consultas-cruzadas-do-workspace because: os subcomandos do workspace no registro.
- Waits on epic-consultas-profundas-de-bytecode-testes-e-callgraph-tier-2-e-3 because: os subcomandos profundos no registro.
