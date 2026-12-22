---
type: epic
title: Consultas cruzadas do workspace
parent: initiative-scos-map-query
covers:
- R3
- R4
- R6
sources:
- _bmad-output/initiative-scos-map-query/prd-SawCunhaOS-Workspace-2026-09-14/prd-SawCunhaOS-Workspace-2026-09-14.md
after:
- epic-consulta-compacta-e-confiavel-dos-fatos-de-projeto
risk: low
status: done
---

# Consultas cruzadas do workspace

## Description

O agente vê num único comando os conflitos de versão entre os três repositórios e se cada `-SNAPSHOT` local está atrás do repositório produtor.

## Outcome

O agente vê em um comando os conflitos de versão entre os repositórios e o atraso de cada SNAPSHOT local.

## Requirements

- R1 (parent R3): Conflitos de versão cruzados.
- R2 (parent R4): Frescor de SNAPSHOT local.
- R3 (parent R6): Contrato de saída estável.

## Constraints

- Valem as decisões AD-1 a AD-12 da arquitetura.
- Somente leitura do mapa: o CLI não gera fatos, não compila e não escreve em `.scos-map/`.

## Done when

- `conflitos` e `snapshots` respondem sem receber projeto.
- Fixture com `head` divergente nunca sai `fresco`.

## References

- parent — {project-root}/_bmad-output/initiative-scos-map-query/initiative-scos-map-query.md, section Requirements
- prd — {project-root}/_bmad-output/initiative-scos-map-query/prd-SawCunhaOS-Workspace-2026-09-14/prd-SawCunhaOS-Workspace-2026-09-14.md

## Notes

- Waits on epic-consulta-compacta-e-confiavel-dos-fatos-de-projeto because: o esqueleto do CLI e o envelope de confiança.
