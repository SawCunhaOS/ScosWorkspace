---
type: epic
title: "Cadeia SCOS no Spring Boot 4.2.1 com todos os testes verdes"
okrs: [OKR-1]
invariants: [INV-1, INV-2, INV-3, INV-4]
sources:
- _bmad-output/epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1.md
- _bmad-output/epic-spring-boot-4-2-1/correcoes-build-testes-flow.md
companions:
- _bmad-output/epic-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1.md
refined: false
risk: medium
---

# Cadeia SCOS no Spring Boot 4.2.1 com todos os testes verdes

## Description

O BOM, a Foundation e o Flow passam do Spring Boot 4.1.1 para o 4.2.1, com as demais dependências atualizadas. Antes do salto, o Flow volta a compilar e ganha testes de subida e CI. O motivo e o escopo estão no PRD.

## Outcome

Quem desenvolve o SCOS compila os três repositórios no Spring Boot 4.2.1 e vê 1.766 testes passarem, mais os de subida, com o CI do Flow aprovado.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | Testes que passam na cadeia, com o enforcer ligado | Foundation 573 de 573; Flow não compila | 1.766 no Boot 4.2.1 | 1.766 mais os testes de subida | Good, com o CI do Flow aprovado | Linhas `Tests run` do log do Maven e checks do PR | 1, 2, 4, 5 |

## Invariants

- **INV-1 — Sem atalho:** O aceite nunca deve usar `-Denforcer.skip`, `-DskipTests`, `-Dmaven.test.failure.ignore` ou `@Disabled`.
- **INV-2 — Nenhum teste a menos:** Cada story deve terminar com pelo menos o número de testes da linha de base do repositório.
- **INV-3 — Versão no BOM:** O BOM deve declarar toda versão usada por mais de um repositório.
- **INV-4 — Commit autorizado:** SE o Saw não autorizou, ENTÃO o agente não deve fazer commit nem push nos três repositórios.

## Requirements

- **REQ-01 — Convergência atual:** QUANDO `mvn verify` roda no Flow com o BOM 1.4.4, o enforcer deve aprovar todos os módulos.
- **REQ-02 — Ambiente de teste:** QUANDO os testes do `flow-organization-boot` iniciam, os contêineres devem subir sem variável de ambiente extra no terminal.
- **REQ-03 — Namespace do jdempotent:** O `flow-organization-boot` deve definir `scos.jdempotent.namespace` como `scos_organization`.
- **REQ-04 — Redis simples:** O `flow-organization-boot` deve conectar ao Redis simples por `SCOS_CACHE_HOST` e `SCOS_CACHE_PORT`.
- **REQ-05 — BOM 4.2.1:** O BOM 1.5.0 deve gerenciar as versões da tabela Versões do plano de migração.
- **REQ-06 — Plugin fixo:** O BOM deve fixar o `spring-boot-maven-plugin` na versão do Spring Boot.
- **REQ-07 — Convergência no BOM:** O BOM deve resolver os conflitos de versão da Foundation e do Flow sem fixação manual nos projetos.
- **REQ-08 — Foundation 4.2.1:** QUANDO `mvn clean install` roda na Foundation com o BOM 1.5.0, os 573 testes devem passar.
- **REQ-09 — Flow 4.2.1:** QUANDO `mvn clean install` roda no Flow com o BOM 1.5.0, os 1.193 testes devem passar.
- **REQ-10 — Chave removida:** O Flow não deve definir `spring.mvc.pathmatch.matching-strategy` como `ant-path-matcher`.
- **REQ-11 — Sem exportador antigo:** O Flow não deve depender de `opentelemetry-exporter-zipkin`.
- **REQ-12 — Verificador ligado:** SE o Spring Cloud for incompatível com o Spring Boot, ENTÃO a aplicação do Flow deve falhar na subida.
- **REQ-13 — Subida provada:** QUANDO a suíte do Flow roda, os testes de subida devem carregar o contexto do `server-fat` e do `flow-organization-grpc-boot`.
- **REQ-14 (OKR-1) — Contagem registrada:** QUANDO uma story termina, o plano da story deve registrar o total de testes por módulo.
- **REQ-15 — Envio por OTLP:** ONDE houver um endereço OTLP configurado, a aplicação do Flow deve enviar os rastros a esse endereço.
- **REQ-16 — Sem endereço:** SE não houver endereço OTLP configurado, ENTÃO a aplicação do Flow deve subir sem tentar enviar rastros.
- **REQ-17 — Métricas no Prometheus:** O Flow não deve enviar métricas por OTLP.
- **REQ-18 — Redis do server-fat:** O `server-fat` deve ler o endereço do Redis de `SCOS_CACHE_HOST` fora do perfil `dev`.
- **REQ-19 (OKR-1) — CI no Flow:** QUANDO um PR é aberto ou atualizado no Flow, o CI deve rodar `mvn verify`.
- **REQ-20 — CI reprova:** SE um teste ou uma regra do enforcer falhar, ENTÃO o CI deve reprovar o PR.

## Story Coverage Matrix

| Story | Chunky Vertical Slice | Requirements Covered | Binding Invariants | OKRs Moved |
| --- | --- | --- | --- | --- |
| **1** | Flow compila e passa nos testes na versão atual | REQ-01, REQ-02, REQ-03, REQ-04, REQ-14 | INV-1, INV-2, INV-4 | OKR-1 |
| **2** | Flow ganha testes de subida e CI | REQ-13, REQ-14, REQ-18, REQ-19, REQ-20 | INV-1, INV-2, INV-4 | OKR-1 |
| **3** | BOM 1.5.0 entrega as versões do Spring Boot 4.2.1 | REQ-05, REQ-06, REQ-07 | INV-1, INV-3, INV-4 | — |
| **4** | Foundation passa em todos os testes no Spring Boot 4.2.1 | REQ-08, REQ-14 | INV-1, INV-2, INV-3, INV-4 | OKR-1 |
| **5** | Flow passa em todos os testes no Spring Boot 4.2.1, com rastreamento por OTLP | REQ-09, REQ-10, REQ-11, REQ-12, REQ-14, REQ-15, REQ-16, REQ-17 | INV-1, INV-2, INV-3, INV-4 | OKR-1 |

## Done when

- Em uma máquina sem `br/com/sawcunhaos` no `~/.m2`, `mvn clean install` passa nos três repositórios, na ordem BOM, Foundation e Flow (INV-1).
- O log soma pelo menos 573 testes na Foundation e 1.193 no Flow, sem falha, erro nem teste pulado (OKR-1, INV-2).
- `mvn dependency:tree` no Flow mostra `spring-boot` 4.2.1, `spring-core` 7.1.1 e `spring-cloud-commons` 5.1.x, sem versão antiga.
- As três aplicações do Flow sobem no perfil `dev` e respondem no endpoint de saúde.
- O CI do Flow aprova o PR da story 5 (OKR-1).

## Boundaries

- Fora: arquitetura multi-clínica, módulos novos, regra de negócio e contratos REST e gRPC.
- Fora: escolher e instalar o servidor que recebe o OTLP.
- Fora: publicar o BOM 1.5.0 e a Foundation 1.2.0 no Maven Central. É do Saw, depois do aceite.

## References

- requisitos — `_bmad-output/epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1.md`
- arquitetura — `_bmad-output/epic-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1.md`
- origem — `_bmad-output/epic-spring-boot-4-2-1/correcoes-build-testes-flow.md`

## Notes

- Decision: 2026-12-22 — o Saw incluiu as correções do build e dos testes do Flow.
- Decision: 2026-12-23 — Redis simples; rastreamento por OTLP; testes de subida, CI e Redis do `server-fat` no escopo.
- Open question: que servidor recebe o OTLP? Dono: Saw. Não trava nenhuma story.
- Open question: segurança pede meta própria, como nenhum CVE grave? Dono: Saw, antes de fechar a story 4.
- Decision: 2026-12-23 — a linha 1.5.0 do BOM, já aberta, recebe esta atualização.
- Decision: 2026-12-23 — a Foundation recebe a mudança na `release/1.2.0`, que ainda é SNAPSHOT.
