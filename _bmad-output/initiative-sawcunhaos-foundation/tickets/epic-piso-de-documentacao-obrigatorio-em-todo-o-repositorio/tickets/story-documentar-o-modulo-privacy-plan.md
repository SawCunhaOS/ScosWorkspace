---
title: 'Story 4.15: Documentar o módulo `privacy`'
type: chore
ticket: '15'
created: '2026-10-02'
status: done
baseline_revision: 228ab40282886e41da030e5ccbbd4d292c05a4f4
route: oneshot
review_loop_iteration: 0
context:
- '{project-root}/_bmad-output/initiative-sawcunhaos-foundation/archive-v6/4-15-documentar-o-módulo-privacy.md'
---

<intent-contract>

## Intent

**Problem:** A story assumia que `privacy` não tinha o perfil `analyze` e que o README carregava "seu próprio Gson"; o README não tinha diagrama e o Checkstyle acusava 24 avisos `SummaryJavadoc` (Javadoc sem resumo).

**Approach:** Diagrama Mermaid `flowchart` no README, correção das afirmações de dependência, e resumos Javadoc em português nas lacunas. Só documentação: nenhum comportamento, assinatura ou `pom.xml` é alterado.

## Boundaries & Constraints

**Always:** documentar o contrato real lido do código; preservar o conteúdo textual do README; registrar divergências story/código.
**Never:** alterar código, assinaturas, `pom.xml` ou testes; ativar `failOnViolation` (Story 4.16).

</intent-contract>

## Code Map

- `privacy/README.md` -- seção "Why a dedicated module": Gson -> Jackson, dependentes reais; novo flowchart Mermaid
- `privacy/src/main/java/.../{DataMaskingService,config/PrivacyConfig,core/MaskingEngine,crypto/*,logback/ScosMaskingConverterSupport,specification/DataMaskingValues,spring/*}` -- resumo Javadoc nos blocos só com `@return`/`@param`
- `pom.xml` (raiz, linha ~356) -- o perfil `analyze` (Jacoco 0.80, Checkstyle) já é herdado por todos os módulos

## Tasks & Acceptance

**Execution:**
- `privacy/README.md` -- Mermaid + correções -- feito
- Javadoc `privacy` -- 24 `SummaryJavadoc` (e os 11 `SingleLineJavadoc`/11 `RequireEmptyLine...` correlatos) -> 0 -- feito
- `privacy/pom.xml` -- sem alteração: ver divergências

**Acceptance Criteria:**
- Given o módulo `privacy`, when `mvn -Panalyze verify` roda, then o Checkstyle cobre `privacy` e o README tem o diagrama do fluxo de uso.

## Review Triage Log

Revisão adversarial inline (subagentes não usados nesta execução), contra o código:
1. Divergência da story: `privacy/pom.xml` "sem profile analyze" é falso; o perfil está no `pom.xml` raiz e é herdado por todos os módulos (audit/jdempotent/etc. também não o declaram localmente). Nada a copiar; `-Panalyze verify` em `privacy` roda (Jacoco check passa, BUILD SUCCESS).
2. README dizia "carries its own Gson": falso desde a Story 1.3 (usa `jackson-databind`, só `JsonNode`). Corrigido.
3. README dizia "`utils` e `audit` dependem de `privacy`" e que os filtros de log ficam em `utils`: falso. Dependentes diretos: `web`, `audit`, `jdempotent`, `archtest`; os filtros (`LoggingInitialFilter`/`LoggingFinalFilter`) estão em `web`. Corrigido.
4. Diagrama conferido contra o código: headers só no `LoggingInitialFilter`; body em Initial e Final; cifra em `ScosAuditServiceBean`.
5. Os ~1850 avisos restantes do Checkstyle (Indentation Google 2 espaços, LineLength 100, import order) são de estilo, pré-existentes e fora do escopo; `failOnViolation` fica para a 4.16 (`defer`, já coberto).

## Auto Run Result

Status: done. `mvn -o -pl privacy test`: 50 testes, 0 falhas. `mvn -Panalyze verify -pl privacy`: BUILD SUCCESS. Checkstyle: avisos Javadoc 0 (SummaryJavadoc 24 -> 0). Sem commit (decisão do humano).

## Critérios originais (epics.md, v6)

**Requisitos:** NFR7

Como consumidor usando sanitização de dados,
Eu quero o perfil `analyze` ligado e um diagrama de fluxo de uso,
Para ter o mesmo piso de qualidade dos demais módulos.

**Acceptance Criteria:**

**Given** o módulo `privacy` (não tocado funcionalmente neste ciclo, README já existente, sem perfil `analyze` hoje)
**When** o perfil `analyze` é ligado e o diagrama Mermaid é adicionado ao README
**Then** o Checkstyle passa a cobrir `privacy` e o README tem o diagrama do fluxo típico de uso

## Prior builds

Registro v6 anterior: `_bmad-output/initiative-sawcunhaos-foundation/archive-v6/4-15-documentar-o-módulo-privacy.md`.

### Story 4.15: Documentar o módulo `privacy`

Status registrado no arquivo v6: done

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

#### Story

Como consumidor usando sanitização de dados,
Eu quero o perfil `analyze` ligado e um diagrama de fluxo de uso,
Para ter o mesmo piso de qualidade dos demais módulos.

#### Acceptance Criteria

1. **Given** o módulo `privacy` (não tocado funcionalmente neste ciclo, README já existente, sem perfil `analyze` hoje), **When** o perfil `analyze` é ligado e o diagrama Mermaid é adicionado ao README, **Then** o Checkstyle passa a cobrir `privacy` e o README tem o diagrama do fluxo típico de uso.

#### Tasks / Subtasks

- [ ] Task 1: Confirmar o estado real antes de mexer (AC: #1)
  - [ ] **Confirmado por leitura direta**: `privacy/pom.xml` **não tem** o profile `analyze` hoje (`grep -n analyze privacy/pom.xml` não retorna nada, diferente de `audit`/`jdempotent`/`utils`/`exception`, que já têm — `privacy` é de fato o 5º módulo do reactor atual sem o profile, confirmando a contagem "4 de 5" citada na Story 1.4 do Epic 1)
  - [ ] **Confirmado por leitura direta**: `privacy/README.md` já existe e é extenso (347 linhas) — cobre regras de masking, estratégias, integração Logback, uso standalone, criptografia at-rest e performance — mas **não tem nenhum diagrama** (nem ASCII, nem Mermaid) hoje; é puramente texto/tabelas/exemplos de código
- [ ] Task 2: Ligar o profile `analyze` em `privacy/pom.xml` (AC: #1)
  - [ ] Copiar a estrutura do profile `analyze` já usada em `audit/pom.xml` (Jacoco com `COVEREDRATIO` mínimo 0.80, Checkstyle com `configLocation` apontando para `etc/devops/checkstyle/checkstyle.xml`) para `privacy/pom.xml`, ajustando os `excludes` do Jacoco para os pacotes específicos de `privacy` (não copiar os excludes de `audit` literalmente — são pacotes de outro módulo)
  - [ ] **Não ativar `failOnViolation` global** — isso é escopo da Story 4.16, não desta; esta story só liga o profile em `privacy`, do mesmo jeito que os outros 4 módulos já têm
  - [ ] Confirmar que `mvn -Panalyze verify` roda em `privacy` sem erro de configuração (mecanismo disponível, não necessariamente bloqueante ainda — mesma cautela da Story 1.4)
- [ ] Task 3: Adicionar diagrama Mermaid do fluxo típico de uso (AC: #1)
  - [ ] Criar um `flowchart` Mermaid cobrindo a tabela "Which rule fires where" já existente no README (linhas 98-110): as 4 superfícies de PII (`headers`, `body`, `log-patterns`, `audit-encrypt-fields`) e onde cada uma é consumida (filtro HTTP de log, conversor Logback `%mask`, cifra de campo do audit trail)
  - [ ] Preservar todo o conteúdo textual já existente — esta story só adiciona o diagrama e liga o profile `analyze`, não reescreve o README

#### Dev Notes

- Junto da Story 4.14, é uma das duas stories deste epic que documenta um módulo já existente e não tocado estruturalmente pelo ciclo 1.2.0 — mudança aditiva (profile + diagrama), não documentação do zero.
- `privacy` está na base do grafo de dependência (`utils`/`audit`/`web` dependem dele, ele não depende de `utils` — carrega seu próprio Gson, confirmado no README linha 15) — isso é relevante para o diagrama: `privacy` não é tocado pela migração Gson→Jackson da Story 1.3 (que é só de `utils`/`audit`/`privacy`... conferir: a Story 1.3 já lista `JsonMasker` de `privacy` como um dos alvos da migração — então, se a Story 1.3 já tiver rodado quando esta story for feita, o README de `privacy` deve refletir Jackson, não mais Gson próprio; ajustar a frase "carrega seu próprio Gson" se já migrado).

##### Project Structure Notes

- Arquivo modificado: `privacy/pom.xml` (profile `analyze` adicionado).
- Arquivo modificado: `privacy/README.md` (diagrama Mermaid adicionado; conteúdo textual existente preservado; frase sobre Gson revisada se a Story 1.3 já tiver migrado o `JsonMasker`).

##### References

- [Source: privacy/pom.xml] (sem profile `analyze` hoje, confirmado)
- [Source: audit/pom.xml#profile-analyze] (modelo a seguir para o profile)
- [Source: privacy/README.md] (README existente, 347 linhas, sem diagrama hoje)
- [Source: _bmad-output/initiative-sawcunhaos-foundation/tickets/epic-modularizacao-e-fronteiras-estruturais-do-utils/tickets/story-promover-o-perfil-analyze-checkstyle-archunit-para-pluginman-plan.md] (contexto "4 de 5 módulos", confirma `privacy` como o 5º)
- [Source: _bmad-output/initiative-sawcunhaos-foundation/tickets/epic-modularizacao-e-fronteiras-estruturais-do-utils/tickets/story-migrar-serializacao-json-de-gson-para-jackson-plan.md] (dependência cruzada condicional sobre o texto do README)
- [Source: _bmad-output/initiative-sawcunhaos-foundation/archive-v6/epics.md#story-415-documentar-o-módulo-privacy]

#### Dev Agent Record

##### Agent Model Used

Claude Sonnet 5.5

##### Debug Log References

##### Completion Notes List

- Divergência: o perfil `analyze` já vem do `pom.xml` raiz (herdado); `privacy/pom.xml` não foi alterado.
- README: Gson -> Jackson, dependentes reais (`web`, `audit`, `jdempotent`, `archtest`; não `utils`) e diagrama Mermaid.
- Javadoc: 24 `SummaryJavadoc` corrigidos em 10 arquivos; testes 50/0 falhas; `-Panalyze verify` OK.
- Spec: `spec-4-15-documentar-o-módulo-privacy.md`.

##### File List

- `SawCunhaOS-Foundation/privacy/README.md`
- `SawCunhaOS-Foundation/privacy/src/main/java/**` (10 arquivos, só Javadoc)
