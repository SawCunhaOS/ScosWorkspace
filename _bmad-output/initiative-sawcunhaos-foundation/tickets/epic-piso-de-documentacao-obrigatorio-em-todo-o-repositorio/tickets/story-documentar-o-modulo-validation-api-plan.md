---
title: 'Story 4.5: Documentar o módulo `validation-api`'
type: chore
ticket: '5'
created: '2026-09-15'
status: done
route: oneshot
review_loop_iteration: 0
context:
- '{project-root}/_bmad-output/initiative-sawcunhaos-foundation/archive-v6/4-5-documentar-o-módulo-validation-api.md'
- '{project-root}/SawCunhaOS-Foundation/validation-api/README.md'
- '{project-root}/SawCunhaOS-Foundation/jdempotent-api/README.md'
- '{project-root}/SawCunhaOS-Foundation/audit-api/src/main/java/br/com/sawcunhaos/foundation/audit/api/Auditable.java'
- '{project-root}/SawCunhaOS-Foundation/validation-api/src/main/java/br/com/sawcunhaos/foundation/validation/api/CPF.java'
- '{project-root}/SawCunhaOS-Foundation/validation-api/src/main/java/br/com/sawcunhaos/foundation/validation/api/CNPJ.java'
- '{project-root}/SawCunhaOS-Foundation/validation-api/src/main/java/br/com/sawcunhaos/foundation/validation/api/TaxIdentifier.java'
- '{project-root}/SawCunhaOS-Foundation/validation-api/src/main/java/br/com/sawcunhaos/foundation/validation/api/ZipCode.java'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** O módulo `validation-api` (nasceu na Story 1.9 — não na 1.5 como registrado na story original; confirmado pelo comentário do `pom.xml` raiz do reactor, `done`) já tem `README.md` com a frase de abertura exigida e a tabela "Conteúdo", mas falta a seção "Fluxo típico de uso" com diagrama Mermaid exigida pela AC1. No código, as 4 anotações (`@CPF`, `@CNPJ`, `@TaxIdentifier`, `@ZipCode`) já têm Javadoc de tipo, mas nenhum atributo (`message()`, `groups()`, `payload()`) tem Javadoc próprio, violando o padrão já estabelecido em `Auditable.java` (`audit-api`, Story 4.3) de documentar cada atributo individualmente — e a AC2 pede Javadoc em "toda anotação pública", não só no tipo.

**Approach:** Adicionar ao `validation-api/README.md` uma seção "Fluxo típico de uso" com diagrama Mermaid (`flowchart LR`), no mesmo padrão de `jdempotent-api/README.md` (subgraph "contrato" vs. subgraph "implementação", um nó por anotação, todas ligadas por aresta tracejada ao único nó de implementação — aqui, os `ConstraintValidator`s ligados via `META-INF/validation.xml`, não um aspecto AOP). Adicionar Javadoc a `message()`/`groups()`/`payload()` nas 4 anotações, documentando o efeito real de cada atributo (`message()` carrega um código `SCOS-XXX` resolvido externamente, não uma mensagem literal; `groups()`/`payload()` são os hooks padrão do Jakarta Bean Validation). Não alterar a frase de abertura, a tabela "Conteúdo", o Javadoc de tipo já existente, nem nenhum valor default/atributo/assinatura — só documentação.

</frozen-after-approval>

## Implementation Notes

- Pré-requisito confirmado por leitura direta: `validation-api` já existe (Story 1.9, `done`), com as 4 anotações (`@CPF`, `@CNPJ`, `@TaxIdentifier`, `@ZipCode`) e `README.md` com a frase de abertura e a tabela "Conteúdo" já presentes — a story original (4.5) registrava incorretamente "Epic 1, Story 1.5" e "criar `validation-api/README.md`"; a nota corrigida (Story 1.9, README pré-existente) foi documentada no `Intent`.
- Seção "Fluxo típico de uso" com diagrama Mermaid (`flowchart LR`) adicionada ao `README.md`, no padrão de `jdempotent-api/README.md` (subgraph contrato vs. implementação, arestas tracejadas), um nó por anotação e um nó por `ConstraintValidator` concreto (não um nó único, ver Review Triage Log).
- Javadoc adicionado a `message()`/`groups()`/`payload()` nas 4 anotações: `message()` documenta que o valor é um código `SCOS-XXX` (não uma mensagem literal), resolvido fora do módulo, com o módulo (`scos-foundation-core`) onde `ScosExceptionCode` vive e o risco de sobrescrevê-lo com um literal; `groups()`/`payload()` documentam que são os hooks padrão do Jakarta Bean Validation, não usados pelos validadores deste projeto (confirmado por busca dedicada em `validation/src/main`).
- Frase de abertura, tabela "Conteúdo" e Javadoc de tipo já existentes preservados sem alteração; nenhum valor default, atributo ou assinatura alterado — só documentação.
- `mvn -pl validation-api -am test` verde (inclui `ArchitectureTest`: só `@interface`/enum e nenhuma dependência além do JDK/`jakarta.validation-api`) antes e depois dos patches de revisão.
- Revisão (blind-hunter) aplicada: piso N=3 para ~5,3kB de conteúdo alterado, 9 achados. 4 patches simples (diagrama com nó por validador, Javadoc de `message()` citando o módulo `core` e o risco de sobrescrita, e a colisão `SCOS-009`/`EMAIL_INVALID` deixada explícita no Javadoc de `ZipCode`), 4 achados reais mas fora de escopo adiados para `deferred-work.md`, 1 achado de baixo valor rejeitado (ver Review Triage Log). `mvn -pl validation-api -am test` reexecutado após os patches, verde.

## Review Triage Log

Camada rodada: blind-hunter (9 achados, piso N=3 para ~5,3kB de conteúdo alterado). Iteração de review: 1.

1. **[blind-hunter] `ZipCode.message()` mantém o default `SCOS-009`, e o Javadoc novo (antes do patch) afirmava esse código como "quando o valor não é um CEP válido" sem citar que `ScosExceptionCode` já atribui `SCOS-009` a `EMAIL_INVALID` — colisão real, sem entrada própria de CEP no registro nem em `scos_utils_messages.properties`.** Verdict: `medium` (Javadoc novo reforçando uma colisão real em vez de sinalizá-la). → `patch`: Javadoc de `ZipCode.message()` passou a citar a colisão explicitamente, sem alterar o valor default. A correção do código-fonte da colisão (novo código dedicado a CEP) é `defer` — mudança de valor default vedada pelo Approach congelado desta spec, e toca o módulo `core`, fora do escopo de `validation-api`.
2. **[blind-hunter] Nenhum dos 4 Javadocs novos de `message()`/`groups()`/`payload()` documenta o comportamento de `CpfValidator.isValid` para `cpf == null` (chama `invalidMessagesFor` sem guard, ao contrário da convenção usual de Bean Validation).** Verdict: `medium`, mas fora de escopo: comportamento do validador concreto pertence ao módulo `validation` (Story 4.8), não a `validation-api`; documentá-lo aqui também exigiria alterar o Javadoc de tipo já existente, vedado pelo Approach. → `defer`.
3. **[blind-hunter] O Javadoc novo de `message()` não avisava que sobrescrever o valor com um literal (`@CPF(message = "...")`, o idiomático em Bean Validation) rompe a resolução via código `SCOS-XXX`.** Verdict: `medium` (risco real de uso indevido, relevante ao contrato que o Javadoc novo deveria cobrir). → `patch`: uma frase adicionada ao Javadoc de `message()` nas 4 anotações.
4. **[blind-hunter] O diagrama Mermaid novo colapsava as 4 anotações num único nó de implementação ("Validators"), escondendo o mapeamento 1:1 anotação→validador que a própria tabela "Conteúdo" do mesmo README já deixa explícito (`@CPF`→`CpfValidator` etc.), diferente do padrão de `audit-api/README.md` (2 nós de implementação para 2 comportamentos distintos).** Verdict: `medium` (diagrama novo, central ao propósito da story, inconsistente com conteúdo já existente no mesmo arquivo). → `patch`: nó único trocado por 4 nós (`CpfV`, `CnpjV`, `TaxIdV`, `ZipV`), um por validador.
5. **[blind-hunter] `MissingJavadocMethod` no `checkstyle.xml` inclui `ANNOTATION_FIELD_DEF`, mas `minLineCount=2` não pega atributos de anotação de uma linha só sem Javadoc — o gate mecânico não teria detectado a lacuna que esta story corrigiu.** Verdict: `medium`, mas fora de escopo: ajuste do gate mecânico é objeto das Stories 4.1/4.16 deste épico. → `defer`.
6. **[blind-hunter] O índice de módulos do `README.md` raiz continua sem citar `validation`/`validation-api`, mesma lacuna já registrada pela Story 4.2.** Verdict: `medium`, mas fora de escopo: corrigir exige atualizar o índice para todos os módulos ausentes de uma vez. → `defer` (nova entrada, sem checar duplicidade com a da Story 4.2, conforme instrução do workflow).
7. **[blind-hunter] O Javadoc novo de `groups()` não menciona que nenhuma das 4 anotações é `@Repeatable`, então não dá para empilhar duas instâncias com `groups()` diferentes no mesmo campo.** Verdict: `low` — fato genérico de qualquer anotação Java, não uma decisão de design específica deste módulo; incluir nos 4 arquivos infla o diff sem ganho real de clareza do contrato. → rejeitado (não vale o custo do patch, apesar de simples).
8. **[blind-hunter] O Javadoc novo de `message()` cita `ScosExceptionCode` sem dizer em qual módulo ele vive, apesar de `validation-api` não ter nenhuma dependência de compilação em `core` (confirmado pelo `pom.xml`).** Verdict: `medium` (lacuna real e barata de fechar). → `patch`: referência a `scos-foundation-core` adicionada ao Javadoc de `message()` nas 4 anotações.
9. **[blind-hunter] `ZipCode.java` mantém ordem de meta-anotações e espaçamento diferentes das outras 3 anotações do módulo.** Verdict: `low`, pré-existente, não causado por esta story (que só adicionou Javadoc aos atributos). → `defer`.

## Critérios originais (epics.md, v6)

**Requisitos:** NFR7

Como consumidor de domínio puro,
Eu quero saber pelo README que este artefato não executa nada sozinho,
Para não integrá-lo sem a implementação correspondente.

**Acceptance Criteria:**

**Given** o módulo `validation-api` (Epic 1, Story 1.5)
**When** a documentação é adicionada
**Then** o README abre com "este artefato não executa nada; a implementação é `scos-foundation-validation`" e traz diagrama Mermaid do fluxo típico de uso
**And** toda anotação pública tem Javadoc

## Prior builds

Registro v6 anterior: `_bmad-output/initiative-sawcunhaos-foundation/archive-v6/4-5-documentar-o-módulo-validation-api.md`.

### Story 4.5: Documentar o módulo `validation-api`

Status registrado no arquivo v6: done

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

#### Story

Como consumidor de domínio puro,
Eu quero saber pelo README que este artefato não executa nada sozinho,
Para não integrá-lo sem a implementação correspondente.

#### Acceptance Criteria

1. **Given** o módulo `validation-api` (Epic 1, Story 1.5), **When** a documentação é adicionada, **Then** o README abre com "este artefato não executa nada; a implementação é `scos-foundation-validation`" e traz diagrama Mermaid do fluxo típico de uso.
2. **And** toda anotação pública tem Javadoc.

#### Tasks / Subtasks

- [x] Task 1: Confirmar pré-requisito (AC: #1)
  - [x] **Confirmado por leitura direta (nesta execução)**: `validation-api` já existe — nasceu na Story 1.9 (não na 1.5 como registrado acima; confirmado pelo comentário do `pom.xml` raiz do reactor), com as 4 anotações (`@CPF`, `@CNPJ`, `@TaxIdentifier`, `@ZipCode`) e `README.md` com a frase de abertura e a tabela "Conteúdo" já presentes.
- [x] Task 2: README com frase de abertura obrigatória e diagrama (AC: #1)
  - [x] `validation-api/README.md` já abria com a frase exigida (pré-existente) — não alterada.
  - [x] Seção "Fluxo típico de uso" com diagrama Mermaid adicionada, no padrão de `jdempotent-api/README.md`: app consumidora anota campo/DTO com cada anotação → efeito só com `scos-foundation-validation` no classpath (um `ConstraintValidator` por anotação, ligado via `META-INF/validation.xml`).
- [x] Task 3: Javadoc em toda anotação pública (AC: #2)
  - [x] Javadoc adicionado a `message()`/`groups()`/`payload()` nas 4 anotações — só faltava documentação de atributo; o Javadoc de tipo já existia e foi preservado sem alteração.

#### Dev Notes

- Mesma regra das demais stories `*-api` (4.3, 4.4): sem gate de cobertura Jacoco, só `@interface`/`enum`.
- Não confundir `validation-api` (anotações Bean Validation, ex.: `@Cpf`, `@Cnpj`) com o módulo `validation` (Story 1.9, os value objects `Cpf`/`Cnpj`/`Email`/`TaxIdentifier` propriamente ditos) — são dois módulos distintos documentados por stories distintas (esta e a 4.8).

##### Project Structure Notes

- Arquivo novo: `validation-api/README.md`.
- Javadoc adicionado às anotações movidas para `validation-api`.

##### References

- [Source: _bmad-output/initiative-sawcunhaos-foundation/tickets/epic-modularizacao-e-fronteiras-estruturais-do-utils/tickets/story-criar-modulos-api-e-mover-as-anotacoes-de-contrato-plan.md]
- [Source: _bmad-output/initiative-sawcunhaos-foundation/tickets/epic-modularizacao-e-fronteiras-estruturais-do-utils/tickets/story-extrair-o-modulo-validation-plan.md] (módulo de implementação correspondente, não confundir)
- [Source: _bmad-output/initiative-sawcunhaos-foundation/archive-v6/epics.md#story-45-documentar-o-módulo-validation-api]

#### Dev Agent Record

##### Agent Model Used

Claude Sonnet 5 (bmad-build, rota oneshot)

##### Debug Log References

##### Completion Notes List

- Diagrama Mermaid ("Fluxo típico de uso") adicionado ao README, um nó por anotação e um nó por `ConstraintValidator` concreto; Javadoc adicionado aos atributos `message()`/`groups()`/`payload()` das 4 anotações. `mvn -pl validation-api -am test` verde (`ArchitectureTest`) antes e depois da revisão.
- `message()` documentado como um código `SCOS-XXX` (não mensagem literal), citando o módulo (`scos-foundation-core`) onde `ScosExceptionCode` vive e o risco de sobrescrevê-lo com um literal (rompe a resolução via `LocaleService`). No caso de `ZipCode`, o Javadoc também deixa explícita a colisão real encontrada: o default `SCOS-009` já é atribuído a `EMAIL_INVALID` em `ScosExceptionCode`, sem código dedicado a CEP no registro.
- Revisão blind-hunter encontrou 9 achados: 4 aplicados como patch simples (diagrama com nó por validador, aviso de sobrescrita de `message()`, referência ao módulo `core`, colisão `SCOS-009`/`EMAIL_INVALID` explicitada no Javadoc), 4 fora de escopo adiados para `deferred-work.md` (null-handling de `CpfValidator` pertence à Story 4.8; lacuna do gate mecânico de checkstyle pertence às Stories 4.1/4.16; índice de módulos do README raiz, mesma lacuna já registrada pela Story 4.2; drift de ordenação de meta-anotações em `ZipCode.java`, pré-existente), e 1 achado de baixo valor rejeitado (`@Repeatable` em `groups()`). Detalhe completo: `## Review Triage Log` da spec.
- Spec completa: `_bmad-output/initiative-sawcunhaos-foundation/tickets/epic-piso-de-documentacao-obrigatorio-em-todo-o-repositorio/tickets/story-documentar-o-modulo-validation-api-plan.md`.

##### File List

- `SawCunhaOS-Foundation/validation-api/README.md` (seção "Fluxo típico de uso" com diagrama Mermaid)
- `SawCunhaOS-Foundation/validation-api/src/main/java/br/com/sawcunhaos/foundation/validation/api/CPF.java` (Javadoc de atributo)
- `SawCunhaOS-Foundation/validation-api/src/main/java/br/com/sawcunhaos/foundation/validation/api/CNPJ.java` (Javadoc de atributo)
- `SawCunhaOS-Foundation/validation-api/src/main/java/br/com/sawcunhaos/foundation/validation/api/TaxIdentifier.java` (Javadoc de atributo)
- `SawCunhaOS-Foundation/validation-api/src/main/java/br/com/sawcunhaos/foundation/validation/api/ZipCode.java` (Javadoc de atributo)
- `_bmad-output/initiative-sawcunhaos-foundation/deferred-work.md` (4 achados adiados)
- `_bmad-output/initiative-sawcunhaos-foundation/archive-v6/sprint-status.yaml` (status da story)
