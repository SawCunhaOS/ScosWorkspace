---
id: 3
type: story
title: "BOM 1.5.0 entrega as versões do Spring Boot 4.2.1"
parent: epic-spring-boot-4-2-1
covers: [REQ-05, REQ-06, REQ-07]
okrs: []
invariants: [INV-1, INV-3, INV-4]
context:
- _bmad-output/epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1.md
- _bmad-output/epic-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1.md
after: []
refined: false
hitl: false
risk: medium
---

# BOM 1.5.0 entrega as versões do Spring Boot 4.2.1

## Description

Repositório alvo: `sawcunha-open-system-bom`. O BOM passa a gerenciar o conjunto de versões ensaiado, e os projetos deixam de fixar versão à mão.

## Requirements

- **REQ-05 — BOM 4.2.1:** O BOM 1.5.0 deve gerenciar as versões da tabela Versões do plano de migração.
- **REQ-06 — Plugin fixo:** O BOM deve fixar o `spring-boot-maven-plugin` na versão do Spring Boot.
- **REQ-07 — Convergência no BOM:** O BOM deve resolver os conflitos de versão da Foundation e do Flow sem fixação manual nos projetos.

## Invariants & Boundaries

- Binding invariants: `INV-1`, `INV-3`, `INV-4`
- Must not change: a ordem de importação dos BOMs e as regras do enforcer.

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| REQ-05 | `mvn help:evaluate -Dexpression=spring-boot-dependencies.version -q -DforceStdout` | `4.2.1`, e as demais iguais à tabela do plano | CLI |
| REQ-06 | Build do Flow com este BOM | Sem aviso `spring-boot-maven-plugin is missing` | Log |
| REQ-07 | Foundation e Flow sem fixação manual | Nenhum erro de `RequireUpperBoundDeps` | Stories 4 e 5 |

Verify: `mvn clean install -Dgpg.skip` passa no BOM.

## References

- parent — `_bmad-output/epic-spring-boot-4-2-1/epic-spring-boot-4-2-1.md`, section Requirements
- requisitos — `_bmad-output/epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1.md`
- arquitetura — `_bmad-output/epic-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1.md`

## Notes

- Patch testado: `patches/3-bom.patch`.
- Pode andar em paralelo com as stories 1 e 2.
- Decision: 2026-12-23 — usar a linha 1.5.0, já aberta e com o mesmo conteúdo da 1.4.4.
- O `grpc.version` atual não tem efeito, porque o BOM do Boot vence. Alinhar à versão do Boot.
- Atualizar `CHANGELOG.md` e a tabela de compatibilidade do `README.md`.
