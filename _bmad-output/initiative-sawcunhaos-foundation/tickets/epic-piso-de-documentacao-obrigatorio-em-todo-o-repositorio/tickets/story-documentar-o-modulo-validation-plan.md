---
title: 'Story 4.8: Documentar o módulo `validation`'
type: chore
ticket: '8'
created: '2026-10-02'
status: done
route: oneshot
review_loop_iteration: 0
context:
- '{project-root}/_bmad-output/initiative-sawcunhaos-foundation/archive-v6/4-8-documentar-o-módulo-validation.md'
---

<intent-contract>

## Intent

**Problem:** O módulo `validation` (Story 1.9, `done`; a nota "ainda não existe" da story estava desatualizada) tem os 4 value objects e 4 validadores sem Javadoc, sem README e sem diagrama.

**Approach:** Javadoc na API pública (tipo, construtor, setter, `isValid`), comentários inline onde a lógica não é óbvia e `validation/README.md` com diagrama Mermaid. Só documentação: nenhum comportamento, assinatura ou nome (inclusive `setTaxIdentifier` em `Cpf`/`Cnpj`) é alterado.

## Boundaries & Constraints

**Always:** documentar o contrato real (não imutável, só dígitos sem pontuação, `null` fora de `ScosException`, `null` rejeitado pelos validadores).
**Never:** alterar código, `validation-api` ou o índice do README raiz.

</intent-contract>

## Code Map

- `validation/src/main/java/.../valueobjects/` -- `Cpf`, `Cnpj`, `Email`, `TaxIdentifier` (`@Embeddable`)
- `validation/src/main/java/.../taxidentifier/constraint/`, `.../zipcode/constraint/` -- 4 `ConstraintValidator`s
- `validation/src/main/resources/META-INF/validation.xml` -- liga anotação a validador
- `validation-api/README.md`, `spring/README.md` -- modelo de estilo

## Tasks & Acceptance

**Execution:**
- `valueobjects/*.java`, `*Validator.java` -- Javadoc + comentários inline
- `validation/README.md` -- novo, com diagrama Mermaid

**Acceptance Criteria:**
- Given o módulo `validation`, when a documentação é adicionada, then toda API pública tem Javadoc, decisões não óbvias têm comentário inline e o README traz diagrama Mermaid.

## Review Triage Log

Revisão adversarial feita inline (sem subagentes), 5 achados:
1. Javadoc dos validadores usava `@param value` com nome errado (checkstyle `JavadocMethod`) -- `patch`, corrigido.
2. Comentário do `ZipCodeValidator` dizia que `$` casa o valor inteiro; em Java também casa antes de `\n` final -- `patch`, comentário corrigido; o comportamento (aceita `"01001000\n"`) -- `defer`.
3. `Cpf`/`Cnpj.setTaxIdentifier` (nome copiado) -- `defer`.
4. `null` em `CpfValidator`/`CnpjValidator`/`TaxIdentifierValidator` lança exceção em vez de ser tratado (convenção Bean Validation); `ZipCode` rejeita `null` -- documentado, correção `defer`.
5. Seção do README raiz sem `validation` -- `defer` (já registrado em 4.2/4.5).

## Verification

- `mvn -pl validation -am test` -- verde
- checkstyle do perfil `analyze` -- sem violações de Javadoc

## Critérios originais (epics.md, v6)

**Requisitos:** NFR7

Como consumidor usando value objects brasileiros,
Eu quero Javadoc, README e diagrama de fluxo,
Para entender o contrato de `Cpf`/`Cnpj`/`Email`/`TaxIdentifier`.

**Acceptance Criteria:**

**Given** o módulo `validation` (Epic 1, Story 1.9)
**When** a documentação é adicionada
**Then** toda API pública tem Javadoc, decisões não-óbvias têm comentário inline, e o README traz diagrama Mermaid do fluxo típico de uso

## Prior builds

Registro v6 anterior: `_bmad-output/initiative-sawcunhaos-foundation/archive-v6/4-8-documentar-o-módulo-validation.md`.

### Story 4.8: Documentar o módulo `validation`

Status registrado no arquivo v6: done

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

#### Story

Como consumidor usando value objects brasileiros,
Eu quero Javadoc, README e diagrama de fluxo,
Para entender o contrato de `Cpf`/`Cnpj`/`Email`/`TaxIdentifier`.

#### Acceptance Criteria

1. **Given** o módulo `validation` (Epic 1, Story 1.9), **When** a documentação é adicionada, **Then** toda API pública tem Javadoc, decisões não-óbvias têm comentário inline, e o README traz diagrama Mermaid do fluxo típico de uso.

#### Tasks / Subtasks

- [x] Task 1: Confirmar pré-requisito (AC: #1)
  - [x] **Confirmado por leitura direta**: `validation` **ainda não existe** — nasce na Story 1.9, recebendo `Cpf`, `Cnpj`, `Email`, `TaxIdentifier` (hoje em `utils/src/main/java/.../valueobjects/`, confirmado via `find`) e dependendo de `core` + `validation-api`, com `jakarta.persistence-api` como `provided`
- [x] Task 2: Javadoc em toda API pública (AC: #1)
  - [x] Cobrir os 4 value objects: contrato de construção/validação, formato esperado de entrada, o que cada um valida (dígito verificador de CPF/CNPJ, formato de e-mail)
- [x] Task 3: Comentários inline onde a lógica não é óbvia (AC: #1)
  - [x] Comentar algoritmo de validação de dígito verificador de CPF/CNPJ se a lógica não for autoexplicativa pelo nome dos métodos
- [x] Task 4: README com diagrama Mermaid (AC: #1)
  - [x] Criar `validation/README.md` explicando a relação com `validation-api` (as anotações `@Cpf`/`@Cnpj` ficam em `validation-api`; os value objects que implementam a validação ficam aqui) e com `jakarta.persistence-api` como `provided` (não força JPA completo em quem só quer validar um documento)
  - [x] Diagrama Mermaid: aplicação usa `Cpf.of(valor)` (ou equivalente) → validação de dígito verificador → objeto imutável válido ou exceção

#### Dev Notes

- Esta story só pode rodar depois da Story 1.9 (extração do módulo).
- Não confundir com `validation-api` (Story 4.5) — este módulo tem a implementação (value objects), o outro só as anotações Bean Validation.

##### Project Structure Notes

- Arquivo novo: `validation/README.md`.
- Javadoc adicionado aos value objects de `validation`.

##### References

- [Source: _bmad-output/initiative-sawcunhaos-foundation/tickets/epic-modularizacao-e-fronteiras-estruturais-do-utils/tickets/story-extrair-o-modulo-validation-plan.md]
- [Source: _bmad-output/initiative-sawcunhaos-foundation/archive-v6/4-5-documentar-o-módulo-validation-api.md] (módulo `-api` relacionado, não confundir)
- [Source: _bmad-output/initiative-sawcunhaos-foundation/archive-v6/epics.md#story-48-documentar-o-módulo-validation]

#### Dev Agent Record

##### Agent Model Used

Claude Sonnet 5.5

##### Debug Log References

##### Completion Notes List

- Pré-requisito: o módulo `validation` já existe (Story 1.9, `done`) com os 4 value objects e os 4 `ConstraintValidator`s; a nota "ainda não existe" da story estava desatualizada.
- Javadoc de tipo + construtor + setter + construtor JPA nos 4 value objects e `isValid` nos 4 validadores; comentários inline nas decisões não óbvias (ordem CNPJ→CPF, `type` só em sucesso, regex de e-mail + checagens explícitas, `$` do Java no CEP).
- Contrato real documentado (difere do texto da story): value objects **não** são imutáveis (há setter), só aceitam dígitos sem pontuação e `null` quebra `@NonNull` com exceção que não é `ScosException`.
- `validation/README.md` criado (relação com `validation-api`, `jakarta.persistence-api` `provided`, diagrama Mermaid, tabela de códigos `SCOS-006..009`).
- `mvn -pl validation -am test` verde; checkstyle do perfil `analyze` sem violações de Javadoc. Spec: `spec-4-8-documentar-o-módulo-validation.md`.

##### File List
- `SawCunhaOS-Foundation/validation/README.md` (novo)
- `SawCunhaOS-Foundation/validation/src/main/java/.../valueobjects/{Cpf,Cnpj,Email,TaxIdentifier}.java` (Javadoc/comentários)
- `SawCunhaOS-Foundation/validation/src/main/java/.../taxidentifier/constraint/{CpfValidator,CnpjValidator,TaxIdentifierValidator}.java` e `.../zipcode/constraint/ZipCodeValidator.java` (Javadoc/comentários)
