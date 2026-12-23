---
title: "PRD — SCOS no Spring Boot 4.2.1"
template: prd-epic
version: 1.2.0
status: final
created: "2026-12-23"
updated: "2026-12-23"
sources:
- _bmad-output/epic-spring-boot-4-2-1/correcoes-build-testes-flow.md
- _bmad-output/epic-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1.md
---

# PRD — SCOS no Spring Boot 4.2.1

## Table of Contents

- [Context](#context)
- [Invariants](#invariants)
- [Journeys and flows](#journeys-and-flows)
- [Requirements](#requirements)
- [Rules, edge cases and failure modes](#rules-edge-cases-and-failure-modes)
- [Instrumentation](#instrumentation)
- [Seams](#seams)
- [Chunky story slice map](#chunky-story-slice-map)
- [Open questions](#open-questions)

## Context

**Problema.** O SCOS está no Spring Boot 4.1.1, e o Flow, que é o produto, não compila com `mvn verify`. Sem CI no Flow, ninguém foi avisado. Construir a versão maior sobre essa base misturaria defeito antigo com defeito novo.

**Por que agora.** Decisão do Saw em 23/12/2026:

1. preparar a base para a versão maior do SCOS;
2. ficar em versões com correção de segurança e suporte;
3. manter as dependências em dia.

**Quem é afetado.** Quem desenvolve o SCOS e quem opera as três aplicações do Flow.

**Dentro do escopo**

- Correções do build e dos testes do Flow.
- Spring Boot 4.2.1 e demais dependências no BOM, na Foundation e no Flow.
- Rastreamento por OTLP no lugar do exportador do Zipkin.
- Testes de subida do `server-fat` e do `flow-organization-grpc-boot`.
- Endereço do Redis no `server-fat` fora do perfil `dev`.
- CI no Flow.

**Fora do escopo**

- Arquitetura multi-clínica, módulos novos e regra de negócio.
- Mudança nos contratos REST e gRPC.
- Escolha e instalação do servidor que recebe o OTLP.
- Publicação do BOM 1.5.0 e da Foundation 1.2.0 no Maven Central. É um passo do Saw, depois do aceite.

**Resultado esperado**

| ID | Medida | Hoje | Passable | Good | Excellent (alvo) |
|---|---|---|---|---|---|
| OKR-1 | Testes que passam na cadeia, com o enforcer ligado | Foundation 573 de 573; Flow não compila | 1.766 no Boot 4.2.1 | 1.766 mais os testes de subida | Good, com o CI do Flow aprovado |

**Termos**

| Termo | Significado |
|---|---|
| BOM | `sawcunha-open-system-bom`, que define as versões do ecossistema |
| Foundation | `SawCunhaOS-Foundation`, a biblioteca usada pelo Flow |
| Flow | `SawCunhaOS-Flow`, o produto |
| Aplicações do Flow | `server-fat`, `flow-organization-boot` e `flow-organization-grpc-boot` |
| Linha de base | 573 testes na Foundation e 1.193 no Flow, medidos em 22/12/2026 |
| Fixação manual | Versão escrita no `pom.xml` de um projeto para contornar conflito |

## Invariants

- **INV-1 — Sem atalho:** O aceite nunca deve usar `-Denforcer.skip`, `-DskipTests`, `-Dmaven.test.failure.ignore` ou `@Disabled`.
- **INV-2 — Nenhum teste a menos:** Cada story deve terminar com pelo menos o número de testes da linha de base do repositório.
- **INV-3 — Versão no BOM:** O BOM deve declarar toda versão usada por mais de um repositório.
- **INV-4 — Commit autorizado:** SE o Saw não autorizou, ENTÃO o agente não deve fazer commit nem push nos três repositórios.

## Journeys and flows

### UJ-1 — O Flow volta a ser confiável

O Saw clona o Flow e quer saber se ele está saudável.

1. Ele instala BOM e Foundation e roda `mvn verify`. O build passa, sem conflito de versão (REQ-01).
2. Os contêineres sobem sozinhos, sem variável no terminal (REQ-02, REQ-03, REQ-04).
3. Os testes de subida provam que `server-fat` e `flow-organization-grpc-boot` iniciam (REQ-13, REQ-18).
4. Ele abre um PR, e o CI roda tudo (REQ-19, REQ-20).

**Momento de valor:** 1.193 testes verdes, mais os de subida, em um repositório que antes não compilava.

### UJ-2 — A cadeia muda de versão sem susto

O Saw atualiza a base antes de começar a versão maior.

1. Ele instala o BOM 1.5.0, que traz o Boot 4.2.1 e as demais versões (REQ-05, REQ-06, REQ-07).
2. A Foundation compila e passa nos 573 testes (REQ-08).
3. O Flow compila sem fixação manual e passa nos 1.193 testes (REQ-09, REQ-10).
4. Ele compara a contagem por módulo com a linha de base (REQ-14).

**Momento de valor:** nenhum teste a menos do que antes da mudança.

### UJ-3 — A aplicação sobe e pode ser rastreada

Quem opera o Flow instala a nova versão.

1. A aplicação sobe. Se o Spring Cloud não combinar com o Boot, ela para e diz o motivo (REQ-12).
2. Com um endereço OTLP configurado, os rastros chegam ao servidor (REQ-11, REQ-15).
3. Sem endereço, a aplicação funciona normalmente e não tenta enviar (REQ-16).
4. As métricas continuam no Prometheus, como hoje (REQ-17).

**Momento de valor:** uma requisição aparece rastreada de ponta a ponta, sem o exportador que deixou de existir.

## Requirements

**Flow na versão atual**

- **REQ-01 — Convergência atual:** QUANDO `mvn verify` roda no Flow com o BOM 1.4.4, o enforcer deve aprovar todos os módulos.
- **REQ-02 — Ambiente de teste:** QUANDO os testes do `flow-organization-boot` iniciam, os contêineres devem subir sem variável de ambiente extra no terminal.
- **REQ-03 — Namespace do jdempotent:** O `flow-organization-boot` deve definir `scos.jdempotent.namespace` como `scos_organization`.
- **REQ-04 — Redis simples:** O `flow-organization-boot` deve conectar ao Redis simples por `SCOS_CACHE_HOST` e `SCOS_CACHE_PORT`.

**Versões**

- **REQ-05 — BOM 4.2.1:** O BOM 1.5.0 deve gerenciar as versões da tabela [Versões](../migration-plan-spring-boot-4-2-1/migration-plan-spring-boot-4-2-1.md#versões) do plano de migração.
- **REQ-06 — Plugin fixo:** O BOM deve fixar o `spring-boot-maven-plugin` na versão do Spring Boot.
- **REQ-07 — Convergência no BOM:** O BOM deve resolver os conflitos de versão da Foundation e do Flow sem fixação manual nos projetos.
- **REQ-08 — Foundation 4.2.1:** QUANDO `mvn clean install` roda na Foundation com o BOM 1.5.0, os 573 testes devem passar.
- **REQ-09 — Flow 4.2.1:** QUANDO `mvn clean install` roda no Flow com o BOM 1.5.0, os 1.193 testes devem passar.
- **REQ-10 — Chave removida:** O Flow não deve definir `spring.mvc.pathmatch.matching-strategy` como `ant-path-matcher`.

**Aplicações e rastreamento**

- **REQ-11 — Sem exportador antigo:** O Flow não deve depender de `opentelemetry-exporter-zipkin`.
- **REQ-12 — Verificador ligado:** SE o Spring Cloud for incompatível com o Spring Boot, ENTÃO a aplicação do Flow deve falhar na subida.
- **REQ-13 — Subida provada:** QUANDO a suíte do Flow roda, os testes de subida devem carregar o contexto do `server-fat` e do `flow-organization-grpc-boot`.
- **REQ-15 — Envio por OTLP:** ONDE houver um endereço OTLP configurado, a aplicação do Flow deve enviar os rastros a esse endereço.
- **REQ-16 — Sem endereço:** SE não houver endereço OTLP configurado, ENTÃO a aplicação do Flow deve subir sem tentar enviar rastros.
- **REQ-17 — Métricas no Prometheus:** O Flow não deve enviar métricas por OTLP.
- **REQ-18 — Redis do server-fat:** O `server-fat` deve ler o endereço do Redis de `SCOS_CACHE_HOST` fora do perfil `dev`.

**Medição e CI**

- **REQ-14 (OKR-1) — Contagem registrada:** QUANDO uma story termina, o plano da story deve registrar o total de testes por módulo.
- **REQ-19 (OKR-1) — CI no Flow:** QUANDO um PR é aberto ou atualizado no Flow, o CI deve rodar `mvn verify`.
- **REQ-20 — CI reprova:** SE um teste ou uma regra do enforcer falhar, ENTÃO o CI deve reprovar o PR.

## Rules, edge cases and failure modes

| Caso | O que acontece | Requisito |
|---|---|---|
| SNAPSHOT do BOM ou da Foundation fora do ar, como em 22/12/2026 | O CI compila os dois a partir do código antes do Flow | REQ-19 |
| Um erro do documento de correções não se reproduz | A correção não é aplicada, e o Saw é avisado | REQ-01 |
| Servidor OTLP fora do ar | A requisição do usuário não falha. Provar no teste de subida | REQ-15 |
| Módulo com menos testes que a linha de base | A story é reprovada, mesmo com tudo verde | REQ-14 |
| Foundation instalada com um BOM e Flow compilado com outro | Resultado inválido. Reinstalar a Foundation e repetir | REQ-09 |
| Valor cifrado com Jasypt anterior ao 6 | Precisa da configuração antiga ou de nova cifragem. Nenhum módulo usa Jasypt hoje | REQ-05 |

## Instrumentation

| Medida | Onde se lê | Quem lê |
|---|---|---|
| Testes por módulo | Linhas `Tests run` do log do Maven. Não usar os XML: o Surefire 3.5.4 perde classes `@Nested` | Quem fecha a story |
| Resultado do CI | Aba Checks do PR no Flow | Saw |

## Seams

| Outro lado | O que este épico precisa ou oferece | Dono | Se não estiver disponível |
|---|---|---|---|
| Servidor que recebe OTLP | Um endereço para os rastros | Saw | O Flow roda sem exportar (REQ-16) |
| Deploy do `flow-organization-boot` | Trocar `SCOS_CACHE_MASTER` e `SCOS_CACHE_SENTINELS` por `SCOS_CACHE_HOST` | Saw | A aplicação não sobe |
| Painéis do Grafana | Conferir `http.server.requests`: respostas 5xx passam a marcar `error` | Saw | Alertas podem mudar de valor |
| Versão maior do SCOS | Oferece a base no Boot 4.2.1, com CI | Saw | — |

## Chunky story slice map

1. **Flow compila e passa nos testes na versão atual** — UJ-1, passos 1 e 2.
2. **O Flow ganha testes de subida e CI** — UJ-1, passos 3 e 4. Vem antes do salto, para proteger a atualização.
3. **BOM 1.5.0 entrega as versões do 4.2.1** — UJ-2, passo 1.
4. **Foundation passa no 4.2.1** — UJ-2, passo 2.
5. **Flow passa no 4.2.1, com rastreamento por OTLP** — UJ-2, passos 3 e 4, e UJ-3.

**100% REQ Coverage Matrix**

| Story | Requisitos | Invariantes |
|---|---|---|
| 1 | REQ-01, REQ-02, REQ-03, REQ-04, REQ-14 (OKR-1) | INV-1, INV-2, INV-4 |
| 2 | REQ-13, REQ-14 (OKR-1), REQ-18, REQ-19 (OKR-1), REQ-20 | INV-1, INV-2, INV-4 |
| 3 | REQ-05, REQ-06, REQ-07 | INV-1, INV-3, INV-4 |
| 4 | REQ-08, REQ-14 (OKR-1) | INV-1, INV-2, INV-3, INV-4 |
| 5 | REQ-09, REQ-10, REQ-11, REQ-12, REQ-14 (OKR-1), REQ-15, REQ-16, REQ-17 | INV-1, INV-2, INV-3, INV-4 |

## Open questions

Nenhuma trava o início.

| ID | Pergunta | Dono | Quando |
|---|---|---|---|
| OQ-1 | Que servidor recebe o OTLP? O `docker-compose-grafana.yml` só tem o Zipkin 3.6.1, e não testei se ele aceita OTLP | Saw | Antes de ligar o envio em produção. Não trava: REQ-16 |
| OQ-2 | O motivo "segurança" pede uma meta própria, como nenhum CVE grave no `dependency-check`? O ensaio não rodou essa análise | Saw | Antes de fechar a story 4 |

**Decisões do Saw em 23/12/2026:** motivos da atualização, Redis simples, rastreamento por OTLP, e testes de subida, CI e Redis do `server-fat` dentro do escopo.

**Confirmado pelo Saw na revisão de 23/12/2026**

- A atualização entra na linha 1.5.0 do BOM, já aberta.
- Na Foundation, entra na `release/1.2.0`, ainda SNAPSHOT.
- O alvo do OKR-1 é Excellent, já que o CI entrou no escopo.
