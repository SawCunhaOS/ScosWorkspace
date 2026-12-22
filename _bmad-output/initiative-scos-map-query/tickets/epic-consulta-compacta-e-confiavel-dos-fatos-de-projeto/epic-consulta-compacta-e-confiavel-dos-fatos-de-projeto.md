---
type: epic
title: Consulta compacta e confiável dos fatos de projeto
parent: initiative-scos-map-query
covers:
- R1
- R2
- R5
- R6
- R8
- R9
- R15
- R16
sources:
- _bmad-output/initiative-scos-map-query/prd-SawCunhaOS-Workspace-2026-09-14/prd-SawCunhaOS-Workspace-2026-09-14.md
after: []
risk: low
status: done
---

# Consulta compacta e confiável dos fatos de projeto

## Description

O agente consulta layout, configs, dependências, versões gerenciadas, docs, reactor e arquivos de um projeto com o CLI, recebendo poucas linhas com envelope de confiança, teto de saída e log de custo, em vez de abrir o JSON/TSV inteiro.

## Outcome

O agente consulta sete tipos de fato de um projeto em poucas linhas, com confiança, teto e log de custo.

## Requirements

- R1 (parent R1): Consulta por fato via subcomando dedicado.
- R2 (parent R2): Filtros e flags (conjunto fechado).
- R3 (parent R5): Envelope de confiança em toda saída.
- R4 (parent R6): Contrato de saída estável.
- R5 (parent R8): Log de custo por chamada.
- R6 (parent R9): Teto de saída.
- R7 (parent R15): Dependências, comando e localização. Só stdlib, Python ≥ 3.10 (sem recursos mais novos); vive em `ferramentas/scos-map/` (entry fino `scos-map-query.py` + pacote `scos_map_query/` com `modelo.py`, `fatos.py`, `render.py`, `cli.py`, `comandos/`); comando literal `python3 ferramentas/scos-map/scos-map-query.py <subcomando> ...` (uma regra de allowlist cobre tudo); não importa `scos-map.py`.
- R8 (parent R16): Latência. ≤ 300 ms por invocação em máquina local (protótipo ≈ 10 ms).

## Constraints

- Valem as decisões AD-1 a AD-12 da arquitetura.
- Somente leitura do mapa: o CLI não gera fatos, não compila e não escreve em `.scos-map/`.

## Done when

- Os sete subcomandos respondem com envelope e teto de saída.
- Q1 a Q6 do benchmark passam como teste executável.

## References

- parent — {project-root}/_bmad-output/initiative-scos-map-query/initiative-scos-map-query.md, section Requirements
- prd — {project-root}/_bmad-output/initiative-scos-map-query/prd-SawCunhaOS-Workspace-2026-09-14/prd-SawCunhaOS-Workspace-2026-09-14.md
