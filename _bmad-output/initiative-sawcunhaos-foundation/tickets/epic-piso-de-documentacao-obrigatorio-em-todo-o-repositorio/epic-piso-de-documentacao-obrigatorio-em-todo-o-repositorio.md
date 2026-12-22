---
type: epic
title: Piso de Documentação Obrigatório em Todo o Repositório
parent: initiative-sawcunhaos-foundation
covers:
- R38
sources:
- _bmad-output/initiative-sawcunhaos-foundation/prd-SawCunhaOS-Foundation-2026-08-18/prd-SawCunhaOS-Foundation-2026-08-18.md
after:
- epic-modularizacao-e-fronteiras-estruturais-do-utils
- epic-classificacao-e-formato-corretos-de-erros-http
- epic-confiabilidade-de-idempotencia-sob-concorrencia-e-falha-do-redis
risk: low
status: in-progress
---

# Piso de Documentação Obrigatório em Todo o Repositório

## Description

Todo módulo do repositório — novo ou existente, tocado ou não por este ciclo — expõe Javadoc em API pública, comentário onde a lógica não é óbvia, diagrama Mermaid de fluxo de uso e README, antes do release da 1.2.0.

## Outcome

Todo módulo do repositório tem Javadoc, README e diagrama de uso antes do release.

## Requirements

- R1 (parent R38): (piso de documentação, repo inteiro): todo módulo — novo ou existente, incluindo `audit` e `privacy` — exige Javadoc em API pública (Checkstyle, promovido a `pluginManagement`), comentário inline onde a lógica não é óbvia, diagrama de fluxo Mermaid inline no README, e README obrigatório por módulo. Bloqueia o release da 1.2.0.

## Constraints

- NFR1: seguir a tabela de Sequenciamento e Fases do PRD.
- NFR2: build verde a cada commit; extração de módulo em 2 commits, mover separado de ajustar.
- NFR4: nenhuma mudança de comportamento além do declarado ao mover ou renomear.
- Valem as decisões de arquitetura AD-1 a AD-5 e os adicionais ADD-1 a ADD-8 de `archive-v6/epics.md`.
- Caminhos de código são relativos a `SawCunhaOS-Foundation/`; comandos `mvn` rodam de dentro desse diretório.

## Done when

- O gate de Checkstyle bloqueia API pública sem Javadoc em todos os módulos.

## References

- parent — {project-root}/_bmad-output/initiative-sawcunhaos-foundation/initiative-sawcunhaos-foundation.md, section Requirements
- prd — {project-root}/_bmad-output/initiative-sawcunhaos-foundation/prd-SawCunhaOS-Foundation-2026-08-18/prd-SawCunhaOS-Foundation-2026-08-18.md

## Notes

- Waits on epic-modularizacao-e-fronteiras-estruturais-do-utils because: os módulos novos a documentar.
- Waits on epic-classificacao-e-formato-corretos-de-erros-http because: os módulos novos a documentar.
- Waits on epic-confiabilidade-de-idempotencia-sob-concorrencia-e-falha-do-redis because: os módulos novos a documentar.
