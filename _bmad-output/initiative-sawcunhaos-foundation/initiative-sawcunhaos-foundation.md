---
type: initiative
title: SawCunhaOS-Foundation 1.2.0
sources:
- _bmad-output/initiative-sawcunhaos-foundation/prd-SawCunhaOS-Foundation-2026-08-18/prd-SawCunhaOS-Foundation-2026-08-18.md
companions:
- _bmad-output/initiative-sawcunhaos-foundation/prd-SawCunhaOS-Foundation-2026-08-18/addendum.md
- _bmad-output/initiative-sawcunhaos-foundation/architecture-SawCunhaOS-Foundation-2026-08-19/architecture-SawCunhaOS-Foundation-2026-08-19.md
- _bmad-output/initiative-sawcunhaos-foundation/architecture-SawCunhaOS-Foundation-2026-08-29/architecture-SawCunhaOS-Foundation-2026-08-29.md
- _bmad-output/initiative-sawcunhaos-foundation/architecture-SawCunhaOS-Foundation-2026-08-19/GUIA-DE-IMPLEMENTACAO.md
- _bmad-output/initiative-sawcunhaos-foundation/spec-SawCunhaOS-Foundation/SPEC.md
status: in-progress
risk: low
---

# SawCunhaOS-Foundation 1.2.0

## Description

A release 1.2.0 corrige defeitos reais de tratamento de erro e de idempotência, e sana a dívida estrutural do módulo `utils` enquanto a biblioteca ainda é SNAPSHOT e tem poucos consumidores.

## Outcome

Consumidores da Foundation recebem o status HTTP correto, não duplicam processamento em operação normal e importam só os módulos de que precisam.

## Requirements

- R1 (FR1): Detectar colisão de chave entre fontes independentes com payloads diferentes (mesma chave, hash de payload distinto) e responder `422 PAYLOAD_MISMATCH` em vez de compartilhar a resposta cacheada.
- R2 (FR2): Tornar a aquisição do lock de idempotência atômica via novo contrato `tryAcquire(key, payloadHash, ttl) → Lease`, substituindo o fluxo não-atômico `contains → store → setResponse`. Chamada concorrente com a mesma chave responde `409 IN_PROGRESS`. TTL do lease configurável por método; métrica `idempotency.in_progress` monitorada para detectar lease expirando antes do método terminar.
- R3 (FR3): Suportar header `Idempotency-Key` como fonte de chave via `@JdempotentResource(keySource=HEADER_THEN_FIELDS, headerName="Idempotency-Key", onMismatch=CONFLICT)`, com precedência header → campos anotados → hash. Não reutilizar `X-Request-ID`. O resolver de chave deve devolver `null` de forma limpa (nunca lançar exceção) quando não há contexto web disponível (ex.: mensageria).
- R4 (FR4): Garantir fail-open quando o Redis está indisponível (nunca `FAIL_CLOSED`), com circuit breaker (Resilience4j, `optional=true`) detectando lentidão via `slow-call-duration-threshold`, respeitando `spring.data.redis.timeout`.
- R5 (FR5): Migrar hashing de MD5 para SHA-256 (via enum `CryptographyAlgorithm`) e a formatação hex de `Integer.toHexString` para `HexFormat.of().formatHex()`.
- R6 (FR6): Resolver campos anotados para composição de chave percorrendo toda a hierarquia de classes (não apenas `getDeclaredFields()`).
- R7 (FR7): Expor métricas de idempotência via interface própria `IdempotencyMetrics` (no-op por padrão, Micrometer condicional), incluindo `idempotency.acquired`, `.hit`, `.in_progress`, `.mismatch`, `.backend_error`, `.degraded` (gauge 0/1) e `.degraded.transitions` (counter).
- R8 (FR8): Introduzir `IdempotencyKeyResolver` e `@JdempotentProperty` como seletor explícito de campos, com serialização canônica (`TreeMap`) na composição de chave; `@JdempotentId` deixa de compor a chave.
- R9 (FR9): Corrigir o handler de acesso negado para capturar `org.springframework.security.access.AccessDeniedException` (não `java.nio.file.AccessDeniedException`), restaurando o `403`. Manter os dois handlers lado a lado (o de `AuthorizationDeniedException` e o corrigido).
- R10 (FR10): Corrigir o handler de validação para não lançar `IndexOutOfBoundsException` quando a violação ocorre em parâmetro simples em vez de bean — iterar sobre `getBeanResults()` e `getValueResults()`.
- R11 (FR11): Extinguir `scos-foundation-exception`, dividindo em contrato de domínio no `core` (`ScosException`, `ExceptionCode`, `ScosExceptionCode`, `LocaleService`, `ScosNoContentException`, `ScosNoRollbackException`, `ScosSecurityException`, `MethodNotImplementedException`) e tradução HTTP em `scos-foundation-web` (`ExceptionsHandler`, `ScosProblemDetails`, `ScosFieldError`, `ExceptionUtils`). Repontar `audit` para consumir `ScosException` do `core`.
- R12 (FR12): Registrar `ExceptionsHandler` via `AutoConfiguration.imports`, com `@ConditionalOnProperty(scos.web.error-handler.enabled, matchIfMissing=true)` e `@Order(Ordered.LOWEST_PRECEDENCE)`.
- R13 (FR13): Sobrescrever `handleExceptionInternal` para unificar o formato de erro em todos os casos, incluindo 404 / rota inexistente.
- R14 (FR14): Substituir o parsing por regex em `resolveTitle` por navegação de causa (`InvalidFormatException`/`MismatchedInputException.getPath()`), compatível com Jackson 3.
- R15 (FR15): Retornar `501` para `MethodNotImplementedException` (hoje `500` genérico).
- R16 (FR16): Padronizar log por faixa de status — `4xx` em `WARN` sem stack trace, `5xx` em `ERROR` com stack trace, `ScosNoContentException` (204) em `DEBUG` — e padronizar uso de `@Slf4j` (remover Log4j2 direto).
- R17 (FR17): Consolidar a constante `MDC_REQUEST_ID`, hoje duplicada entre `ScosProblemDetails` e `LoggingInitialFilter`, no módulo `core`.
- R18 (FR18): Dividir `scos-foundation-utils` nos módulos `core`, `spring`, `web`, `cache`, `jpa`, `validation`, `audit-api`, `jdempotent-api`, `validation-api` e `feign`. `web` mantém `@Cacheable` embutido e aceita dependência formal de `cache`. Value objects (`Cpf`, `Cnpj`, `Email`, `TaxIdentifier`) ficam em `validation` (com `jakarta.persistence-api` provided). Ordem: passo 3 cria `*-api`; passo 4 extrai `core`; passo 6 extrai `spring`, `validation`, `cache`, `jpa`, `web`, `feign`.
- R19 (FR19): Impor por regra estrutural: `core` não importa `org.springframework`/`jakarta.persistence`/`jakarta.servlet`; `spring` não importa `jakarta.servlet`/`jakarta.persistence`/`spring.data`; módulos `*-api` contêm apenas `@interface`/`enum`; nenhum módulo depende de `web` exceto aplicações; sem ciclos entre módulos; proibida a criação de pacote `utils.utils` ou equivalente.
- R20 (FR20): Impor as regras do FR19 via testes ArchUnit no perfil `analyze`, promovido para `pluginManagement` do POM pai (100% dos módulos). Cada regra entra no mesmo commit que cria o módulo que ela protege.
- R21 (FR21): Migrar serialização JSON de Gson para Jackson em toda a base — remover `GsonUtils` e os 3 adapters de `java.time`; migrar `JsonMasker` (módulo `privacy`) e os 4 pontos de uso em `audit` — preservando a política de nulos (`@JsonInclude`) e a característica O(n) do caminho quente do `JsonMasker`.
- R22 (FR22): Remover dependências mortas (`bouncycastle`, `snakeyaml`, `mapstruct`), substituir `guava` por `commons-lang3`, avaliar substituição de `commons-io` por `java.nio`, e avaliar a necessidade real de `spring-cloud-starter`.
- R23 (FR23): Congelar, na Fase 0, o inventário de destino módulo-a-módulo das 71 classes atuais — nenhuma classe pode ficar sem destino.
- R24 (FR24): Emitir log `INFO` na inicialização de cada módulo de implementação (não `*-api`) contando quantas classes anotadas foram encontradas na aplicação consumidora. Cada README de módulo `-api` abre com a frase "este artefato não executa nada; a implementação é `scos-foundation-<x>`".
- R25 (FR25): Corrigir a inicialização com `RedisConnectionFactory` do Spring Boot em vez de montar `RedisSentinelConfiguration` própria e hardcoded (hoje causa NPE em Redis standalone/cluster).
- R26 (FR26): Tornar a política de falha por exceção de negócio declarável por método — `RELEASE` (default, remove a chave) ou `KEEP_FAILED` (grava o erro como resultado).
- R27 (FR27): Posicionar o `@Order` do aspecto de idempotência fora do escopo do `@Transactional`, para que um rollback de transação não deixe a chave órfã no Redis.
- R28 (FR28): Tornar obrigatório e configurável via propriedade Spring o namespace de prefixo de chave (hoje lido de `System.getenv(APP_NAME)`, silenciosamente vazio quando ausente).
- R29 (FR29): Registrar `IdempotentAspect` com `@ConditionalOnMissingBean` e remover o uso de `ThreadLocal` para `MessageDigest`.
- R30 (FR30): Migrar a configuração de `@Value` para `@ConfigurationProperties`, remover propriedades mortas, e corrigir o `EnvironmentPostProcessor` (hoje declarado incorretamente em `AutoConfiguration.imports`).
- R31 (FR31): Respeitar o TTL configurado em todos os construtores do `InMemoryIdempotentRepository` (hoje ignorado em 4 dos 7) e corrigir `equals`/`hashCode` do `IdempotentRequestWrapper` (hoje não-reflexivo e não-simétrico).
- R32 (FR32): Adicionar allowlist de tipos permitidos no `PolymorphicRedisSerializer` antes do `Class.forName` sobre valor vindo do Redis (achado de segurança).
- R33 (FR33): Substituir construtores telescópicos por builder no módulo `jdempotent`; documentar no README o princípio "cache é fast-path, não garantia" e a obrigatoriedade da constraint `UNIQUE` no banco.
- R34 (FR34): Corrigir `resolveTitle`, que hoje usa `try/catch` como controle de fluxo para testar existência de chave no bundle de mensagens — `LocaleService` ganha `getMessageOrDefault(code, default)`, com default vindo de `ExceptionCode.getTitle()`.
- R35 (NFR3): (cobertura de teste): `jacoco:check` com mínimo de 80% nas áreas tocadas pela Fase 0 do F1 (testes de concorrência, colisão de hex, duplo `IdempotentAspect`, indisponibilidade de Redis via Testcontainers).
- R36 (NFR5): (TDD no F2): cada correção de bug do F2 (FR9, FR10, FR34, contrato 404 do FR13) exige um teste que reproduza o bug e falhe antes do fix.
- R37 (NFR6): (garantia de dados sob fail-open): todo método com chave de idempotência natural deve ter constraint `UNIQUE` no banco antes de habilitar o `jdempotent` — pré-requisito, não recomendação.
- R38 (NFR7): (piso de documentação, repo inteiro): todo módulo — novo ou existente, incluindo `audit` e `privacy` — exige Javadoc em API pública (Checkstyle, promovido a `pluginManagement`), comentário inline onde a lógica não é óbvia, diagrama de fluxo Mermaid inline no README, e README obrigatório por módulo. Bloqueia o release da 1.2.0.

## Constraints

- NFR1: seguir a tabela de Sequenciamento e Fases do PRD.
- NFR2: build verde a cada commit; extração de módulo em 2 commits, mover separado de ajustar.
- NFR4: nenhuma mudança de comportamento além do declarado ao mover ou renomear.
- Valem as decisões de arquitetura AD-1 a AD-5 e os adicionais ADD-1 a ADD-8 de `archive-v6/epics.md`.
- Caminhos de código são relativos a `SawCunhaOS-Foundation/`; comandos `mvn` rodam de dentro desse diretório.

## Done when

- Zero erro de autorização mal classificado (403 relatado como 500).
- Zero duplicidade de idempotência em operação normal, com Redis disponível.
- Menos dependências transitivas para quem usa só utilitários simples.
- Regras ArchUnit validam as fronteiras de cada módulo novo.

## Boundaries

- Non-goal: redesenhar `exception` e `jdempotent`; o plano é mover e corrigir.
- Non-goal: guia de migração formal; o CHANGELOG é a única comunicação.

## References

- prd — {project-root}/_bmad-output/initiative-sawcunhaos-foundation/prd-SawCunhaOS-Foundation-2026-08-18/prd-SawCunhaOS-Foundation-2026-08-18.md
- companion — {project-root}/_bmad-output/initiative-sawcunhaos-foundation/prd-SawCunhaOS-Foundation-2026-08-18/addendum.md
- companion — {project-root}/_bmad-output/initiative-sawcunhaos-foundation/architecture-SawCunhaOS-Foundation-2026-08-19/architecture-SawCunhaOS-Foundation-2026-08-19.md
- companion — {project-root}/_bmad-output/initiative-sawcunhaos-foundation/architecture-SawCunhaOS-Foundation-2026-08-29/architecture-SawCunhaOS-Foundation-2026-08-29.md
- companion — {project-root}/_bmad-output/initiative-sawcunhaos-foundation/architecture-SawCunhaOS-Foundation-2026-08-19/GUIA-DE-IMPLEMENTACAO.md
- companion — {project-root}/_bmad-output/initiative-sawcunhaos-foundation/spec-SawCunhaOS-Foundation/SPEC.md

## Notes

- Action item: Revisar se spring-security-core/spring-boot-starter-validation em web/pom.xml devem virar optional ou dependencias mais leves (jakarta.validation-api direto), reconciliando com o comentario only runtime dependencies allowed do proprio arquivo (responsável: dev; epic 2; in-progress)
- Links `](../../<módulo>/...)` de stories anteriores a 2026-09-09 usam o layout antigo e já não resolviam na v6; leia como `SawCunhaOS-Foundation/<módulo>/...`.
