---
type: epic
title: Classificação e Formato Corretos de Erros HTTP
parent: initiative-sawcunhaos-foundation
covers:
- R9
- R10
- R11
- R12
- R13
- R14
- R15
- R16
- R17
- R34
- R36
sources:
- _bmad-output/initiative-sawcunhaos-foundation/prd-SawCunhaOS-Foundation-2026-08-18/prd-SawCunhaOS-Foundation-2026-08-18.md
after:
- epic-modularizacao-e-fronteiras-estruturais-do-utils
risk: low
status: done
---

# Classificação e Formato Corretos de Erros HTTP

## Description

Consumidores da API recebem sempre o status HTTP correto (403 em negação de autorização, 400 em parâmetro inválido, 501 em não-implementado) em formato único e previsível (RFC 7807), inclusive em casos hoje tratados nativamente pelo Spring.

## Outcome

Consumidores da API recebem sempre o status HTTP correto, em formato único.

## Requirements

- R1 (parent R9): Corrigir o handler de acesso negado para capturar `org.springframework.security.access.AccessDeniedException` (não `java.nio.file.AccessDeniedException`), restaurando o `403`. Manter os dois handlers lado a lado (o de `AuthorizationDeniedException` e o corrigido).
- R2 (parent R10): Corrigir o handler de validação para não lançar `IndexOutOfBoundsException` quando a violação ocorre em parâmetro simples em vez de bean — iterar sobre `getBeanResults()` e `getValueResults()`.
- R3 (parent R11): Extinguir `scos-foundation-exception`, dividindo em contrato de domínio no `core` (`ScosException`, `ExceptionCode`, `ScosExceptionCode`, `LocaleService`, `ScosNoContentException`, `ScosNoRollbackException`, `ScosSecurityException`, `MethodNotImplementedException`) e tradução HTTP em `scos-foundation-web` (`ExceptionsHandler`, `ScosProblemDetails`, `ScosFieldError`, `ExceptionUtils`). Repontar `audit` para consumir `ScosException` do `core`.
- R4 (parent R12): Registrar `ExceptionsHandler` via `AutoConfiguration.imports`, com `@ConditionalOnProperty(scos.web.error-handler.enabled, matchIfMissing=true)` e `@Order(Ordered.LOWEST_PRECEDENCE)`.
- R5 (parent R13): Sobrescrever `handleExceptionInternal` para unificar o formato de erro em todos os casos, incluindo 404 / rota inexistente.
- R6 (parent R14): Substituir o parsing por regex em `resolveTitle` por navegação de causa (`InvalidFormatException`/`MismatchedInputException.getPath()`), compatível com Jackson 3.
- R7 (parent R15): Retornar `501` para `MethodNotImplementedException` (hoje `500` genérico).
- R8 (parent R16): Padronizar log por faixa de status — `4xx` em `WARN` sem stack trace, `5xx` em `ERROR` com stack trace, `ScosNoContentException` (204) em `DEBUG` — e padronizar uso de `@Slf4j` (remover Log4j2 direto).
- R9 (parent R17): Consolidar a constante `MDC_REQUEST_ID`, hoje duplicada entre `ScosProblemDetails` e `LoggingInitialFilter`, no módulo `core`.
- R10 (parent R34): Corrigir `resolveTitle`, que hoje usa `try/catch` como controle de fluxo para testar existência de chave no bundle de mensagens — `LocaleService` ganha `getMessageOrDefault(code, default)`, com default vindo de `ExceptionCode.getTitle()`.
- R11 (parent R36): (TDD no F2): cada correção de bug do F2 (FR9, FR10, FR34, contrato 404 do FR13) exige um teste que reproduza o bug e falhe antes do fix.

## Constraints

- NFR1: seguir a tabela de Sequenciamento e Fases do PRD.
- NFR2: build verde a cada commit; extração de módulo em 2 commits, mover separado de ajustar.
- NFR4: nenhuma mudança de comportamento além do declarado ao mover ou renomear.
- Valem as decisões de arquitetura AD-1 a AD-5 e os adicionais ADD-1 a ADD-8 de `archive-v6/epics.md`.
- Caminhos de código são relativos a `SawCunhaOS-Foundation/`; comandos `mvn` rodam de dentro desse diretório.

## Done when

- 403, 400, 404 e 501 saem com o status e o formato corretos.
- O módulo `exception` foi extinto.

## References

- parent — {project-root}/_bmad-output/initiative-sawcunhaos-foundation/initiative-sawcunhaos-foundation.md, section Requirements
- prd — {project-root}/_bmad-output/initiative-sawcunhaos-foundation/prd-SawCunhaOS-Foundation-2026-08-18/prd-SawCunhaOS-Foundation-2026-08-18.md

## Notes

- Waits on epic-modularizacao-e-fronteiras-estruturais-do-utils because: o módulo `core`, que recebe a hierarquia de exceção.
- Retrospective: epic-classificacao-e-formato-corretos-de-erros-http-retrospective.md
