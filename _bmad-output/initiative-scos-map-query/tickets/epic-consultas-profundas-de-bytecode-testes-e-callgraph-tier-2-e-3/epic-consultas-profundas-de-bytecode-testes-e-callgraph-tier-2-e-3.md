---
type: epic
title: Consultas profundas de bytecode, testes e callgraph (Tier 2 e 3)
parent: initiative-scos-map-query
covers:
- R6
- R10
- R12
- R13
- R14
sources:
- _bmad-output/initiative-scos-map-query/prd-SawCunhaOS-Workspace-2026-09-14/prd-SawCunhaOS-Workspace-2026-09-14.md
after:
- epic-consulta-compacta-e-confiavel-dos-fatos-de-projeto
risk: low
status: done
---

# Consultas profundas de bytecode, testes e callgraph (Tier 2 e 3)

## Description

O agente consulta arestas de bytecode, testes, higiene de dependências e callgraph de um módulo, com os avisos que impedem conclusões erradas.

## Outcome

O agente consulta bytecode, testes e callgraph de um módulo com os avisos que evitam conclusão errada.

## Requirements

- R1 (parent R6): Contrato de saída estável.
- R2 (parent R10): Consulta de arestas de bytecode (Tier 2 e 3).
- R3 (parent R12): Consulta de testes.
- R4 (parent R13): Consulta de dependências no bytecode.
- R5 (parent R14): Consulta de callgraph (Tier 3).

## Constraints

- Valem as decisões AD-1 a AD-12 da arquitetura.
- Somente leitura do mapa: o CLI não gera fatos, não compila e não escreve em `.scos-map/`.

## Done when

- `arestas`, `tests`, `bytecode` e `callgraph` têm golden e aviso próprio.

## References

- parent — {project-root}/_bmad-output/initiative-scos-map-query/initiative-scos-map-query.md, section Requirements
- prd — {project-root}/_bmad-output/initiative-scos-map-query/prd-SawCunhaOS-Workspace-2026-09-14/prd-SawCunhaOS-Workspace-2026-09-14.md

## Notes

- Waits on epic-consulta-compacta-e-confiavel-dos-fatos-de-projeto because: o esqueleto do CLI e o envelope de confiança.
