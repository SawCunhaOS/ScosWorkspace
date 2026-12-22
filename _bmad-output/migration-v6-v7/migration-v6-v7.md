---
type: migration
title: "Migração do BMAD v6.12 para v7.2.1"
status: done
created: 2026-12-22
---

# Migração do BMAD v6.12 para v7.2.1

## Decisões

- Autorizada em conversa em 2026-12-22 ("Pode migrar, aceito o impacto"). O plano não foi aprovado item a item.
- `planning-artifacts/` virou `initiative-scos-map-query/`; `SawCunhaOS-Foundation/` virou `initiative-sawcunhaos-foundation/`.
- Topologia `polyrepo`. O `_bmad-output/` continua neste repositório, sem git próprio.
- Iniciativa ativa: a Foundation, porque é a que tem stories abertas. Fica em `_bmad/custom/config.toml` para valer em qualquer clone.
- `SPEC.md` da Foundation manteve o nome, porque `spec-<slug>/spec-<slug>.md` é lido como formato de pré-lançamento.
- Onde o `sprint-status.yaml` e o arquivo da story divergem, vale o `sprint-status.yaml`.
- Os textos de Outcome e Done when dos epics foram resumidos do PRD e do `epics.md`. Revise se for reabrir um epic.
- `sprint-change-proposal-2026-09-11.md` cita caminhos antigos de propósito e não foi reescrito.
- O estado anterior está no commit `3c273f0` da `develop`. O backup em pasta ficou só na máquina que rodou a migração.

## Status divergente na v6

O `sprint-status.yaml` diz `review` e o arquivo diz `done`. Ficaram como `in-review`.

- 3.1 Corrigir a inicialização do `RedisConnectionFactory`
- 3.2 Migrar hashing de MD5 para SHA-256
- 3.3 Resolver campos anotados em toda a hierarquia de classes
- 3.4 Registrar `IdempotentAspect` sem duplicidade e sem `ThreadLocal`
- 3.5 Tornar a aquisição do lock atômica (`tryAcquire`/`Lease`)
- 3.6 Detectar colisão de payload sob a mesma chave
- 3.7 Garantir fail-open com circuit breaker quando o Redis está indisponível
- 3.9 Posicionar o aspecto de idempotência fora do escopo transacional
- 3.10 Tornar o namespace de prefixo de chave configurável
- 3.11 Expor métricas de idempotência
- 3.12 Introduzir `IdempotencyKeyResolver` com composição de chave declarativa
- 3.13 Suportar header `Idempotency-Key` como fonte de chave
- 3.14 Migrar configuração para `@ConfigurationProperties`
- 3.16 Adicionar allowlist de tipos no `PolymorphicRedisSerializer`
- 3.20 Corrigir herança do `@JdempotentId` e ampliar cobertura de anotações

## Stories sem registro completo

- Sem arquivo de construção (scos-map-query): 4.1, 4.2, 4.3 e 4.4. O plano mínimo traz o status e os critérios originais.
- Fora do `epics.md` (Foundation): 3.18, 3.19 e 3.20. A entrada foi escrita a partir do arquivo da story.
- Sem commit de base registrado: initiative-scos-map-query 1.2, initiative-scos-map-query 1.3, initiative-scos-map-query 1.4, initiative-scos-map-query 1.5, initiative-scos-map-query 1.6, initiative-scos-map-query 1.7, initiative-scos-map-query 1.8, initiative-sawcunhaos-foundation 3.20, initiative-sawcunhaos-foundation 4.1, initiative-sawcunhaos-foundation 4.2, initiative-sawcunhaos-foundation 4.3, initiative-sawcunhaos-foundation 4.4, initiative-sawcunhaos-foundation 4.5, initiative-sawcunhaos-foundation 4.6, initiative-sawcunhaos-foundation 4.7, initiative-sawcunhaos-foundation 4.8.

## Verificação

- 147 de 147 arquivos da v6 têm destino.
- `tickets.py status` lê 18 stories no scos-map-query e 61 na Foundation, sem problemas.
- `tickets.py trace` não aponta requisito sem story.
- O BMAD é encontrado a partir de pastas git com os nomes dos três repositórios (teste com repositórios vazios).
