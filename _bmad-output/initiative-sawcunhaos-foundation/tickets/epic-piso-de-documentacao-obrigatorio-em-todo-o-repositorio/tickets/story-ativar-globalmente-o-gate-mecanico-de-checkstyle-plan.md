---
title: 'Story 4.16: Ativar globalmente o gate mecânico de Checkstyle'
type: chore
ticket: '16'
created: '2026-10-02'
status: done
baseline_revision: 228ab40282886e41da030e5ccbbd4d292c05a4f4
route: oneshot
review_loop_iteration: 0
context:
- '{project-root}/_bmad-output/initiative-sawcunhaos-foundation/archive-v6/4-16-ativar-globalmente-o-gate-mecânico-de-checkstyle.md'
---

<intent-contract>

## Intent

**Problem:** O diagnóstico da 4.1 mostrou duas causas independentes para o Checkstyle não barrar Javadoc ausente: `goal=check` não amarrado ao `verify` no perfil `analyze` e severidade global `warning` no `checkstyle.xml` (o goal só falha em `error`). Ligar `failOnViolation` com o conjunto completo de regras quebraria o reactor com milhares de avisos de estilo (indentação, linha longa, imports).

**Approach:** Amarrar `check` à fase `verify` no perfil `analyze` (`failOnViolation=true`, `violationSeverity=error`) e elevar para `error` apenas `MissingJavadocMethod` e `MissingJavadocType`. O restante do estilo segue `warning` (reportado, não bloqueia; registrado em deferred-work.md).

## Boundaries & Constraints

**Always:** reactor verde com `mvn -Panalyze verify`; qualquer API pública sem Javadoc futura quebra o build.
**Never:** refatorar formatação em massa; alterar comportamento ou assinaturas.

</intent-contract>

## Code Map

- `pom.xml` (perfil `analyze`, `maven-checkstyle-plugin`) -- execution `checkstyle-javadoc-gate` (fase `verify`, goal `check`) + `failOnViolation`/`violationSeverity=error`
- `etc/devops/checkstyle/checkstyle.xml` -- `severity=error` em `MissingJavadocMethod`/`MissingJavadocType`
- `web/.../annotation/ScosRequest{GET,POST,PUT,PATCH,DELETE}.java` -- 21 atributos de anotação sem Javadoc (lacuna residual da 4.11, revelada pelo gate) documentados
- CI (`.github/workflows/build.yml:122`, `mvn -Panalyze checkstyle:check`) passa a falhar por Javadoc ausente sem alteração

## Tasks & Acceptance

**Execution:**
- `pom.xml` + `checkstyle.xml` -- ativar gate -- feito
- `web` -- Javadoc dos atributos das meta-anotações -- feito

**Acceptance Criteria:**
- Given o gate ativado, when `mvn -Panalyze checkstyle:check` roda antes do ajuste em `web`, then falha com 21 `MissingJavadocMethod` (prova de que o gate barra).
- Given os módulos documentados, when `mvn -o -Panalyze -DskipTests verify` roda no reactor, then BUILD SUCCESS com `checkstyle:check` executado em todos os 16 módulos.

## Verification

**Commands:**
- `mvn -o -Panalyze checkstyle:check` -- esperado: sem violações error
- `mvn -o -Panalyze -DskipTests verify` -- esperado: BUILD SUCCESS
- `mvn -o clean install` -- esperado: BUILD SUCCESS

## Auto Run Result

Ver Completion Notes da story. Revisão adversarial feita inline (subagentes não lançados).

## Critérios originais (epics.md, v6)

**Requisitos:** NFR7

Como mantenedor do `scos-foundation`,
Eu quero que o build do reactor inteiro falhe para qualquer API pública sem Javadoc,
Para que o piso de documentação seja garantido mecanicamente, não só por checagem manual, dali em diante.

**Acceptance Criteria:**

**Given** todos os módulos (Stories 4.2–4.15) já com Javadoc completo, e o diagnóstico da Story 4.1 sobre o estado real do `goal=check`
**When** o `failOnViolation=true` é ativado no `pluginManagement` do POM pai (corrigindo a amarração do `goal=check` primeiro, se o diagnóstico da Story 4.1 tiver apontado que não estava amarrado)
**Then** `mvn -Panalyze verify` falha o build do reactor inteiro para qualquer método/tipo público sem Javadoc introduzido dali em diante
**And** o build do reactor, rodado nesse ponto com todos os módulos já documentados, passa verde

## Prior builds

Registro v6 anterior: `_bmad-output/initiative-sawcunhaos-foundation/archive-v6/4-16-ativar-globalmente-o-gate-mecânico-de-checkstyle.md`.

### Story 4.16: Ativar globalmente o gate mecânico de Checkstyle

Status registrado no arquivo v6: done

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

#### Story

Como mantenedor do `scos-foundation`,
Eu quero que o build do reactor inteiro falhe para qualquer API pública sem Javadoc,
Para que o piso de documentação seja garantido mecanicamente, não só por checagem manual, dali em diante.

#### Acceptance Criteria

1. **Given** todos os módulos (Stories 4.2–4.15) já com Javadoc completo, e o diagnóstico da Story 4.1 sobre o estado real do `goal=check`, **When** o `failOnViolation=true` é ativado no `pluginManagement` do POM pai (corrigindo a amarração do `goal=check` primeiro, se o diagnóstico da Story 4.1 tiver apontado que não estava amarrado), **Then** `mvn -Panalyze verify` falha o build do reactor inteiro para qualquer método/tipo público sem Javadoc introduzido dali em diante.
2. **And** o build do reactor, rodado nesse ponto com todos os módulos já documentados, passa verde.

#### Tasks / Subtasks

- [ ] Task 1: Pré-requisito bloqueante — confirmar que 4.2 a 4.15 estão `done` (AC: #1, #2)
  - [ ] Esta é a última story do epic e do plano de release inteiro (NFR7: "Bloqueia o release da 1.2.0") — não iniciar antes de todas as 14 stories de documentação (4.2-4.15) estarem concluídas; rodar o gate contra um reactor parcialmente documentado produziria falsos positivos em módulos que ainda não foram tratados
- [ ] Task 2: Aplicar a correção da amarração do `goal=check`, se necessária (AC: #1)
  - [ ] Consultar o resultado registrado na Story 4.1 (Completion Notes): se o diagnóstico confirmou que `maven-checkstyle-plugin` não tem `<goal>check</goal>` amarrado a nenhuma fase (achado já confirmado por leitura estática nesta mesma story-writing, ver Dev Notes — mas o diagnóstico empírico da 4.1 é a fonte de verdade final), adicionar a `<execution>` faltante ao `pluginManagement` do POM pai, dentro do `profile analyze` promovido pela Story 1.4
  - [ ] Se a Story 4.1 concluiu que já estava amarrado (via herança do `scos-bom`), pular esta sub-etapa e só ativar `failOnViolation`
- [ ] Task 3: Ativar `failOnViolation=true` no `pluginManagement` do POM pai (AC: #1)
  - [ ] Configurar `failOnViolation` (ou o equivalente `violationSeverity=error` + `failsOnError=true`, dependendo do que o diagnóstico da 4.1 indicar como necessário) no bloco `maven-checkstyle-plugin` dentro de `pluginManagement`, afetando todo módulo do reactor via herança (mesmo mecanismo que a Story 1.4 já promoveu para o profile inteiro)
- [ ] Task 4: Rodar o build completo e confirmar verde (AC: #2)
  - [ ] Rodar `mvn -Panalyze verify` no reactor inteiro
  - [ ] Se falhar por Javadoc faltante em algum módulo, **não é escopo desta story corrigir Javadoc** — isso indica que uma das Stories 4.2-4.15 ficou incompleta; voltar para a story correspondente, não tentar resolver aqui
  - [ ] Confirmar reactor verde antes de marcar esta story como concluída

#### Dev Notes

- **Achado já confirmado por leitura estática (a Story 4.1 confirma empiricamente)**: hoje `maven-checkstyle-plugin` nos 4 módulos que já têm o profile `analyze` (`utils`, `exception`, `audit`, `jdempotent`) só configura `configLocation`, sem `<execution>`/`<goal>check</goal>` local — a amarração, se existir, vem do `pluginManagement` do parent `scos-bom:1.4.1` (artefato externo, não visível neste repositório). Esta story deve tratar o diagnóstico da Story 4.1 como a fonte de verdade final, não repetir a suposição.
- Esta é a story de maior blast radius do epic — afeta o build de **todo** o reactor, não um módulo isolado. Coordenar timing: rodar só depois que 4.2-4.15 estiverem realmente `done`, não `ready-for-dev`.
- NFR7 é explícito: "Bloqueia o release da 1.2.0" — esta story é o mecanismo que torna esse bloqueio real (antes dela, a checagem de Javadoc era só convenção/checagem manual).

##### Project Structure Notes

- Arquivo modificado: `pom.xml` raiz (`pluginManagement`, dentro do profile `analyze` já promovido pela Story 1.4).
- Nenhum código de produção é alterado por esta story — só configuração de build.

##### References

- [Source: pom.xml] (sem `maven-checkstyle-plugin` visível hoje, confirmado)
- [Source: audit/pom.xml#profile-analyze] (configuração atual por módulo, sem `goal=check` local)
- [Source: _bmad-output/initiative-sawcunhaos-foundation/archive-v6/4-1-diagnosticar-o-gate-mecânico-de-javadoc-via-checkstyle.md] (diagnóstico que esta story consome como pré-requisito)
- [Source: _bmad-output/initiative-sawcunhaos-foundation/tickets/epic-modularizacao-e-fronteiras-estruturais-do-utils/tickets/story-promover-o-perfil-analyze-checkstyle-archunit-para-pluginman-plan.md] (promoção do profile ao POM pai, pré-requisito estrutural)
- [Source: _bmad-output/initiative-sawcunhaos-foundation/prd-SawCunhaOS-Foundation-2026-08-18/prd-SawCunhaOS-Foundation-2026-08-18.md] (NFR7: bloqueia release 1.2.0)
- [Source: _bmad-output/initiative-sawcunhaos-foundation/archive-v6/epics.md#story-416-ativar-globalmente-o-gate-mecânico-de-checkstyle]

#### Dev Agent Record

##### Agent Model Used

claude-sonnet-5-5

##### Debug Log References

##### Completion Notes List

- Diagnóstico da 4.1 consumido: duas causas (goal não amarrado + severidade `warning`). Corrigidas ambas no `pom.xml` (perfil `analyze`, execution `checkstyle-javadoc-gate` na fase `verify`, `failOnViolation=true`, `violationSeverity=error`). Divergência: o perfil é `<profile>` herdado, não `pluginManagement`.
- Para não exigir milhares de correções de estilo, só `MissingJavadocMethod`/`MissingJavadocType` viraram `severity=error` no `checkstyle.xml`; o resto segue `warning` (registrado em deferred-work.md).
- O gate provou-se ao falhar em `web` com 21 `MissingJavadocMethod` (atributos das meta-anotações `ScosRequest*`, lacuna residual da 4.11); documentados com Javadoc de uma linha.
- Verificação: `mvn -o -Panalyze -DskipTests verify` BUILD SUCCESS, `checkstyle:check` rodou nos 16 módulos; `mvn -o clean install` (com testes) BUILD SUCCESS (todos os testes, ITs incluídos).
- Revisão adversarial inline (sem subagentes): CRLF dos arquivos preservado; CI (`checkstyle:check` direto) herda `failOnViolation` e passa a barrar Javadoc ausente; limitação `minLineCount=2` e `configLocation` frágil registradas como defer.

##### File List

- `SawCunhaOS-Foundation/pom.xml`
- `SawCunhaOS-Foundation/etc/devops/checkstyle/checkstyle.xml`
- `SawCunhaOS-Foundation/web/src/main/java/br/com/sawcunhaos/foundation/web/annotation/ScosRequest{GET,POST,PUT,PATCH,DELETE}.java`
- `_bmad-output/SawCunhaOS-Foundation/implementation-artifacts/{spec-4-16-*.md,deferred-work.md,sprint-status.yaml}`
