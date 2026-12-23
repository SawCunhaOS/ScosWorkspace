---
id: 2
type: story
title: "Flow ganha testes de subida e CI"
parent: epic-spring-boot-4-2-1
covers: [REQ-13, REQ-14, REQ-18, REQ-19, REQ-20]
okrs: [OKR-1]
invariants: [INV-1, INV-2, INV-4]
context:
- _bmad-output/epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1.md
- _bmad-output/epic-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1.md
- _bmad-output/epic-spring-boot-4-2-1/correcoes-build-testes-flow.md
after: [1]
refined: false
hitl: true
risk: medium
---

# Flow ganha testes de subida e CI

## Description

Repositório alvo: `SawCunhaOS-Flow`. As aplicações sem teste de subida passam a ter um, e cada PR passa pelo CI antes do salto de versão. O Saw marca o CI como obrigatório na proteção da branch `develop`.

## Requirements

- **REQ-13 — Subida provada:** QUANDO a suíte do Flow roda, os testes de subida devem carregar o contexto do `server-fat` e do `flow-organization-grpc-boot`.
- **REQ-14 (OKR-1) — Contagem registrada:** QUANDO uma story termina, o plano da story deve registrar o total de testes por módulo.
- **REQ-18 — Redis do server-fat:** O `server-fat` deve ler o endereço do Redis de `SCOS_CACHE_HOST` fora do perfil `dev`.
- **REQ-19 (OKR-1) — CI no Flow:** QUANDO um PR é aberto ou atualizado no Flow, o CI deve rodar `mvn verify`.
- **REQ-20 — CI reprova:** SE um teste ou uma regra do enforcer falhar, ENTÃO o CI deve reprovar o PR.

## Invariants & Boundaries

- Binding invariants: `INV-1`, `INV-2`, `INV-4`
- Must not change: contratos REST e gRPC, regra de negócio e testes existentes.

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| REQ-13 | `mvn verify` | Os dois contextos carregam | Teste automatizado |
| REQ-18 | `server-fat` sem o perfil `dev`, com `SCOS_CACHE_HOST` | Contexto carrega e usa o endereço informado | Teste de subida |
| REQ-19 | PR de teste no Flow | O CI compila BOM e Foundation e roda `mvn verify` | Checks do PR |
| REQ-20 | PR com um teste quebrado de propósito | Check reprovado | Checks do PR |
| REQ-14 | Fim da story | 1.193 mais os de subida | Soma do log |

Verify: o CI aprova um PR são e reprova um PR com teste quebrado.

## References

- parent — `_bmad-output/epic-spring-boot-4-2-1/epic-spring-boot-4-2-1.md`, section Requirements
- requisitos — `_bmad-output/epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1.md`
- arquitetura — `_bmad-output/epic-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1.md`

## Notes

- Decision: 2026-12-23 — o Saw incluiu testes de subida, CI e o Redis do `server-fat` no escopo.
- Não foi ensaiada. É a story com mais trabalho novo.
- Os SNAPSHOTs de BOM e Foundation responderam 404 em 22/12/2026, então o CI precisa compilar os dois. Usar como referência o `build.yml` da Foundation.
- No `application.yml` do `server-fat`, trocar `master` e `sentinels` por `host`.
- `cryptography.algorithm: md5` não é lido por ninguém e pode sair.
