---
title: "Atualização da cadeia SCOS para o Spring Boot 4.2.1"
template: migration-plan
version: 1.0.0
category: risk-and-ops
status: draft
created: "2026-12-22"
updated: "2026-12-23"
sources:
- _bmad-output/epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1.md
- _bmad-output/epic-spring-boot-4-2-1/correcoes-build-testes-flow.md
---

# Atualização da cadeia SCOS para o Spring Boot 4.2.1

## Table of Contents

- [Summary](#summary)
- [Scope and blast radius](#scope-and-blast-radius)
- [Parity and verification proof](#parity-and-verification-proof)
- [Rollback and point of no return](#rollback-and-point-of-no-return)
- [Coexistence and backfill](#coexistence-and-backfill)
- [Cutover sequence](#cutover-sequence)
- [Communication and decommission](#communication-and-decommission)
- [Open questions](#open-questions)

## Summary

A atualização é viável. O motivo e os requisitos estão no [PRD](../prd-epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1.md). Em 22 e 23/12/2026 ela foi ensaiada em cópias locais dos três repositórios, e **os 1.766 testes passaram no Spring Boot 4.2.1**, com o enforcer ligado e o OTLP no lugar do Zipkin. Nada foi enviado aos repositórios.

| Repositório | Hoje (Boot 4.1.1) | Hoje com a story 1 | Ensaio (Boot 4.2.1) |
|---|---|---|---|
| BOM | compila | — | compila |
| Foundation (`release/1.2.0`, `977c532`) | 573 de 573 | — | 573 de 573 |
| Flow (`develop`, `1c08e86`) | **não compila** | 1.193 de 1.193 | 1.193 de 1.193 |

- **Estratégia:** primeiro o Flow verde, com testes de subida e CI, na versão atual. Depois BOM, Foundation e Flow, um repositório por vez.
- **Ponto sem volta:** publicar o BOM 1.5.0 no Maven Central. Antes disso, tudo se desfaz com o git.
- **O que o ensaio não provou:** `server-fat` e `flow-organization-grpc-boot` não têm teste que suba a aplicação. A story 2 cria esses testes. O envio de rastros a um servidor OTLP real também não foi testado.

## Scope and blast radius

### O que quebra ao atualizar

| # | Quebra | Onde | Correção ensaiada |
|---|---|---|---|
| 1 | `spring.mvc.pathmatch.matching-strategy: ant-path-matcher` não é mais aceito, e a aplicação não sobe. Derrubou 508 testes | `bootstrap.yml` de `organization-boot`, `grpc-boot` e `server-fat` | Remover a chave |
| 2 | `opentelemetry-exporter-zipkin` saiu do BOM do OpenTelemetry | `infrastructure` e `flow-security-starter` | Usar `spring-boot-starter-opentelemetry` (OTLP) e desligar o envio de métricas por OTLP |
| 3 | REST Assured 7 não traz mais o motor de JSON. Derrubou 4 testes | `jdempotent` | Adicionar `json-path-gpath` em escopo de teste |
| 4 | `reactor-core` fixado em 3.8.6 conflita com o Boot 4.2 | `pom.xml` da Foundation | Remover a fixação |
| 5 | Hibernate 7.4 pede o artefato `hypersistence-utils-hibernate-73` | BOM e 3 módulos do Flow | Trocar o `-71` pelo `-73` |
| 6 | Liquibase 5.0.5, gRPC e BouncyCastle pedem versões maiores | BOM | `commons-lang3` 3.22.0, `error_prone_annotations` 2.52.0, `bcutil-jdk18on` 1.87 e, com o OTLP, `okio-jvm` 3.18.1 |

### O que já estava errado e a atualização expõe

- **`compatibility-verifier` desligado** nas três aplicações do Flow. Um Spring Cloud incompatível passaria sem aviso. No ensaio ele foi religado e os testes passaram.
- **`spring-boot-maven-plugin` sem versão.** O Maven pega a mais nova: o build atual, no Boot 4.1.1, já usa o plugin 4.2.1.
- **`grpc.version` do BOM não tem efeito.** O BOM do Boot é importado antes e vence. O BOM diz 1.81.0, mas o Flow usa 1.83.1.
- **SNAPSHOTs fora do ar.** `scos-bom` 1.4.4, 1.4.5 e 1.5.0 e `scos-foundation` 1.2.0 responderam 404 no repositório de SNAPSHOTs em 22/12/2026. Um clone limpo só compila instalando BOM e Foundation localmente.

### Mudanças de comportamento a conferir

| Mudança no 4.2 | Efeito no SCOS |
|---|---|
| `ProblemDetail.instance` deixa de ser preenchido sozinho | Sem efeito visto. A Foundation preenche o campo e os testes conferem |
| Respostas 5xx marcam `error` na métrica `http.server.requests` | Painéis e alertas do Grafana podem mudar. Conferir |
| Redirecionamento do Tomcat passa a ser relativo | Conferir atrás do APISIX |
| Limites de multipart e novo `spring-boot-starter-amqp` | Não se aplica: o código não usa WebFlux nem AMQP |

### Versões

Regra: o que o Boot 4.2.1 gerencia segue a versão dele, sem voltar atrás em relação a hoje. O resto vai para a última estável.

| Dependência | Hoje | Alvo |
|---|---|---|
| Spring Boot | 4.1.1 | **4.2.1** |
| Spring Framework | 7.0.9 | 7.1.1 |
| Spring Cloud | 2025.1.2 | 2026.0.1 |
| Spring Data | 2026.0.1 | 2026.1.1 |
| Spring Kafka | 4.1.0 (Flow fixa 4.1.1) | 4.2.1, só no BOM |
| Jackson | 3.2.2 | 3.3.1 |
| Hibernate Spatial | 7.4.5 | 7.4.18 |
| hypersistence-utils | `-71` 3.15.5 | `-73` 3.16.1 |
| gRPC / Protobuf | 1.81.0 / 4.34.2 | 1.84.1 / 4.36.2 |
| Liquibase (biblioteca / plugin) | 5.0.4 / 5.0.1 | 5.0.5 / 5.0.5 |
| PostgreSQL JDBC | 42.7.13 | 42.7.15 |
| MySQL Connector/J | 26.7.0 | 26.10.0 |
| QueryDSL | 7.6 | 7.8 |
| Lombok | 1.18.46 | 1.18.48 |
| commons-lang3 / Guava | 3.20.0 / 33.7.1 | 3.22.0 / 33.8.0 |
| Caffeine / Jedis | 3.2.4 / 8.0.0 | 3.3.1 / 8.0.2 |
| ShedLock / AspectJ | 7.9.0 / 1.9.25.1 | 7.13.0 / 1.9.27 |
| feign-okhttp / SnakeYAML | 13.14 / 2.6 | 13.19 / 2.7 |
| BouncyCastle (`bcprov` / `bcpkix`) | 1.85.2 / 1.85 | 1.87 / 1.87 |
| **Jasypt** (salto de versão maior) | 4.0.4 | 6.0.0 |
| **REST Assured** (salto de versão maior) | 6.0.1 | 7.0.1 |
| Mockito / WireMock / wiremock-spring-boot | 5.23.0 / 3.13.2 / 4.2.2 | 5.24.0 / 3.13.3 / 4.4.5 |
| ArchUnit / SpotBugs annotations | 1.5.0 / 4.9.8 | 1.5.1 / 4.10.5 |
| Surefire / Failsafe | 3.5.4 / 3.5.4 e 3.2.5 | 3.7.0 / 3.7.0 |
| Enforcer / Compiler | 3.6.3 / 3.15.0 | 3.7.0 / 3.16.0 |
| openapi-generator | 7.17.0 | 7.28.0 |
| JaCoCo / dependency-check | 0.8.15 / 12.2.2 | 0.8.16 / 13.1.0 |
| central-publishing | 0.10.0 | 0.12.0 |

Já estão na última estável: JUnit 6.1.3, Testcontainers 2.0.5, MapStruct 1.6.3, commons-io 2.22.0, JTS 1.20.0, Reflections 0.10.2, logback-gelf 6.1.2, logstash-logback-encoder 9.0, Resilience4j 2.4.0 e grpcmock 1.1.1. O Gson fica em 2.14.0, a versão do Boot.

**Jasypt 6 muda a cifragem padrão.** Valores cifrados por versões anteriores precisam da configuração antiga ou de nova cifragem. Nenhum módulo usa Jasypt hoje, mas a ideia `20260705_config-jasypt-segredos-organization.md`, do Flow, depende dele. A versão 4 não serve: usa uma interface que o Boot 4.2 removeu.

## Parity and verification proof

**Comando de aceite**, em cada repositório e nesta ordem: BOM (`-Dgpg.skip`), Foundation, Flow.

```bash
mvn -B clean install -fae 2>&1 | tee build.log
grep -E '^\[(INFO|ERROR|WARNING)\] Tests run: [0-9]+, Failures: [0-9]+, Errors: [0-9]+, Skipped: [0-9]+$' build.log
```

Conte pelo log, não pelos XML: o Surefire 3.5.4 sobrescreve o XML de classes `@Nested`. O módulo `validation` mostra 10 testes no XML, mas roda 172.

| Foundation | Testes | Flow | Testes |
|---|---|---|---|
| `validation` | 172 | `flow-organization-boot` | 508 |
| `jdempotent` | 148 | `flow-organization-domain` | 418 |
| `web` | 72 | `flow-organization-usecase` | 241 |
| `audit` | 56 | `flow-organization-shared` | 11 |
| `privacy` | 50 | `flow-organization-grpc-boot` | 8 |
| `cache` | 29 | `flow-organization-infrastructure` | 3 |
| `core` | 26 | `flow-security-starter` | 2 |
| `spring`, `feign` | 6 cada | `server-fat` | 2 |
| `archtest`, `audit-api`, `jdempotent-api`, `validation-api` | 2 cada | | |
| **Total** | **573** | **Total** | **1.193** |

**Tolerância:** zero falha, erro ou teste pulado. Módulo com menos testes que a tabela reprova a story.

**Ambiente do ensaio:** Java 25.0.5, Maven 3.9.16 e Docker 29.10.2. Por restrição de rede, usei um espelho do Maven Central e construí a imagem do PostgreSQL à parte, com os mesmos pacotes.

**Não verificado no ensaio:** perfil `analyze`, imagem com Paketo, subida real das aplicações, teste de carga e publicação.

## Rollback and point of no return

| Fase | Quando abortar | Como voltar |
|---|---|---|
| Story 1, Flow na versão atual | Algum erro do documento de correções não se confirma | Descartar a branch |
| Story 2, testes de subida e CI | O teste de subida revela defeito de regra de negócio | Parar e levar ao Saw |
| Story 3, BOM | A Foundation exige mudar código de produção | Descartar a branch. Os projetos seguem no 1.4.4 |
| Story 4, Foundation | Menos de 573 testes ou alguma falha | Descartar a branch e reinstalar a Foundation anterior |
| Story 5, Flow | Menos de 1.193 testes, falha ou aplicação que não sobe | Descartar a branch e reinstalar BOM e Foundation anteriores |
| Publicação do BOM 1.5.0 | — | **Sem volta.** Versão publicada no Central não é apagada. Corrigir com um 1.5.1 |

Não há migração de banco, então voltar a versão não envolve dados. Ensaie a volta uma vez na story 5: recompilar o Flow da story 2 com o BOM 1.4.4.

## Coexistence and backfill

Não há dados a migrar. A convivência é de versões entre os repositórios:

```mermaid
flowchart LR
  S1["Story 1<br/>Flow verde"] --> S2["Story 2<br/>Testes de subida e CI"]
  S2 --> S5["Story 5<br/>Flow, BOM 1.5.0"]
  S3["Story 3<br/>BOM 1.5.0"] --> S4["Story 4<br/>Foundation, BOM 1.5.0"]
  S4 --> S5
```

- As stories 1 e 2 podem andar em paralelo com as 3 e 4.
- **Não misture:** Foundation compilada com um BOM e Flow com outro. As duas linhas da Foundation usam `1.2.0-SNAPSHOT`, então o `~/.m2` guarda só a última instalada. Reinstale a Foundation ao trocar de linha.
- Spring Boot e Spring Cloud mudam juntos: o 2026.0 pede o Boot 4.2, e o 2025.1 não o aceita.

## Cutover sequence

Os patches estão em [patches/](patches/) e foram testados. Use como referência e confira cada trecho.

| Fase | Ação | Entrada | Verificação | Se falhar |
|---|---|---|---|---|
| 1 | Flow: aplicar as [correções](../correcoes-build-testes-flow.md) ([patch](patches/1-flow-build-verde.patch)) | — | `mvn verify -fae` com 1.193 testes | Descartar a branch |
| 2 | Flow: testes de subida, Redis do `server-fat` e CI (sem patch) | Fase 1 | O CI aprova um PR são e reprova um quebrado | Descartar a branch |
| 3 | BOM: versões, plugin fixo e convergência ([patch](patches/3-bom.patch)) | — | `mvn clean install -Dgpg.skip` | Descartar a branch |
| 4 | Foundation: BOM 1.5.0 ([patch](patches/4-foundation.patch)) | Fase 3 instalada | 573 testes | Descartar a branch |
| 5 | Flow: BOM 1.5.0, OTLP e fim das fixações manuais ([patch](patches/5-flow.patch)) | Fases 2 e 4 | 1.193 testes mais os de subida | Voltar ao BOM 1.4.4 |
| 6 | Publicar BOM e Foundation | Fases 1 a 5 aceitas | Artefatos visíveis no Central | Corrigir com nova versão |

O patch da fase 5 parte do Flow com a fase 1 aplicada.

**Responsáveis:** as fases 1 a 5 são do `bmad-build`, com revisão do Saw. A fase 6 é do Saw.

**Fim de linha:** no Flow, `pom.xml` e o `bootstrap.yml` do `organization-boot` usam CRLF. O documento de correções cita só o segundo. Preserve nos dois.

## Communication and decommission

- Registrar no `CHANGELOG.md` do BOM e da Foundation os saltos de Jasypt e REST Assured, e a troca para `hypersistence-utils-hibernate-73`.
- Atualizar no `README.md` do BOM a tabela de compatibilidade: linha 1.5.x com Boot 4.2.x.
- Depois da story 5, regenerar o `.scos-map`, que guarda versões.
- A linha 1.4.x do BOM pode ser encerrada quando Foundation e Flow estiverem no 1.5.0.

## Open questions

As duas perguntas em aberto estão no [PRD](../prd-epic-spring-boot-4-2-1/prd-epic-spring-boot-4-2-1.md#open-questions): o servidor que recebe o OTLP e a meta de segurança. Nenhuma trava o início.

**Decidido em 23/12/2026:** Redis simples no `organization-boot`, rastreamento por OTLP e `SCOS_CACHE_HOST` no `server-fat`.

**Respondido:** `cryptography.algorithm: md5` é configuração morta. O `jdempotent` usa SHA-256 fixo no código e não lê a chave. Pode sair dos dois `bootstrap.yml`.

### Fontes

- [Spring Boot 4.2.1](https://spring.io/blog/2026/12/17/spring-boot-4-2-1-available-now/)
- [Notas do Spring Framework 7.1](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes)
- [Resumo das quebras do Boot 4.2](https://stevenpg.com/posts/spring-boot-4-2-whats-new-what-breaks/), de terceiro. As notas oficiais não abriram completas
- [Guia do Spring Cloud 2026.0](https://ankurm.com/spring-cloud-2026-0-paddington-migration-guide/), de terceiro
- [REST Assured 7](https://rest-assured.io/release-notes/7-0/)
- [Jasypt Spring Boot](https://github.com/ulisesbocchio/jasypt-spring-boot)
- [Fim do exportador Zipkin no OpenTelemetry](https://opentelemetry.io/blog/2025/deprecating-zipkin-exporters/)
- [hypersistence-utils](https://github.com/vladmihalcea/hypersistence-utils)
