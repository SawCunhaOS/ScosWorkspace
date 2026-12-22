---
type: epic
title: Confiabilidade de Idempotência sob Concorrência e Falha do Redis
parent: initiative-sawcunhaos-foundation
covers:
- R1
- R2
- R3
- R4
- R5
- R6
- R7
- R8
- R25
- R26
- R27
- R28
- R29
- R30
- R31
- R32
- R33
- R35
- R37
sources:
- _bmad-output/initiative-sawcunhaos-foundation/prd-SawCunhaOS-Foundation-2026-08-18/prd-SawCunhaOS-Foundation-2026-08-18.md
after:
- epic-modularizacao-e-fronteiras-estruturais-do-utils
risk: low
status: in-progress
---

# Confiabilidade de Idempotência sob Concorrência e Falha do Redis

## Description

Chamadas concorrentes com a mesma chave nunca duplicam efeito de negócio (lock atômico, 409 em concorrência, 422 em colisão de payload); indisponibilidade do Redis nunca bloqueia o negócio (fail-open + circuit breaker), com a constraint `UNIQUE` do banco como garantia real.

## Outcome

Chamadas concorrentes com a mesma chave não duplicam efeito, e queda do Redis não bloqueia o negócio.

## Requirements

- R1 (parent R1): Detectar colisão de chave entre fontes independentes com payloads diferentes (mesma chave, hash de payload distinto) e responder `422 PAYLOAD_MISMATCH` em vez de compartilhar a resposta cacheada.
- R2 (parent R2): Tornar a aquisição do lock de idempotência atômica via novo contrato `tryAcquire(key, payloadHash, ttl) → Lease`, substituindo o fluxo não-atômico `contains → store → setResponse`. Chamada concorrente com a mesma chave responde `409 IN_PROGRESS`. TTL do lease configurável por método; métrica `idempotency.in_progress` monitorada para detectar lease expirando antes do método terminar.
- R3 (parent R3): Suportar header `Idempotency-Key` como fonte de chave via `@JdempotentResource(keySource=HEADER_THEN_FIELDS, headerName="Idempotency-Key", onMismatch=CONFLICT)`, com precedência header → campos anotados → hash. Não reutilizar `X-Request-ID`. O resolver de chave deve devolver `null` de forma limpa (nunca lançar exceção) quando não há contexto web disponível (ex.: mensageria).
- R4 (parent R4): Garantir fail-open quando o Redis está indisponível (nunca `FAIL_CLOSED`), com circuit breaker (Resilience4j, `optional=true`) detectando lentidão via `slow-call-duration-threshold`, respeitando `spring.data.redis.timeout`.
- R5 (parent R5): Migrar hashing de MD5 para SHA-256 (via enum `CryptographyAlgorithm`) e a formatação hex de `Integer.toHexString` para `HexFormat.of().formatHex()`.
- R6 (parent R6): Resolver campos anotados para composição de chave percorrendo toda a hierarquia de classes (não apenas `getDeclaredFields()`).
- R7 (parent R7): Expor métricas de idempotência via interface própria `IdempotencyMetrics` (no-op por padrão, Micrometer condicional), incluindo `idempotency.acquired`, `.hit`, `.in_progress`, `.mismatch`, `.backend_error`, `.degraded` (gauge 0/1) e `.degraded.transitions` (counter).
- R8 (parent R8): Introduzir `IdempotencyKeyResolver` e `@JdempotentProperty` como seletor explícito de campos, com serialização canônica (`TreeMap`) na composição de chave; `@JdempotentId` deixa de compor a chave.
- R9 (parent R25): Corrigir a inicialização com `RedisConnectionFactory` do Spring Boot em vez de montar `RedisSentinelConfiguration` própria e hardcoded (hoje causa NPE em Redis standalone/cluster).
- R10 (parent R26): Tornar a política de falha por exceção de negócio declarável por método — `RELEASE` (default, remove a chave) ou `KEEP_FAILED` (grava o erro como resultado).
- R11 (parent R27): Posicionar o `@Order` do aspecto de idempotência fora do escopo do `@Transactional`, para que um rollback de transação não deixe a chave órfã no Redis.
- R12 (parent R28): Tornar obrigatório e configurável via propriedade Spring o namespace de prefixo de chave (hoje lido de `System.getenv(APP_NAME)`, silenciosamente vazio quando ausente).
- R13 (parent R29): Registrar `IdempotentAspect` com `@ConditionalOnMissingBean` e remover o uso de `ThreadLocal` para `MessageDigest`.
- R14 (parent R30): Migrar a configuração de `@Value` para `@ConfigurationProperties`, remover propriedades mortas, e corrigir o `EnvironmentPostProcessor` (hoje declarado incorretamente em `AutoConfiguration.imports`).
- R15 (parent R31): Respeitar o TTL configurado em todos os construtores do `InMemoryIdempotentRepository` (hoje ignorado em 4 dos 7) e corrigir `equals`/`hashCode` do `IdempotentRequestWrapper` (hoje não-reflexivo e não-simétrico).
- R16 (parent R32): Adicionar allowlist de tipos permitidos no `PolymorphicRedisSerializer` antes do `Class.forName` sobre valor vindo do Redis (achado de segurança).
- R17 (parent R33): Substituir construtores telescópicos por builder no módulo `jdempotent`; documentar no README o princípio "cache é fast-path, não garantia" e a obrigatoriedade da constraint `UNIQUE` no banco.
- R18 (parent R35): (cobertura de teste): `jacoco:check` com mínimo de 80% nas áreas tocadas pela Fase 0 do F1 (testes de concorrência, colisão de hex, duplo `IdempotentAspect`, indisponibilidade de Redis via Testcontainers).
- R19 (parent R37): (garantia de dados sob fail-open): todo método com chave de idempotência natural deve ter constraint `UNIQUE` no banco antes de habilitar o `jdempotent` — pré-requisito, não recomendação.

## Constraints

- NFR1: seguir a tabela de Sequenciamento e Fases do PRD.
- NFR2: build verde a cada commit; extração de módulo em 2 commits, mover separado de ajustar.
- NFR4: nenhuma mudança de comportamento além do declarado ao mover ou renomear.
- Valem as decisões de arquitetura AD-1 a AD-5 e os adicionais ADD-1 a ADD-8 de `archive-v6/epics.md`.
- Caminhos de código são relativos a `SawCunhaOS-Foundation/`; comandos `mvn` rodam de dentro desse diretório.

## Done when

- Concorrência responde 409 e colisão de payload responde 422.
- Com o Redis fora, a chamada segue (fail-open).

## References

- parent — {project-root}/_bmad-output/initiative-sawcunhaos-foundation/initiative-sawcunhaos-foundation.md, section Requirements
- prd — {project-root}/_bmad-output/initiative-sawcunhaos-foundation/prd-SawCunhaOS-Foundation-2026-08-18/prd-SawCunhaOS-Foundation-2026-08-18.md

## Notes

- Waits on epic-modularizacao-e-fronteiras-estruturais-do-utils because: o módulo `jdempotent-api`.
