---
id: 4
type: story
title: "Foundation passa em todos os testes no Spring Boot 4.2.1"
parent: epic-spring-boot-4-2-1
covers: [REQ-08, REQ-14]
okrs: [OKR-1]
invariants: [INV-1, INV-2, INV-3, INV-4]
context:
- _bmad-output/epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1.md
- _bmad-output/epic-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1.md
after: [3]
refined: false
hitl: false
risk: low
---

# Foundation passa em todos os testes no Spring Boot 4.2.1

## Description

Repositório alvo: `SawCunhaOS-Foundation`. A biblioteca usa o BOM 1.5.0 e passa nos 573 testes. No ensaio, nenhum código de produção mudou.

## Requirements

- **REQ-08 — Foundation 4.2.1:** QUANDO `mvn clean install` roda na Foundation com o BOM 1.5.0, os 573 testes devem passar.
- **REQ-14 (OKR-1) — Contagem registrada:** QUANDO uma story termina, o plano da story deve registrar o total de testes por módulo.

## Invariants & Boundaries

- Binding invariants: `INV-1`, `INV-2`, `INV-3`, `INV-4`
- Must not change: API pública dos módulos e código de produção.

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| REQ-08 | `mvn clean install` com Docker ligado | `BUILD SUCCESS`, 573 testes | Log |
| REQ-14 | Fim da story | Contagem por módulo igual ou maior que a do plano | Soma do log |

Verify: `mvn clean install` termina com `BUILD SUCCESS` e 573 testes.

## References

- parent — `_bmad-output/epic-spring-boot-4-2-1/epic-spring-boot-4-2-1.md`, section Requirements
- requisitos — `_bmad-output/epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1.md`
- arquitetura — `_bmad-output/epic-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1.md`

## Notes

- Patch testado: `patches/4-foundation.patch`.
- A versão do BOM aparece no `parent` e no `import` do `pom.xml`. Mudar os dois.
- Remover a fixação do `reactor-core` e adicionar `json-path-gpath` em escopo de teste no `jdempotent`.
- Decision: 2026-12-23 — a mudança entra na `release/1.2.0`. O destino do PR é validado por `scripts/validate-pr-target.sh`.
- Rodar também `mvn -Panalyze verify`, que o ensaio não cobriu.
