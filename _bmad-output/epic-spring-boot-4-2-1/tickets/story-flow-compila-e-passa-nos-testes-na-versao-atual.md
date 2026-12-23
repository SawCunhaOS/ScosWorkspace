---
id: 1
type: story
title: "Flow compila e passa nos testes na versão atual"
parent: epic-spring-boot-4-2-1
covers: [REQ-01, REQ-02, REQ-03, REQ-04, REQ-14]
okrs: [OKR-1]
invariants: [INV-1, INV-2, INV-4]
context:
- _bmad-output/epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1.md
- _bmad-output/epic-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1.md
- _bmad-output/epic-spring-boot-4-2-1/correcoes-build-testes-flow.md
after: []
refined: false
hitl: false
risk: medium
---

# Flow compila e passa nos testes na versão atual

## Description

Repositório alvo: `SawCunhaOS-Flow`. O `mvn verify` volta a passar com o Spring Boot 4.1.1, e o resultado vira a referência da atualização.

## Requirements

- **REQ-01 — Convergência atual:** QUANDO `mvn verify` roda no Flow com o BOM 1.4.4, o enforcer deve aprovar todos os módulos.
- **REQ-02 — Ambiente de teste:** QUANDO os testes do `flow-organization-boot` iniciam, os contêineres devem subir sem variável de ambiente extra no terminal.
- **REQ-03 — Namespace do jdempotent:** O `flow-organization-boot` deve definir `scos.jdempotent.namespace` como `scos_organization`.
- **REQ-04 — Redis simples:** O `flow-organization-boot` deve conectar ao Redis simples por `SCOS_CACHE_HOST` e `SCOS_CACHE_PORT`.
- **REQ-14 (OKR-1) — Contagem registrada:** QUANDO uma story termina, o plano da story deve registrar o total de testes por módulo.

## Invariants & Boundaries

- Binding invariants: `INV-1`, `INV-2`, `INV-4`
- Must not change: regra de negócio, conteúdo dos testes e a Foundation.

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| REQ-01 | `mvn verify -fae` com BOM 1.4.4 e Foundation 1.2.0 | Nenhum erro de `RequireUpperBoundDeps` | Log |
| REQ-02 | Terminal sem `POSTGRES_*`, `KC_*` nem `REDIS_*` | Contêineres sobem | Testes do `flow-organization-boot` |
| REQ-03 | `bootstrap.yml` | `namespace: scos_organization` | Inspeção |
| REQ-04 | A mesma requisição enviada duas vezes | Sem 409 ou 404 indevido | Testes `*_sameRequestTwice_isIdempotent` |
| REQ-14 | Fim da story | 508 no `flow-organization-boot`, 1.193 no total | Soma do log |

Verify: `mvn verify -fae` termina com `BUILD SUCCESS` e 1.193 testes.

## References

- parent — `_bmad-output/epic-spring-boot-4-2-1/epic-spring-boot-4-2-1.md`, section Requirements
- requisitos — `_bmad-output/epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1.md`
- arquitetura — `_bmad-output/epic-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1.md`

## Notes

- Decision: 2026-12-23 — Redis simples (opção A), escolhido pelo Saw.
- Patch testado: `patches/1-flow-build-verde.patch`, na pasta do plano de migração.
- Reproduzir cada erro antes de corrigir. Se algum não aparecer, avisar o Saw e não aplicar a correção dele.
- Remover `container_name: redis-standalone` do compose do Redis. O Testcontainers recusa essa propriedade.
- Fixações necessárias nesta versão: `error_prone_annotations` 2.50.0, `reactor-core` 3.8.7, `okio` 3.6.0 e `protobuf-java` 4.35.1. A story 5 remove as quatro.
- Preservar CRLF no `pom.xml` e no `bootstrap.yml` do `flow-organization-boot`.
- Atualizar `.env.example` e `etc/doc/config-env-vars.md`: `SCOS_CACHE_HOST` no lugar de `SCOS_CACHE_MASTER` e `SCOS_CACHE_SENTINELS`.
