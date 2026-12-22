---
title: 'Story 4.2: Documentar o módulo `core`'
type: chore
ticket: '2'
created: '2026-09-15'
status: done
route: oneshot
review_loop_iteration: 0
context:
- '{project-root}/_bmad-output/initiative-sawcunhaos-foundation/archive-v6/4-2-documentar-o-módulo-core.md'
- '{project-root}/SawCunhaOS-Foundation/audit/src/main/java/br/com/sawcunhaos/foundation/audit/specification/ScosAuditQueryService.java'
- '{project-root}/SawCunhaOS-Foundation/audit/README.md'
- '{project-root}/SawCunhaOS-Foundation/core/src/test/java/br/com/sawcunhaos/foundation/core/ArchitectureTest.java'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** O módulo `core` (Stories 1.7 e 2.8, ambas `done`) não tem Javadoc na maior parte da API pública — 12 dos 17 arquivos principais estão sem nenhum Javadoc de classe/interface/enum, e classes como `DateUtils` não têm nenhum dos 12 métodos públicos documentado. Decisões não-óbvias (overloads de `isDateValid` com rigor de ano bissexto diferente, exceções-marcador vazias, reflection insegura em `StringFieldUtils`, motivo do enum `Constant` de uma constante só) não têm comentário explicando o porquê. O módulo não tem README. O NFR7 do PRD trata isso como piso de documentação obrigatório, bloqueando a release 1.2.0.

**Approach:** Adicionar Javadoc em toda classe/interface/enum pública e método público de `core` ainda sem documentação, seguindo o padrão exato de `audit/ScosAuditQueryService.java` (resumo curto + `<p>` quando necessário + `@since 1.2.0`). Adicionar comentário inline nos pontos de lógica não-óbvia (ex.: os dois overloads de `isDateValid` com rigor bissexto diferente, as exceções-marcador vazias `ScosNoContentException`/`ScosNoRollbackException`, a reflection insegura em `StringFieldUtils.applyTransformation`, o motivo do enum `Constant` de uma constante só, e o contrato de `PropertiesOrder`/`ScosUserAuthentication`/`SpecificationFunction` a partir de quem consome fora do módulo). Criar `core/README.md` novo (o módulo não tem um hoje) com diagrama Mermaid do fluxo típico de uso, adaptando a estrutura de seções de `audit/README.md` sem as partes específicas de Spring/JPA — `core` não pode depender deles (regra ArchUnit `noSpringNoJpaNoServlet`). Não renomear `isWeenkend` nem alterar comportamento de nenhuma classe, incluindo as sem consumidor encontrado no reactor (`ValueType`, `ScosSecurityException`, `ScosBaseUseCase`) — documentação apenas; registrar essa observação nas Completion Notes da story ao final, sem remover nada.

</frozen-after-approval>

## Implementation Notes

- Javadoc novo escrito em inglês, igual ao Javadoc que já existia em parte do módulo (`ScosExceptionCode`, `ExceptionCode`, `HashUtils`, `LocaleService.getMessageOrDefault`) — decisão para não misturar idioma dentro do mesmo módulo. `core/README.md` em português, seguindo a língua de `audit/README.md` e do resto da documentação do repositório.
- Todos os 17 arquivos de `core/src/main/java` receberam Javadoc de classe/interface/enum e de todo método/constante pública ainda sem documentação, com `@since 1.2.0` (padrão de `audit/ScosAuditQueryService.java`). Comentários inline adicionados nos pontos mapeados na investigação: os dois overloads de `isDateValid` (bissexto-aware vs. não), as exceções-marcador `ScosNoContentException`/`ScosNoRollbackException`/`ScosSecurityException`, o motivo do enum `Constant` de uma constante só, o contrato de `PropertiesOrder`/`SpecificationFunction`/`ScosUserAuthentication` (confirmado lendo os consumidores reais em `web.PaginationUtils`, `jpa.SpecificationRepository`, `audit.ScosHibernateAuditListener`), e a reflection insegura de `StringFieldUtils.applyTransformation` (o comentário `//` de proveniência da Story 1.7 virou Javadoc do método público, preservado na íntegra).
- Surpresa: as reescritas de arquivo (Write) normalizaram CRLF→LF em 9 arquivos que já eram CRLF no repositório (`SpecificationFunction`, `ValueType`, `MethodNotImplementedException`, `ScosNoContentException`, `ScosNoRollbackException`, `ScosSecurityException`, `PropertiesOrder`, `LocaleService`, `ScosUserAuthentication`) mais `DateUtils` e `StringFieldUtils`, inflando o diff (toda linha marcada como removida+adicionada). Corrigido convertendo de volta para CRLF (`perl -i -pe 's/\r?\n/\r\n/'`) antes de finalizar — `git diff --stat` confirma agora só linhas novas.
- `isWeenkend` (typo histórico) não foi renomeado — fora de escopo de uma story de documentação; documentado com nota explicando o nome. Não renomeada nem removida nenhuma classe.
- Observação para triagem futura (não bloqueia esta story): `ValueType`, `ScosSecurityException` e `ScosBaseUseCase` não têm nenhum consumidor encontrado no reactor; `HashUtils` não tem teste (`HashUtilsTest` não existe, só `DateUtilsTest`/`StringFieldUtilsTest`/`ScosExceptionCodeTest`). Documentadas normalmente como API pública, sem remover nada.
- `core/README.md` criado com diagrama Mermaid do fluxo típico (import isolado vs. app Spring completa implementando os contratos de `specification`), seção de dependência Maven, exemplos de uso dos três utilitários, explicação do mapeamento RFC 9457 das exceções, tabela dos contratos a implementar e troubleshooting (regra ArchUnit + o typo do `isWeenkend`).
- `mvn -pl core -am compile` e `mvn -pl core test` passaram sem erro (inclui `ArchitectureTest`, que continua verde — nenhum import de Spring/JPA/Servlet foi introduzido).
- Revisão (blind-hunter) aplicada: 8 patches simples no Javadoc/README (ver Review Triage Log), 1 achado adiado para `deferred-work.md` (README raiz desatualizado, pré-existente e mais amplo que este módulo), e 1 achado (o `@since 1.2.0` em massa) verificado como falso — `core` é um módulo novo do ciclo 1.2.0 (não existe nas tags `1.0.0`/`1.1.0`), então `@since 1.2.0` está correto para as 17 classes. `mvn -pl core test` reexecutado após os patches, verde.

## Review Triage Log

Camada rodada: blind-hunter (11 achados, piso N=5 para ~20,4kB de conteúdo alterado). Iteração de review: 1.

1. **[blind-hunter] Quase todo `@since 1.2.0` adicionado está factualmente errado — a maioria das classes já existia desde 1.0.0/1.1.0 em outro módulo/pacote.** Verdict: `false`. Evidência: `core/` (o artefato `scos-foundation-core`) não existe em nenhuma das tags `1.0.0`/`1.1.0` (`git ls-tree -r 1.0.0 --name-only | grep '^core/'` vazio; `<modules>` do `pom.xml` raiz nessas tags lista só `utils`/`exception`/`audit`/`jdempotent`[/`security`], sem `core`) — confirmado também que as classes com comentário "Story 2.8: moved here from `exception`" viviam em `br.com.sawcunhaos.foundation.exception.error.*` (FQN diferente) nas tags 1.0.0/1.1.0, e `StringFieldUtils` mudou de assinatura ao migrar de `utils` para `core` (Story 1.7). O módulo `core` e todo o seu FQN atual só existem a partir do ciclo 1.2.0 — `@since 1.2.0` está correto para as 17 classes.
2. **[blind-hunter] `LocaleService.getMessageOrDefault` ficou sem `@param`/`@return`, inconsistente com os 3 métodos novos do mesmo arquivo.** Verdict: `low`. → `patch` (tags adicionadas).
3. **[blind-hunter] `ScosException`: só o campo `args` ganhou Javadoc; `code`/`httpCode`/`title` (todos expostos por `@Getter`) continuam sem, apesar do Javadoc da classe discutir os defaults deles.** Verdict: `medium` (getters gerados pelo Lombok são a API pública real destes campos). → `patch` (Javadoc adicionado aos 3 campos).
4. **[blind-hunter] `README.md` raiz não lista `core` no índice de módulos — `core/README.md` novo fica sem link a partir do topo do repositório.** Verdict: `medium`, mas pré-existente e mais amplo (faltam também `jpa`/`cache`/`feign`/`spring`/`archtest`/etc., não causado por esta story). → `defer` (`deferred-work.md`).
5. **[blind-hunter] Diagrama Mermaid original agrupava os 4 contratos em um nó só com setas para `web`/`audit`, implicando conexões que não existem (`PropertiesOrder`→`web.PaginationUtils` nem aparecia; `ScosBaseUseCase` não tem consumidor nenhum).** Verdict: `medium`. → `patch` (diagrama redesenhado com um nó por contrato e as setas reais).
6. **[blind-hunter] `ScosBaseUseCase` não revelava "zero consumidores", inconsistente com `ScosSecurityException` no mesmo diff, que revela.** Verdict: `low`. → `patch` (nota adicionada a `ScosBaseUseCase` e `ValueType`, mesma observação).
7. **[blind-hunter] Javadoc novo de `isDateValid(day, month)` documenta a lacuna de ano bissexto mas não a ausência de limite inferior (`day` 0 ou negativo é aceito).** Verdict: `medium` (documentação nova que já discute os limites do método, mas incompleta). → `patch` (nota adicionada; comportamento não alterado, fora de escopo).
8. **[blind-hunter] `HashUtils.createHash(null)` lança `NullPointerException` não documentado, ao contrário do `pseudonymize` (mesma classe) que já documenta `@throws` para argumentos nulos.** Verdict: `low`. → `patch` (`@throws NullPointerException` adicionado).
9. **[blind-hunter] Pacote `enums` (`Constant`/`SpecificationFunction`/`ValueType`) ganhou Javadoc mas não é mencionado em nenhum lugar do `core/README.md`.** Verdict: `low`. → `patch` (seção "Enums" adicionada ao README).
10. **[blind-hunter] `DateUtils.isDateValid(day, month)` tem um branch morto/redundante (a checagem `day <= MONTH_30_DAY` do segundo `if` nunca é alcançada, pois o primeiro `if` já cobre `day <= MONTH_31_DAY` para o mesmo conjunto de meses).** Verdict: `low` (bug pré-existente, não introduzido por esta story). → `patch` (comentário inline apontando o branch morto, sem alterar comportamento — consistente com o escopo de documentação).
11. **[blind-hunter] Javadoc novo dos construtores de `ScosNoRollbackException`/`ScosSecurityException` diz "copying" como se cada subclasse copiasse os campos, mas ambas só delegam a `super(...)` — quem copia é `ScosException`.** Verdict: `low`. → `patch` (wording ajustado para "delegating to ... to copy").

## Critérios originais (epics.md, v6)

**Requisitos:** NFR7

Como consumidor avaliando o `core` antes de importar,
Eu quero Javadoc completo, comentários onde a lógica não é óbvia, README e diagrama de fluxo,
Para entender o contrato sem ler a implementação.

**Acceptance Criteria:**

**Given** o módulo `core` (Epic 1, Story 1.7; Epic 2, Story 2.8)
**When** a documentação é adicionada
**Then** toda API pública tem Javadoc, decisões não-óbvias têm comentário inline, e o README traz diagrama Mermaid do fluxo típico de uso

## Prior builds

Registro v6 anterior: `_bmad-output/initiative-sawcunhaos-foundation/archive-v6/4-2-documentar-o-módulo-core.md`.

### Story 4.2: Documentar o módulo `core`

Status registrado no arquivo v6: done

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

#### Story

Como consumidor avaliando o `core` antes de importar,
Eu quero Javadoc completo, comentários onde a lógica não é óbvia, README e diagrama de fluxo,
Para entender o contrato sem ler a implementação.

#### Acceptance Criteria

1. **Given** o módulo `core` (Epic 1, Story 1.7; Epic 2, Story 2.8), **When** a documentação é adicionada, **Then** toda API pública tem Javadoc, decisões não-óbvias têm comentário inline, e o README traz diagrama Mermaid do fluxo típico de uso.

#### Tasks / Subtasks

- [x] Task 1: Confirmar pré-requisito — módulo `core` existe (AC: #1)
  - [x] **Confirmado por leitura direta do repositório** (nesta execução): o módulo `core` já existe, com os 17 arquivos esperados das Stories 1.7 e 2.8 (`DateUtils`, `HashUtils`, `StringFieldUtils`, `PropertiesOrder`, `ScosBaseUseCase`, `ScosUserAuthentication`, `Constant`, `ScosExceptionCode`, `SpecificationFunction`, `ValueType`, `ScosException`, `ExceptionCode`, `LocaleService`, `MethodNotImplementedException`, `ScosNoContentException`, `ScosNoRollbackException`, `ScosSecurityException`).
  - [x] 1.7 e 2.8 confirmadas `done` no `sprint-status.yaml` antes de iniciar.
- [x] Task 2: Javadoc em toda API pública do `core` (AC: #1)
  - [x] Javadoc de classe/interface/enum e de todo método/constante pública ainda sem documentação, com `@since 1.2.0` (padrão de `audit/ScosAuditQueryService.java`) — ver Completion Notes para a verificação de que `1.2.0` é o valor correto (o módulo `core` não existe nas releases `1.0.0`/`1.1.0`).
  - [x] Cobre tanto as classes utilitárias (Stories 1.1/1.7) quanto o contrato de exceção (Story 2.8).
- [x] Task 3: Comentários inline onde a lógica não é óbvia (AC: #1)
  - [x] Comentários adicionados nos pontos não-óbvios reais (ver Completion Notes): overloads de `isDateValid`, exceções-marcador vazias, reflection em `StringFieldUtils`, motivo do enum `Constant`, contratos de `PropertiesOrder`/`SpecificationFunction`/`ScosUserAuthentication`, ausência de limite inferior em `isDateValid(day, month)`, branch morto no mesmo método, `NullPointerException` não documentado em `HashUtils.createHash`.
- [x] Task 4: README com diagrama Mermaid (AC: #1)
  - [x] `core/README.md` criado com diagrama Mermaid do fluxo típico, seção de dependência Maven, utilitários, enums, exceções (RFC 9457), contratos a implementar e troubleshooting — seguindo a estrutura de seções de `audit/README.md` adaptada (sem Spring/JPA).

#### Dev Notes

- Esta story só pode rodar depois que `core` já contiver seu conteúdo final (pós Stories 1.7 e 2.8) — documentar antes disso arrisca documentar um estado transitório.
- Padrão de Javadoc já estabelecido no repositório (seguir, não reinventar): ver `audit/src/main/java/.../specification/ScosAuditQueryService.java` — resumo curto, `<p>` para detalhe, tag `@since`.
- `core` não tem README hoje porque o módulo não existe — este é o primeiro README do módulo, não uma atualização.

##### Project Structure Notes

- Arquivo novo: `core/README.md`.
- Arquivos modificados: as classes públicas de `core` (Javadoc adicionado/revisado).

##### References

- [Source: _bmad-output/initiative-sawcunhaos-foundation/tickets/epic-modularizacao-e-fronteiras-estruturais-do-utils/tickets/story-extrair-o-modulo-core-plan.md]
- [Source: _bmad-output/initiative-sawcunhaos-foundation/tickets/epic-classificacao-e-formato-corretos-de-erros-http/tickets/story-mover-o-contrato-de-dominio-do-exception-para-o-core-plan.md]
- [Source: audit/src/main/java/br/com/sawcunhaos/foundation/audit/specification/ScosAuditQueryService.java] (padrão de Javadoc a seguir)
- [Source: audit/README.md] (padrão de estrutura de README a seguir)
- [Source: _bmad-output/initiative-sawcunhaos-foundation/archive-v6/epics.md#story-42-documentar-o-módulo-core]
- [Source: _bmad-output/initiative-sawcunhaos-foundation/prd-SawCunhaOS-Foundation-2026-08-18/prd-SawCunhaOS-Foundation-2026-08-18.md] (NFR7: piso de documentação obrigatório, bloqueia release 1.2.0)

#### Dev Agent Record

##### Agent Model Used

claude-sonnet-5

##### Debug Log References

##### Completion Notes List

- Javadoc adicionado em todo método/classe/interface/enum público de `core` ainda sem documentação (12 dos 17 arquivos estavam total ou parcialmente sem Javadoc), com `@since 1.2.0`, seguindo o padrão de `audit/ScosAuditQueryService.java`. **Verificado, não só copiado**: o revisor (blind-hunter) apontou que a maioria das classes "existe desde 1.0.0/1.1.0"; conferido via `git ls-tree`/`pom.xml` de cada tag que o módulo `core` (artefato `scos-foundation-core`) **não existe em nenhuma das tags `1.0.0`/`1.1.0`** — as classes com histórico anterior viviam em módulos diferentes (`exception`, `utils`) com FQN diferente, e `StringFieldUtils` mudou de assinatura ao migrar (Story 1.7). `@since 1.2.0` está correto para as 17 classes.
- Comentários inline adicionados nos pontos não-óbvios: os dois overloads de `isDateValid` (bissexto-aware vs. não, e a ausência de limite inferior no overload de 2 args — `isDateValid(0, 1)`/`isDateValid(-5, 3)` retornam `true`), um branch morto/redundante no mesmo método (`day <= MONTH_30_DAY && MONTHS_31_DAYS.contains(month)` nunca é alcançado), as exceções-marcador vazias (`ScosNoContentException` → HTTP 204; `ScosNoRollbackException` → pensada para `@Transactional(noRollbackFor=...)`; `ScosSecurityException` → sem uso ainda), o motivo do enum `Constant` de uma constante só, o contrato de `PropertiesOrder`/`SpecificationFunction`/`ScosUserAuthentication` (confirmado lendo os consumidores reais em `web.PaginationUtils`, `jpa.SpecificationRepository`, `audit.ScosHibernateAuditListener`), `HashUtils.createHash` lançando `NullPointerException` não documentado antes, e a reflection insegura de `StringFieldUtils.applyTransformation` (comentário `//` da Story 1.7 virou Javadoc do método público, texto preservado).
- `isWeenkend` (typo histórico) **não foi renomeado** — fora de escopo de uma story de documentação; documentado com nota explicando o nome. Nenhuma classe foi renomeada ou removida.
- Observação para triagem futura (não bloqueia esta story): `ValueType`, `ScosSecurityException` e `ScosBaseUseCase` não têm nenhum consumidor encontrado no reactor; `HashUtils` não tem teste próprio (`HashUtilsTest` não existe). Documentadas normalmente como API pública (com nota de "sem uso hoje" no Javadoc, por transparência), sem remover nada.
- `core/README.md` criado (módulo não tinha nenhum) com diagrama Mermaid do fluxo típico (um nó por contrato de `specification`, com as setas reais de injeção em `web`/`audit`/`jpa`), dependência Maven, seção de enums, utilitários, exceções RFC 9457, tabela de contratos a implementar e troubleshooting.
- Revisão (blind-hunter): 11 achados — 1 falso (o `@since` em massa, ver acima), 1 adiado (`README.md` raiz não lista `core` nem outros módulos do Epic 1 — pré-existente, cross-cutting, registrado em `deferred-work.md`), 9 corrigidos diretamente (detalhe completo no Review Triage Log do spec).
- `mvn -pl core -am compile` e `mvn -pl core test` verdes antes e depois dos patches da revisão (`ArchitectureTest`/`noSpringNoJpaNoServlet` incluído — nenhum import de Spring/JPA/Servlet introduzido).

##### File List

- `core/src/main/java/br/com/sawcunhaos/foundation/core/enums/Constant.java` (Javadoc)
- `core/src/main/java/br/com/sawcunhaos/foundation/core/enums/ScosExceptionCode.java` (`@since`)
- `core/src/main/java/br/com/sawcunhaos/foundation/core/enums/SpecificationFunction.java` (Javadoc)
- `core/src/main/java/br/com/sawcunhaos/foundation/core/enums/ValueType.java` (Javadoc)
- `core/src/main/java/br/com/sawcunhaos/foundation/core/exception/MethodNotImplementedException.java` (Javadoc)
- `core/src/main/java/br/com/sawcunhaos/foundation/core/exception/ScosException.java` (Javadoc, incl. campos)
- `core/src/main/java/br/com/sawcunhaos/foundation/core/exception/ScosNoContentException.java` (Javadoc)
- `core/src/main/java/br/com/sawcunhaos/foundation/core/exception/ScosNoRollbackException.java` (Javadoc)
- `core/src/main/java/br/com/sawcunhaos/foundation/core/exception/ScosSecurityException.java` (Javadoc)
- `core/src/main/java/br/com/sawcunhaos/foundation/core/sort/PropertiesOrder.java` (Javadoc)
- `core/src/main/java/br/com/sawcunhaos/foundation/core/specification/ExceptionCode.java` (Javadoc de `getHttpCode`, `@since`)
- `core/src/main/java/br/com/sawcunhaos/foundation/core/specification/LocaleService.java` (Javadoc)
- `core/src/main/java/br/com/sawcunhaos/foundation/core/specification/ScosBaseUseCase.java` (Javadoc)
- `core/src/main/java/br/com/sawcunhaos/foundation/core/specification/ScosUserAuthentication.java` (Javadoc)
- `core/src/main/java/br/com/sawcunhaos/foundation/core/utils/DateUtils.java` (Javadoc + comentários inline)
- `core/src/main/java/br/com/sawcunhaos/foundation/core/utils/HashUtils.java` (`@since`, `@throws`)
- `core/src/main/java/br/com/sawcunhaos/foundation/core/utils/StringFieldUtils.java` (Javadoc)
- `core/README.md` (novo)
- `_bmad-output/initiative-sawcunhaos-foundation/archive-v6/4-2-documentar-o-módulo-core.md` (este arquivo — Completion Notes, File List, tasks, status)
- `_bmad-output/initiative-sawcunhaos-foundation/archive-v6/sprint-status.yaml` (status da story)
- `_bmad-output/initiative-sawcunhaos-foundation/tickets/epic-piso-de-documentacao-obrigatorio-em-todo-o-repositorio/tickets/story-documentar-o-modulo-core-plan.md` (novo — spec do bmad-build para esta execução, rota `oneshot`)
- `_bmad-output/initiative-sawcunhaos-foundation/deferred-work.md` (nova entrada — README raiz desatualizado)
