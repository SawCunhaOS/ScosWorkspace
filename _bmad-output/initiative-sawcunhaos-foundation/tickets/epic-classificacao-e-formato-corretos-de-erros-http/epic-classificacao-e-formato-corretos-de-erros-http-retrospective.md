---
epic: 2
date: 2026-08-29
verdict: accepted-with-open-items
criteria: declared
headless: false
---

# Retrospectiva — Épico 2: Classificação e Formato Corretos de Erros HTTP

## Epic summary

- **Épico:** 2 — Classificação e Formato Corretos de Erros HTTP (`_bmad-output/initiative-sawcunhaos-foundation/archive-v6/epics.md:419-570`)
- **Objetivo declarado:** consumidores da API recebem sempre o status HTTP correto (403/400/501) em formato único e previsível (RFC 7807), inclusive em casos hoje tratados nativamente pelo Spring.
- **Diff range:** `c3db7f1^..86a74d4` (13 commits, Stories 2.1–2.10). Extremo esquerdo é o pai do primeiro commit de implementação (`c3db7f1`, Story 2.1); extremo direito é o commit de fechamento da Story 2.10 (`86a74d4`).
- **Divergência de tracking encontrada e resolvida com o usuário:** `sprint-status.yaml` listava as histórias 2-1 a 2-9 como `review` (não `done`), enquanto o frontmatter de cada arquivo de história e os commits (`d88911c`, `8984126`, etc.) confirmam `Status: done` para todas as 10 histórias. O usuário optou por tratar o épico como concluído com base na evidência dos arquivos/commits (não no `sprint-status.yaml` desatualizado). Isso repete, no tracking, um padrão de dessincronia já visto no Épico 1.
- **Stories:** todas as 10 (2.1–2.10) têm `Status: done` no frontmatter e commit de implementação correspondente. Nenhuma pendente por evidência de arquivo.
- **Inventário de evidência:**
  - Epic spec: presente, com critérios de aceite por história (`epics.md`).
  - Story files: 10/10 presentes em `_bmad-output/SawCunhaOS-Foundation/implementation-artifacts/2-*.md`.
  - Diff/commits: obtidos via `git_evidence.py` (range acima; atribuição por história exigiu `--stories` em notação com ponto, ex. `2.1`, pois os commits usam "Story 2.1" e não "2-1").
  - Sprint status: presente, com a divergência já registrada acima.
  - Retro anterior: nenhuma (`epic-1-retrospective` segue `optional`, nunca rodada) — não há itens de ação prévios a verificar.
  - Session logs: não localizados como artefato separado; o registro mais próximo é `_bmad-output/initiative-sawcunhaos-foundation/deferred-work.md`, que já contém achados de revisão por história (Blind Hunter / Edge Case Hunter / Verification Gap) feitos durante a implementação das Stories 2.2–2.8.

## Findings

Revisão de fronteira feita via `bmad-review` (lentes adversarial, edge-case-hunter, verification-gap, rodadas em paralelo sobre o diff `c3db7f1^..86a74d4`) mais verificação manual direta no código atual. Achados já registrados por história em `deferred-work.md` (entradas `2-2` a `2-8`) não foram repetidos aqui.

### Defeitos reais (fix now)

1. **`handleExceptionInternal` (Story 2.7) expõe mensagem crua, quebrando o padrão de i18n do resto da classe** — `web/src/main/java/br/com/sawcunhaos/foundation/web/ExceptionsHandler.java:207-238`. O `title` vem de `status.getReasonPhrase()`/`GENERIC.getTitle()` (bypassa `resolveTitle()`, o mecanismo de i18n da Story 2.6) e o `detail` usa `ex.getMessage()` bruto em vez de `localeService.getMessage(...)` como todo o resto da classe. Consequência: as respostas nativas do Spring (404/405/406 — o próprio motivo de existir da Story 2.7) são as ÚNICAS no `ExceptionsHandler` com título em inglês fixo e texto de detalhe não traduzido/potencialmente sensível (mensagem interna do Spring vazada verbatim). Confirmado lendo o método e comparando com `handleScosException`/`handleScosNoRollbackException` (linhas 287, 303), que usam `resolveTitle(exception.getTitle())`.
2. **`ScosHibernateAuditListener` não foi repontado para a constante consolidada da Story 2.10** — `audit/src/main/java/br/com/sawcunhaos/foundation/audit/service/ScosHibernateAuditListener.java:95`. Continua com o literal `"X-Request-ID"` em vez de `Constant.REQUEST_ID_HEADER.getValue()`, embora `audit` já dependa de `core` desde a Story 2.8 (o pré-requisito que a própria 2.10 precisava). A AC da Story 2.10 diz "fonte única, sem duplicação", mas a verificação da story não cobriu esse consumidor fora do módulo `web`. Confirmado via `grep -rn "REQUEST_ID"` em todo o repositório — só este arquivo ainda usa o literal.
3. **Referências mortas ao módulo `exception`, removido pela Story 2.9, não foram limpas** — mesmo padrão de dessincronia já flagrado no Épico 1 (`deferred-work.md`, entrada da Story 1.14), repetido aqui:
   - `README.md:242-266` — seção inteira "SCOS Foundation Exception" ainda anuncia o artifact Maven `scos-foundation-exception` (que não existe mais no reactor — confirmado via `grep "<module>" pom.xml`) e um link `Ver exception/README.md para detalhes` (arquivo deletado junto com o módulo). O próprio diff do Épico 2 **adicionou** conteúdo novo a essa seção já obsoleta (o aviso sobre `spring.mvc.throw-exception-if-no-handler-found`), agravando o problema em vez de corrigi-lo.
   - `web/src/test/java/br/com/sawcunhaos/foundation/web/ExceptionsHandlerHandleExceptionInternalTest.java:39` — javadoc aponta para `exception/README.md`, inexistente.
   - `web/src/main/java/br/com/sawcunhaos/foundation/web/listener/ValidationAnnotationCountListener.java:39-41` — javadoc da classe ainda justifica sua localização citando o módulo `exception`, que não existe mais (a classe já mora em `web`).
   - `.github/workflows/build.yml:66-71,171-176` — dois steps (`Archive exception module artifacts`, `Publish exception module security report`) ainda apontam para `exception/target/`. Não quebra o build (o `actions/upload-artifact@v4` sem `if-no-files-found: error` só gera aviso), mas é configuração morta rodando em todo build (`if: always()`).
   - **Lição de processo:** esta é a segunda vez consecutiva (Épico 1 → Épico 2) que uma story de "mover/remover módulo" fecha sem grep por referências residuais em docs/CI. Vale tornar esse grep um passo explícito do checklist de qualquer story desse tipo, em vez de descobrir só na retrospectiva seguinte.
4. **Nenhum teste comprova que `ScosWebErrorHandlerAutoConfiguration` registra `ExceptionsHandler` pelo mecanismo real de auto-configuração** — a própria entrega central da Story 2.9. `grep -rln "ScosWebErrorHandlerAutoConfiguration"` no repositório retorna só a declaração da classe; o único teste que sobe um `ApplicationContext` real (`ExceptionsHandlerHandleExceptionInternalTest`) usa `@Import({ExceptionsHandler.class, ...})`, contornando `AutoConfiguration.imports`/`@ConditionalOnProperty`/`@Order` por completo. O código foi lido e parece correto, mas nada no reactor comprovaria uma regressão (typo na property, entrada removida do `.imports`, `@Bean` quebrado).

### Gaps de verificação (defer — story de hardening de testes)

5. Das 10 classes de teste do `ExceptionsHandler`, só a da Story 2.7 dispara a exceção via `MockMvc` real; as 9 restantes (403/400/501/500 — os caminhos de domínio, mais comuns em produção) chamam o método `@ExceptionHandler` diretamente com mocks, nunca passando por `DispatcherServlet`/negociação de conteúdo/serialização Jackson 3 real.
6. `ExceptionsHandlerLogLevelTest` não cobre `handleMethodNotImplementedException`/`handleGenericException` (nível de log) nem asserta o nível de log real de `handleExceptionInternal` via appender (só status HTTP via MockMvc).
7. `HttpStatus.resolve(statusCode.value())` retornando `null` em `handleExceptionInternal` cai no ramo `log.warn` incondicionalmente — um 5xx com código não padrão logaria como aviso sem stack trace. Sem caminho de produção conhecido hoje.

### Simplificações (defer — sem bug funcional hoje)

8. `handleAccessDeniedException(AccessDeniedException)` e `handleAccessDeniedException(AuthorizationDeniedException)` (linhas 316-342) são byte-a-byte idênticos exceto o texto de log — nunca consolidados num helper privado.
9. `logByStatus` (Story 2.4) só é chamado por 3 dos ~9 handlers (`ScosException`, `ScosNoRollbackException`, `handleExceptionInternal`); os demais fixam a decisão de faixa manualmente (hoje equivalente na prática, mas uma futura mudança de política precisaria tocar até 9 pontos em vez de 1).
10. Três handlers de validação (`MethodArgumentNotValid`, `HandlerMethodValidationException`, `ConstraintViolationException`) reimplementam, cada um à sua maneira, a construção de `ScosFieldError` a partir de erros de bean validation — relacionado ao gap já catalogado em `deferred-work.md` (ausência de `getGlobalErrors()`).
11. `web/pom.xml:132-149` — Story 2.9 adicionou `spring-security-core` e `spring-boot-starter-validation` como dependências obrigatórias (não `optional`), contradizendo o comentário do próprio arquivo duas linhas acima ("Only runtime dependencies allowed"). Todo consumidor de `web` passa a carregar Spring Security Core + Hibernate Validator transitivamente, mesmo sem usar nada disso. `spring-boot-starter-validation` em particular é mais pesado do que o necessário só para capturar `ConstraintViolationException` (bastaria `jakarta.validation-api`, já disponível via `validation-api`). Decisão de arquitetura, não um bug — registrado para revisão consciente.

### Confirmado limpo (para a próxima retro não re-checar)

- Templates mustache (`codegen/src/main/resources/mustaches/*.mustache`) totalmente migrados para `br.com.sawcunhaos.foundation.web.*` — zero referência residual a `foundation.exception` em `.java`/`.mustache`/`.yml`/`.properties` em todo o repositório (grep completo).
- Módulo `exception` removido do reactor Maven (`pom.xml`, `<modules>`) — AC da Story 2.9 cumprida estruturalmente.
- Constante `MDC_REQUEST_ID`/`Constant.REQUEST_ID_HEADER` (Story 2.10) corretamente consolidada e usada nos dois consumidores que a story mirava (`ScosProblemDetails`, `LoggingInitialFilter`) — só o consumidor de fora do `web` (`audit`, achado #2 acima) ficou de fora.
- Uso de `@Slf4j` em vez de Log4j2 direto (Story 2.4) confirmado no `ExceptionsHandler`.

## Behavior verification

Suíte de testes do módulo `web` executada localmente (`mvn -o -pl web -am test`): **BUILD SUCCESS, 0 falhas/erros** em todas as classes `ExceptionsHandler*Test` e nos demais testes do módulo (51 testes no total entre as classes relevantes). Não foi levantado um servidor real nem exercitado tráfego HTTP fim-a-fim contra uma aplicação consumidora — a verificação ficou no nível de suíte de testes existente, o que já expõe o gap de achado #5 (a maior parte dessa suíte não passa por dispatch HTTP real).

## Previous-retro follow-through

Não aplicável — nenhuma retrospectiva anterior foi executada (`epic-1-retrospective: optional`, nunca `done`). Nada a verificar.

## Action items

1. **[fix now]** Corrigir `handleExceptionInternal` para usar `resolveTitle(...)` no título e uma mensagem codificada via `localeService` (em vez de `ex.getMessage()` bruto) no detail, cobrindo os casos nativos 404/405/406. `web/ExceptionsHandler.java:207-238`. — achado #1.
2. **[fix now]** Repontar `ScosHibernateAuditListener.getXRequestId()` para `Constant.REQUEST_ID_HEADER.getValue()`. `audit/.../ScosHibernateAuditListener.java:95`. — achado #2.
3. **[fix now]** Limpar as 4 referências mortas ao módulo `exception`: seção do `README.md`, javadoc de `ExceptionsHandlerHandleExceptionInternalTest`, javadoc de `ValidationAnnotationCountListener`, e os 2 steps de CI em `build.yml`. — achado #3.
4. **[fix now]** Adicionar teste com `ApplicationContextRunner` provando que `ScosWebErrorHandlerAutoConfiguration` registra `ExceptionsHandler` via auto-configuração real, incluindo o caso `scos.web.error-handler.enabled=false`. — achado #4.
5. **[defer — story de hardening de testes]** Adicionar cobertura `MockMvc`/`WebTestClient` real (dispatch HTTP + serialização Jackson 3) para os caminhos 403/400/501/500, e completar `ExceptionsHandlerLogLevelTest` para `MethodNotImplemented`/`Generic`/`handleExceptionInternal`. — achados #5, #6.
6. **[defer — decisão de arquitetura]** Revisar se `spring-security-core`/`spring-boot-starter-validation` em `web/pom.xml` devem virar `optional` ou dependências mais leves, reconciliando com o comentário "only runtime dependencies allowed" do próprio arquivo. — achado #11.
7. **[defer — simplificação]** Consolidar os dois handlers de acesso negado idênticos e a lógica duplicada de construção de `ScosFieldError` nos 3 handlers de validação; rotear os handlers de status fixo por `logByStatus`. — achados #8, #9, #10.
8. **[processo]** Tornar obrigatório, como AC de qualquer story de "mover/remover módulo", um grep pelo nome do módulo removido em `README.md`, `.github/workflows/*.yml` e comentários javadoc antes de fechar a story — isso se repetiu do Épico 1 para o Épico 2 sem correção. — achado #3.

## Acceptance verdict

**accepted-with-open-items** (critérios **declared** — cada história tem Acceptance Criteria explícitos em `epics.md:419-570`).

- As 10 histórias têm `Status: done` no frontmatter e commit de implementação correspondente; o objetivo do épico (status HTTP correto + formato RFC 7807 único) está demonstravelmente entregue e testado para os caminhos que cada AC descreve — confirmado por leitura direta do código e pela suíte de testes verde do módulo `web`.
- `sprint-status.yaml` reportava 9 dessas histórias como `review` (não `done`) — o `pending_stories` bruto do `detect-epic` não estava vazio. Isso normalmente forçaria o veredito de máquina para **rejected**. O usuário, com evidência mais forte (frontmatter das histórias + commits de implementação/fechamento), decidiu tratar o épico como concluído — uma decisão humana que substitui o veredito de máquina (regra 1 do rubric). `sprint-status.yaml` está desatualizado, não o trabalho.
- O veredito não é **accepted** puro porque restam 4 achados de "fix now" (achados #1-#4 acima) não corrigidos nesta retrospectiva — a retrospectiva propõe, não aplica.

## Open questions

- Achado #4 (auto-configuração sem teste dedicado): o mecanismo foi lido e parece correto, mas nada garante que continue correto após um refactor futuro. Vale priorizar antes ou depois do achado #1 (bug real, mais visível)? Decisão do usuário.
- Achado #6 (dependências `web/pom.xml`): tornar `spring-security-core`/`spring-boot-starter-validation` opcionais pode ter efeito em tempo de execução para aplicações consumidoras que hoje recebem essas dependências "de graça" — precisa de decisão consciente, não é um fix mecânico.
- Vale corrigir `sprint-status.yaml` agora (marcar 2-1..2-9 como `done`) já que a evidência confirma isso, independentemente do veredito desta retro? Não foi feito nesta sessão — fora do escopo de "só rodar a retrospectiva".

## Assumptions

Execução interativa — decisões registradas inline no Epic summary (tratamento da divergência sprint-status vs. arquivos de história).

## Post-retro follow-up (2026-08-29)

A pedido do usuário, os 8 itens de ação foram corrigidos diretamente no código (sem passar por `bmad-build`/stories formais), na mesma sessão da retro:

1. `handleExceptionInternal` agora usa `resolveTitle()` no título e `localeService.getMessageOrDefault(...)` no detail. **Corrigido.**
2. `ScosHibernateAuditListener.getXRequestId()` repontado para `Constant.REQUEST_ID_HEADER.getValue()`. **Corrigido.**
3. Referências mortas ao módulo `exception`: seção do `README.md` renomeada para "SCOS Foundation Web" (com a explicação do `throw-exception-if-no-handler-found` inlined, já que `exception/README.md` não existe mais), javadocs de `ExceptionsHandlerHandleExceptionInternalTest`/`ValidationAnnotationCountListener` atualizados, 2 steps mortos de CI removidos de `build.yml`. **Corrigido.** (A skill `etc/doc/skills/scos-exception-config/SKILL.md` e sua linha em `etc/doc/skills/README.md` continuam desatualizadas — deliberadamente fora do escopo estreito desta correção, registrado em `deferred-work.md` para o piso de documentação do Épico 4, junto do gap equivalente de `utils`.)
4. Teste `ScosWebErrorHandlerAutoConfigurationTest` adicionado (via `ApplicationContextRunner`), cobrindo o registro do bean por padrão e a ausência dele com `scos.web.error-handler.enabled=false`. **Corrigido.**
5. `ExceptionsHandlerDomainDispatchTest` adicionado (dispatch HTTP real para 403/400/501/500 via `MockMvc`); `ExceptionsHandlerLogLevelTest` completado com os casos de `MethodNotImplementedException`, `Exception` genérica e `handleExceptionInternal` (4xx/5xx) via appender. **Corrigido.**
6. `web/pom.xml`: **revisado, não alterado como planejado.** A tentativa de trocar `spring-boot-starter-validation` pela mais leve `jakarta.validation-api` (já transitiva via `validation-api`) foi **testada e revertida** — quebrou a validação real de `@RequestParam @Min` (o teste do item 5 pegou isso: `MethodValidationInterceptor` precisa de uma implementação de Bean Validation de verdade, não só da API, para avaliar constraints). `spring-security-core` mantido como dependência obrigatória (não `optional`) por decisão consciente: marcá-la opcional arriscaria quebrar silenciosamente o handler de acesso negado em consumidores que não a declarem, e o ganho (peso de classpath) não compensa esse risco sem um teste de integração mais amplo do que o escopo desta correção permite.
7. Handlers `AccessDeniedException`/`AuthorizationDeniedException` consolidados num helper privado (`forbidden`); construção de `ScosFieldError` consolidada num helper (`toFieldError`); todos os handlers de status fixo (`AccessDenied`, `MethodNotImplemented`, `Exception` genérica, `ConstraintViolationException`) agora roteiam por `logByStatus`. **Corrigido.**
8. Lição de processo registrada em `deferred-work.md` (grep obrigatório por referências residuais em toda story de mover/remover módulo). **Corrigido (documentado).**

**Achado adicional, descoberto pelo próprio teste do item 5** (não estava na lista original de 8): `ScosFieldError.of(field, detail, code)` recebia, em **todos** os handlers de validação (`handleMethodArgumentNotValid`, `handleHandlerMethodValidationException`, `handleConstraintViolationException`), a mensagem padrão crua do Bean Validation (ex.: `"must be greater than or equal to 1"`) no parâmetro `code` — que `ScosFieldError` usa para montar uma `URI` (`typeFromCode`). Como mensagens reais de Bean Validation quase sempre contêm espaços, `URI.create(...)` lançava `IllegalArgumentException`, e **qualquer erro de validação de campo real (400) derrubava a resposta para 500** — mascarado até agora porque todo teste existente mockava `getDefaultMessage()` com valores curtos tipo `"SCOS-005"` (sem espaço), nunca com uma mensagem real. Corrigido: os 3 pontos agora passam `ScosExceptionCode.ATTRIBUTE_NOT_VALID.getCode()` como `code`, consistente com o `code` do `ProblemDetail` pai. Este era, na prática, o achado mais severo de toda a retrospectiva e só veio à tona por escrever o teste de dispatch real do achado #5 — reforça a lição de processo do achado #8 (deferred-work.md): mocks curtos demais escondem bugs reais.

**Verificação:** `mvn -o -pl web -am test` (68 testes, 0 falhas) e `mvn -o -pl audit -am test` (56 testes, 0 falhas, incluindo integração real com Postgres via Testcontainers) — ambos verdes após todas as correções acima.

`sprint-status.yaml` também corrigido nesta sessão (fora do escopo estrito da retro, a pedido do usuário): as 9 histórias presas em `review` foram atualizadas para `done`, `epic-2`/`epic-2-retrospective` marcados `done`. Os 8 `action_items` continuam registrados no arquivo como `open` — marcar como `done` requer rodar `sprint_status.py update --set-action-status` explicitamente, não feito automaticamente aqui.
