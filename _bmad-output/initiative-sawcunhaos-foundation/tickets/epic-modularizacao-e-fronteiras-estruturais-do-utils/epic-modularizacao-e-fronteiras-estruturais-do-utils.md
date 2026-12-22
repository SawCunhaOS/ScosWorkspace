---
type: epic
title: Modularização e Fronteiras Estruturais do `utils`
parent: initiative-sawcunhaos-foundation
covers:
- R18
- R19
- R20
- R21
- R22
- R23
- R24
sources:
- _bmad-output/initiative-sawcunhaos-foundation/prd-SawCunhaOS-Foundation-2026-08-18/prd-SawCunhaOS-Foundation-2026-08-18.md
after: []
risk: low
status: done
---

# Modularização e Fronteiras Estruturais do `utils`

## Description

Consumidores da lib passam a importar apenas os módulos de que precisam (ex.: `core` para `DateUtils`) sem arrastar JPA/Redis/Feign transitivamente; o build recusa automaticamente qualquer violação de fronteira entre módulos.

## Outcome

Consumidores importam só os módulos de que precisam, e o build recusa violação de fronteira.

## Requirements

- R1 (parent R18): Dividir `scos-foundation-utils` nos módulos `core`, `spring`, `web`, `cache`, `jpa`, `validation`, `audit-api`, `jdempotent-api`, `validation-api` e `feign`. `web` mantém `@Cacheable` embutido e aceita dependência formal de `cache`. Value objects (`Cpf`, `Cnpj`, `Email`, `TaxIdentifier`) ficam em `validation` (com `jakarta.persistence-api` provided). Ordem: passo 3 cria `*-api`; passo 4 extrai `core`; passo 6 extrai `spring`, `validation`, `cache`, `jpa`, `web`, `feign`.
- R2 (parent R19): Impor por regra estrutural: `core` não importa `org.springframework`/`jakarta.persistence`/`jakarta.servlet`; `spring` não importa `jakarta.servlet`/`jakarta.persistence`/`spring.data`; módulos `*-api` contêm apenas `@interface`/`enum`; nenhum módulo depende de `web` exceto aplicações; sem ciclos entre módulos; proibida a criação de pacote `utils.utils` ou equivalente.
- R3 (parent R20): Impor as regras do FR19 via testes ArchUnit no perfil `analyze`, promovido para `pluginManagement` do POM pai (100% dos módulos). Cada regra entra no mesmo commit que cria o módulo que ela protege.
- R4 (parent R21): Migrar serialização JSON de Gson para Jackson em toda a base — remover `GsonUtils` e os 3 adapters de `java.time`; migrar `JsonMasker` (módulo `privacy`) e os 4 pontos de uso em `audit` — preservando a política de nulos (`@JsonInclude`) e a característica O(n) do caminho quente do `JsonMasker`.
- R5 (parent R22): Remover dependências mortas (`bouncycastle`, `snakeyaml`, `mapstruct`), substituir `guava` por `commons-lang3`, avaliar substituição de `commons-io` por `java.nio`, e avaliar a necessidade real de `spring-cloud-starter`.
- R6 (parent R23): Congelar, na Fase 0, o inventário de destino módulo-a-módulo das 71 classes atuais — nenhuma classe pode ficar sem destino.
- R7 (parent R24): Emitir log `INFO` na inicialização de cada módulo de implementação (não `*-api`) contando quantas classes anotadas foram encontradas na aplicação consumidora. Cada README de módulo `-api` abre com a frase "este artefato não executa nada; a implementação é `scos-foundation-<x>`".

## Constraints

- NFR1: seguir a tabela de Sequenciamento e Fases do PRD.
- NFR2: build verde a cada commit; extração de módulo em 2 commits, mover separado de ajustar.
- NFR4: nenhuma mudança de comportamento além do declarado ao mover ou renomear.
- Valem as decisões de arquitetura AD-1 a AD-5 e os adicionais ADD-1 a ADD-8 de `archive-v6/epics.md`.
- Caminhos de código são relativos a `SawCunhaOS-Foundation/`; comandos `mvn` rodam de dentro desse diretório.

## Done when

- `utils` saiu do reactor.
- As regras de fronteira rodam em ArchUnit no perfil `analyze`.

## References

- parent — {project-root}/_bmad-output/initiative-sawcunhaos-foundation/initiative-sawcunhaos-foundation.md, section Requirements
- prd — {project-root}/_bmad-output/initiative-sawcunhaos-foundation/prd-SawCunhaOS-Foundation-2026-08-18/prd-SawCunhaOS-Foundation-2026-08-18.md
