---
id: 5
type: story
title: "Flow passa em todos os testes no Spring Boot 4.2.1, com rastreamento por OTLP"
parent: epic-spring-boot-4-2-1
covers: [REQ-09, REQ-10, REQ-11, REQ-12, REQ-14, REQ-15, REQ-16, REQ-17]
okrs: [OKR-1]
invariants: [INV-1, INV-2, INV-3, INV-4]
context:
- _bmad-output/epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1.md
- _bmad-output/epic-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1.md
after: [2, 4]
refined: false
hitl: false
risk: medium
---

# Flow passa em todos os testes no Spring Boot 4.2.1, com rastreamento por OTLP

## Description

Repositório alvo: `SawCunhaOS-Flow`. O produto usa o BOM 1.5.0 e envia rastros por OTLP quando há endereço configurado.

## Requirements

- **REQ-09 — Flow 4.2.1:** QUANDO `mvn clean install` roda no Flow com o BOM 1.5.0, os 1.193 testes devem passar.
- **REQ-10 — Chave removida:** O Flow não deve definir `spring.mvc.pathmatch.matching-strategy` como `ant-path-matcher`.
- **REQ-11 — Sem exportador antigo:** O Flow não deve depender de `opentelemetry-exporter-zipkin`.
- **REQ-12 — Verificador ligado:** SE o Spring Cloud for incompatível com o Spring Boot, ENTÃO a aplicação do Flow deve falhar na subida.
- **REQ-14 (OKR-1) — Contagem registrada:** QUANDO uma story termina, o plano da story deve registrar o total de testes por módulo.
- **REQ-15 — Envio por OTLP:** ONDE houver um endereço OTLP configurado, a aplicação do Flow deve enviar os rastros a esse endereço.
- **REQ-16 — Sem endereço:** SE não houver endereço OTLP configurado, ENTÃO a aplicação do Flow deve subir sem tentar enviar rastros.
- **REQ-17 — Métricas no Prometheus:** O Flow não deve enviar métricas por OTLP.

## Invariants & Boundaries

- Binding invariants: `INV-1`, `INV-2`, `INV-3`, `INV-4`
- Must not change: contratos REST e gRPC, regra de negócio e testes existentes.

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| REQ-09 | `mvn clean install` | `BUILD SUCCESS`, 1.193 testes mais os de subida | Log |
| REQ-10 | Busca por `matching-strategy` nos `.yml` | Nenhum resultado | Busca |
| REQ-11 | `mvn dependency:tree` | Sem `opentelemetry-exporter-zipkin` | CLI |
| REQ-12 | Spring Cloud 2025.1 forçado em uma cópia | A subida falha com erro de compatibilidade | Teste negativo |
| REQ-15 | Endereço OTLP apontando para um receptor de teste | O receptor recebe os rastros | Teste automatizado |
| REQ-16 | Sem endereço OTLP | Sobe, sem erro de envio no log | Teste de subida |
| REQ-17 | Endpoint de métricas do Prometheus | Métricas no Prometheus e nenhum envio OTLP | Teste de subida |
| REQ-14 | Fim da story | Contagem por módulo igual ou maior que a do plano | Soma do log |

Verify: `mvn clean install` passa, e as três aplicações sobem no perfil `dev` e respondem no endpoint de saúde.

## References

- parent — `_bmad-output/epic-spring-boot-4-2-1/epic-spring-boot-4-2-1.md`, section Requirements
- requisitos — `_bmad-output/epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1.md`
- arquitetura — `_bmad-output/epic-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1.md`

## Notes

- Decision: 2026-12-23 — rastreamento por OTLP, escolhido pelo Saw.
- Patch testado: `patches/5-flow.patch`, sem endereço OTLP. O envio a um receptor real não foi testado.
- Usar `spring-boot-starter-opentelemetry` e desligar `management.otlp.metrics.export.enabled`.
- Trocar `hypersistence-utils-hibernate-71` pelo `-73` em `infrastructure`, `flow-organization-domain` e `flow-security-starter`.
- Remover as fixações da story 1, o import do `spring-kafka-bom` e as versões de gRPC e Protobuf do `flow-security-grpc-proto`.
- Atualizar no CI a branch do BOM.
- Conferir os painéis do Grafana que usam `http.server.requests`.
- Provar a volta: recompilar o Flow da story 2 com o BOM 1.4.4.
