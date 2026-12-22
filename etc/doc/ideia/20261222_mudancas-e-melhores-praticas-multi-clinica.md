# Mudanças e Melhores Práticas para Multi-Clínica

**Data**: 2026-12-22  
**Status**: 🔄 Em Análise (documento vivo)  
**Tipo**: 📋 Catálogo de mudanças | 🔒 Segurança | 🗄️ Banco de Dados  
**Depende de**: `20261222_arquitetura-multi-clinica-e-segmentos.md`

---

## Como usar

Este é o catálogo do que precisa mudar no Flow e na Foundation para a arquitetura multi-clínica. Cada item diz como está hoje, a melhor prática, como fazer e como provar que ficou certo.

- **Este documento só descreve as alterações.** Nenhum código foi mudado. A implementação é um trabalho separado.
- Cada mudança vira uma ideia própria (SRP) antes de ser implementada. O código `M-xx` é a referência.
- **Porte considerado:** 3 clínicas no início (2 de psicologia e 1 de veterinária) e 10 no cenário otimista.
- Ao concluir, trocar a situação na tabela e anotar o commit.
- Código conferido no `develop` do Flow e na `release/1.2.0` da Foundation. Foram executados o gerador de chave da M-00 e o SQL da M-06, este em um banco de teste. O restante é leitura.
- Os trechos de código são modelos para orientar. Ainda não foram compilados no projeto.

**Risco** é o que acontece se a mudança não for feita antes de haver duas clínicas: 🔴 vaza ou mistura dados, 🟠 quebra ou para, 🟡 dificulta manter.

## Visão geral

| # | Mudança | Onde | Risco | Depende de | Situação |
|---|---|---|---|---|---|
| **M-00** | Corrigir chave de cache que troca usuários | Foundation | 🔴 **já existe hoje** | nada | ⬜ |
| M-01 | Contexto da clínica | Flow, novo | 🔴 | nada | ⬜ |
| M-02 | Roteamento da conexão | Flow | 🔴 | M-01 | ⬜ |
| M-03 | Tirar o schema fixo do SQL | Flow | 🔴 | nada | ⬜ |
| M-04 | Limpar as migrations do Geotemporal | Flow | 🟠 | nada | ⬜ |
| M-05 | Migrations por clínica | Flow | 🟠 | M-03, M-04 | ⬜ |
| M-06 | Um papel do banco por clínica | Flow, infra | 🔴 | M-05 | ⬜ |
| M-07 | Clínica no token | Flow, Keycloak | 🔴 | M-01 | ⬜ |
| M-08 | Clínica nas chaves do Redis | Foundation, Flow | 🔴 | M-00, M-01 | ⬜ |
| M-09 | Revogação rápida de permissão | Flow | 🟠 | M-08 | ⬜ |
| M-10 | Registro de sistemas e permissões | Flow | 🟠 | M-05 | ⬜ |
| M-11 | Jobs por clínica | Flow | 🟠 | M-02 | ⬜ |
| M-12 | Contexto em tarefas assíncronas | Flow, Foundation | 🔴 | M-01 | ⬜ |
| M-13 | Auditoria por clínica | Foundation | 🔴 | M-02, M-12 | ⬜ |
| M-14 | Outbox e mensagens | Flow | 🔴 | M-01 | ⬜ |
| M-15 | Composição por segmento | Flow | 🟡 | nada | ⬜ |
| M-16 | CI e regras de arquitetura | Flow | 🟡 | nada | ⬜ |
| M-17 | Testes de isolamento | Flow | 🔴 | cresce com cada item | ⬜ |
| M-18 | Guarda e encerramento da clínica | Flow | 🟠 | M-05, M-13 | ⬜ |
| M-19 | Entrega do prontuário ao paciente ou tutor | Flow | 🟠 | M-13 | ⬜ |
| M-20 | Limites por clínica | Flow | 🟡 no porte atual | M-07 | ⬜ |
| M-21 | Cifragem com chave por clínica | Foundation, Flow | 🟠 | M-13 | ⬜ |
| **M-22** | Atualizar o Keycloak | Infra | 🟠 **já existe hoje** | nada | ⬜ |
| M-23 | Comando de cadastro da clínica | Flow, novo | 🟠 | M-05, M-06, M-07 | ⬜ |
| M-24 | Usuário principal e equipe da clínica | Flow | 🟠 | M-23 | ⬜ |
| M-25 | Acesso de suporte | Flow | 🔴 | M-13, M-24 | ⬜ |
| M-26 | Endereço por clínica | Front, Keycloak, infra | 🟠 | M-07 | ⬜ |
| M-27 | Filial e matriz única | Flow | 🟠 | M-24 | ⬜ |
| M-28 | Regras de cadastro para clínica pequena | Flow | 🟠 | nada | ⬜ |
| M-29 | Anexos no S3 | Flow, novo | 🔴 | M-01, M-21 | ⬜ |
| M-30 | Backup e restauração | Infra | 🟠 | M-05 | ⬜ |

**Ordem sugerida:** M-00 e M-22 → M-16 → M-03 e M-04 → M-01 → M-05 e M-06 → M-02 → M-07 → M-08 → M-09 e M-10 → M-26 a M-28 → M-23 e M-24, com a parte da M-14 que cria usuários no Keycloak → M-11 a M-14 → M-15 → M-21, M-29 e M-30. A M-17 começa junto com a M-02 e ganha um caso a cada item.

**Antes da primeira clínica real:** M-00 a M-17, M-19, M-21 a M-24 e M-26 a M-30. A M-18 precisa ao menos do prazo de guarda definido. Podem esperar a M-20, exceto o `statement_timeout`, e a M-25, desde que ninguém do suporte entre como a clínica até lá.

---

## M-00 — Corrigir a chave de cache que troca usuários

> 🔴 **Este problema existe hoje, com uma clínica só.** Vale corrigir antes e separado do resto.

**Hoje.** O `ScosCacheKeyGenerator` descarta da chave qualquer parâmetro cujo texto contenha palavras como `secret`, `token` ou `jwt`. O `ScosSecurityService.getSecurityContext(login)` usa esse gerador, e o único parâmetro é o login. A palavra "**secret**aria" contém `secret`.

Resultado da execução do gerador real:

| Login | Chave gerada |
|---|---|
| `ana` | `ScosSecurityService::getSecurityContext::ana` |
| `secretaria.ana` | `ScosSecurityService::getSecurityContext` |
| `secretaria.bia` | `ScosSecurityService::getSecurityContext` |
| `secretaria@clinica-b.com` | `ScosSecurityService::getSecurityContext` |

Os três últimos dividem a mesma entrada. O valor guardado é o contexto inteiro (login, nome, empresa, permissões), e o `JwtAuthConverter` monta a autenticação a partir dele. Com o cache ligado, a segunda pessoa entraria **como a primeira** por até 30 minutos, o TTL desse cache. "Secretaria" é um login provável em clínica.

**Melhor prática.** Um gerador de chave nunca descarta em silêncio um parâmetro que muda o resultado. Se o valor é sensível, ele entra como hash. Se não pode ser cacheado, o método não usa cache.

**Como fazer**

1. Trocar o descarte por um resumo SHA-256 do valor. Remover também o uso de `String.hashCode` para textos longos, que admite colisão.
2. Em `getSecurityContext`, declarar a chave de forma explícita, sem depender do gerador genérico.
3. Conferir se o contexto lido do cache pertence ao login pedido. Se não, recusar e registrar.
4. Limpar o cache `scos:authority:ctx` ao publicar a correção.

**Como provar**

- [ ] `secretaria.ana` e `secretaria.bia` geram chaves diferentes.
- [ ] Nenhum valor sensível aparece em texto na chave.
- [ ] Um teste de integração com os dois logins devolve o nome certo para cada um.

---

## M-01 — Contexto da clínica

**Hoje.** Não existe. O sistema não tem a noção de "clínica atual".

**Melhor prática**

- Um único ponto define a clínica, e o restante só lê.
- O contexto é imutável durante a requisição. Trocar de clínica no meio é erro.
- Sem clínica, falha. Não existe valor padrão.
- A limpeza fica em `finally`, no filtro mais externo.

**Como fazer**

```java
public final class TenantContext {

    private static final ThreadLocal<TenantRef> CURRENT = new ThreadLocal<>();

    public static void set(TenantRef tenant) {
        Objects.requireNonNull(tenant);
        TenantRef existing = CURRENT.get();
        if (existing != null && !existing.equals(tenant)) {
            throw new IllegalStateException("Clínica já definida nesta execução");
        }
        CURRENT.set(tenant);
    }

    public static TenantRef require() {
        TenantRef tenant = CURRENT.get();
        if (tenant == null) {
            throw new TenantNotDefinedException();
        }
        return tenant;
    }

    public static Optional<TenantRef> current() { return Optional.ofNullable(CURRENT.get()); }

    public static void clear() { CURRENT.remove(); }
}
```

- `TenantRef` guarda o identificador, o código, o schema e o papel do banco.
- Para código fora de requisição, oferecer `TenantRunner.runAs(tenant, tarefa)`, que define e limpa. Ninguém chama `set` e `clear` à mão fora do filtro e do runner.
- Usar `ThreadLocal`, e não `ScopedValue`, na requisição: a clínica só é conhecida no meio da cadeia de filtros, depois de validar o token.

**Como provar**

- [ ] `require()` sem clínica lança erro.
- [ ] Definir uma segunda clínica na mesma execução lança erro.
- [ ] Depois de uma requisição com exceção, o contexto está limpo.

---

## M-02 — Roteamento da conexão

**Hoje.** O `ScosDataSourceConfiguration` cria um pool com schema fixo na URL (`currentSchema`), e o `EntityManagerFactory` não tem configuração de multi-tenancy.

**Melhor prática**

- Papel e schema são definidos **por transação**, com `SET LOCAL` (decisão D11). No `commit` ou `rollback`, a conexão volta sozinha ao estado sem clínica.
- A aplicação aponta por padrão para um schema **vazio**. Consulta que escapar do roteamento falha, em vez de ler a clínica errada.
- O roteamento na conexão cobre também o SQL nativo, desde que ele não cite schema (M-03).

**Como fazer**

1. Implementar `CurrentTenantIdentifierResolver`. Sem clínica, ele devolve um marcador (`NONE`) em vez de lançar erro, porque o Spring Data pode abrir sessão na inicialização.
2. Implementar `MultiTenantConnectionProvider`, que recusa o marcador:

```java
@Override
public Connection getConnection(String tenant) throws SQLException {
    if (NONE.equals(tenant)) {
        throw new TenantNotDefinedException();
    }
    TenantRef ref = catalog.require(tenant);            // vem de scos_central, já validado
    Connection connection = dataSource.getConnection(); // autoCommit=false
    try (Statement statement = connection.createStatement()) {
        statement.execute("SET LOCAL ROLE " + quoteIdentifier(ref.dbRole()));
        statement.execute("SET LOCAL search_path = " + quoteIdentifier(ref.schema()));
        return connection;
    } catch (SQLException | RuntimeException ex) {
        connection.close();
        throw ex;
    }
}

@Override
public void releaseConnection(String tenant, Connection connection) throws SQLException {
    connection.close();
}
```

`SET` não aceita parâmetro, por isso o nome entra no texto do comando. Ele só pode vir do cadastro central, ser conferido contra um formato fixo e passar por `quoteIdentifier`.

3. Registrar os dois nas propriedades do `ScosEntityManagerFactory`. Como ele é montado à mão, não contar com o registro automático do Spring Boot.
4. Trocar o `currentSchema` da URL pelo schema vazio, `scos_none`.
5. O acesso a `scos_central` usa outro `EntityManagerFactory`, sem roteamento.
6. Definir a conexão de inicialização, que o Hibernate usa para ler metadados sem clínica (`getAnyConnection` ou `TENANT_IDENTIFIER_TO_USE_FOR_ANY_KEY`). Ela aponta para o schema vazio.

**Alternativa descartada.** O `MULTI_TENANT_SCHEMA_MAPPER` do Hibernate 7.1 troca só o schema, com `setSchema`. Não troca o papel do banco, exigido pela M-06.

**Cuidado (prova P-05).** O `SET LOCAL` acaba junto com a transação. Se o Hibernate mantiver a mesma conexão para duas transações da mesma sessão, a segunda começa sem clínica. Com o schema vazio por padrão, ela **falha**, em vez de ler outra clínica. Se isso ocorrer em uso normal, mover os dois comandos para o início de cada transação, no gerenciador de transações.

**Exige `autoCommit=false`,** que o pool já usa. Fora de uma transação, o `SET LOCAL` não tem efeito.

**Como provar**

- [ ] Duas requisições alternadas em um pool de **uma** conexão leem cada uma a sua clínica.
- [ ] O mesmo teste passa com `rollback`, com exceção e com conexão devolvida sem uso.
- [ ] Depois de cada caso, `current_user` e `search_path` voltaram ao padrão, e o `pg_stat_activity` não mostra conexão `idle in transaction`.
- [ ] Duas transações na mesma sessão: a segunda lê a clínica certa ou falha.
- [ ] Um `JdbcTemplate` sem clínica falha com "relation does not exist".

---

## M-03 — Tirar o schema fixo do SQL

**Hoje.** Consultas nativas com `scos.` escrito em três repositórios:

| Arquivo | Ocorrências |
|---|---|
| `CompanyRepository` (duas consultas recursivas) | 4 linhas |
| `ResourceRepository` (`upsert`) | 1 linha |
| `VwAuthorityResponseRepository` | 1 linha |

O Geotemporal tem mais 100 linhas, tratadas na M-04. As funções e views do Organization que conferi já não citam schema.

**Risco.** O roteamento não alcança um nome qualificado. A consulta leria sempre o schema `scos`, qualquer que fosse a clínica.

**Melhor prática.** Nenhum SQL de clínica cita schema. O único schema citado por nome é o compartilhado, de forma intencional: `scos_central` e `scos_geotemporal`.

**Como fazer**

1. Remover o prefixo nos três repositórios.
2. Criar no CI uma verificação que reprova `scos.` seguido de objeto em Java, SQL e YAML de `src/main` (M-16).

**Como provar**

- [ ] A verificação passa com zero ocorrências.
- [ ] A validação de ciclo de empresa funciona nas duas clínicas com IDs iguais.

---

## M-04 — Limpar as migrations do Geotemporal

**Hoje.** `checks.yml`, `function.yml` e `triggers.yml` do Geotemporal somam 100 linhas com `scos.` fixo. Os três citam objetos do **Organization**, como `scos_company` e `scos_login`. Parece cópia do outro módulo.

**Risco.** Ao rodar em schema próprio, essas migrations falham por não achar as tabelas ou alteram o Organization.

**Melhor prática.** Cada módulo só migra os próprios objetos e tem a própria tabela de histórico do Liquibase.

**Como fazer**

1. Conferir quais objetos são de fato do Geotemporal e remover o resto.
2. Mover para o schema compartilhado `scos_geotemporal`.
3. O código de clínica acessa esses dados pela interface do módulo, sem `JOIN` nem chave estrangeira entre os schemas. É o que permite exportar uma clínica sozinha.

Se alguma dessas migrations já rodou em um banco que precisa ser mantido, não editar o changeset. Criar um novo que corrija.

**Como provar**

- [ ] As migrations do Geotemporal rodam em um banco vazio, sem o Organization.

---

## M-05 — Migrations por clínica

**Hoje.** Organization, Audit e Geotemporal usam `MultiTenantSpringLiquibase`, mas nenhum chama `setSchemas`. Rodam só no `default-schema`, durante a subida da aplicação.

**Melhor prática**

- Migration é uma etapa do deploy, não da subida. Na subida, a falha em uma clínica derrubaria todas.
- Cada clínica tem o próprio histórico, no próprio schema.
- A falha de uma não interrompe as outras, e o resultado de cada uma fica registrado.
- Mudança incompatível em duas versões: a primeira adiciona, a segunda remove.

**Como fazer**

1. Criar um executor que lê `SCOS_TENANT` e roda o Liquibase **em sequência, uma clínica por vez**, com `lock_timeout` curto. Com até 10 clínicas, paralelismo e ondas não compensam.
2. Abrir **uma conexão por clínica, com `currentSchema` igual ao `defaultSchema` do Liquibase**. O Organization tem 47 `sqlFile` (views, funções e triggers), e não confirmei em fonte oficial qual dos dois schemas eles seguem. Com os dois iguais, a dúvida deixa de importar.
3. Gravar versão e situação em `SCOS_TENANT`.
4. Usar o mesmo executor no cadastro de clínica nova.
5. Desligar o Liquibase na subida (`enabled: false`) e verificar apenas se a versão é compatível.

**Como provar**

- [ ] Depois de migrar A e B, tabelas, views, funções e triggers existem nos dois schemas, e nada foi criado em `scos` ou `public`.
- [ ] Com erro forçado na B, a A fica ativa e a B como `MIGRATION_FAILED`.
- [ ] Repetir só a B funciona.

---

## M-06 — Um papel do banco por clínica

**Hoje.** Aplicação e Liquibase recebem o mesmo `ScosDataSource`, portanto o mesmo usuário do banco.

**Risco.** Com um usuário único, a separação por schema é só organização. Uma consulta com o schema errado leria a outra clínica sem dar erro.

**Melhor prática (decisão D10).** O próprio banco recusa o acesso errado. A aplicação não é superusuário, não é dona das tabelas e não acessa clínica nenhuma sem assumir o papel dela.

**Usuários que se conectam**

| Usuário | Pode |
|---|---|
| `scos_migrator` | Criar papel e schema e alterar estrutura. Só no deploy e no cadastro |
| `scos_app` | Ler `scos_central` e assumir os papéis `t_*_app`. Sozinho, não lê clínica nenhuma |
| `scos_audit` | Assumir os papéis `t_*_audit` e gravar na trilha central |

**Papéis de cada clínica, sem login**

| Papel | Pode |
|---|---|
| `t_<código>_app` | Ler e gravar os dados daquela clínica e ler `scos_geotemporal`. Sem DDL e sem acesso à trilha |
| `t_<código>_audit` | Inserir e ler a trilha daquela clínica. Sem `UPDATE` nem `DELETE` |

**Como fazer**

1. No cadastro (M-23), criar os papéis, o schema e as permissões, inclusive as padrão para tabelas futuras:

```sql
CREATE ROLE t_psi_a_app NOLOGIN;
CREATE SCHEMA t_psi_a AUTHORIZATION scos_migrator;
GRANT USAGE ON SCHEMA t_psi_a TO t_psi_a_app;
ALTER DEFAULT PRIVILEGES FOR ROLE scos_migrator IN SCHEMA t_psi_a
    GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO t_psi_a_app;
ALTER DEFAULT PRIVILEGES FOR ROLE scos_migrator IN SCHEMA t_psi_a
    GRANT USAGE ON SEQUENCES TO t_psi_a_app;
GRANT t_psi_a_app TO scos_app WITH INHERIT FALSE, SET TRUE;
```

2. `INHERIT FALSE` é o ponto central. Sem ele, o `scos_app` herdaria o acesso a todas as clínicas.
3. As permissões padrão alcançam também as tabelas da trilha. Revogar nelas o acesso do `t_<código>_app`.
4. Remover `CREATE` do schema `public`.
5. Incluir os papéis na exportação de uma clínica, porque eles pertencem ao servidor, e não ao schema.
6. Se a retenção automática da auditoria for usada, ela apaga registros e precisa de um papel próprio.

**Testado em 2026-12-22**, em um PostgreSQL 19 de teste (PGlite), com duas clínicas e só com SQL, sem Hibernate nem pool:

| Caso | Resultado |
|---|---|
| Sem papel, ler a clínica A | Recusado: `permission denied for schema` |
| Com o papel da A, ler a A | Leu a A |
| Com o papel da A, ler a B pelo nome completo | Recusado: `permission denied for schema` |
| Com o papel da A, criar tabela | Recusado |
| Depois de `commit`, `rollback` ou erro | Voltou a `scos_app` e ao schema vazio |
| Transação seguinte sem definir a clínica | Falhou: `relation does not exist` |

Um segundo teste confirmou a separação da trilha e a criação de tudo por um `scos_migrator` que não é superusuário. Os resultados estão em `20261222_cadastro-de-clinica-e-empresa.md`, seção 8.

Falta repetir no PostgreSQL 18 do projeto, com Hibernate e HikariCP (P-05).

**Limite.** Quem conseguir executar SQL livre na conexão ainda pode trocar de papel. A medida protege contra erro de programação, e não contra injeção de SQL.

**Como provar**

- [ ] `scos_app`, sem assumir papel, recebe erro ao ler qualquer clínica.
- [ ] Com o papel da A, uma consulta a `t_psi_b.scos_company` recebe erro de permissão.
- [ ] `t_psi_a_app` recebe erro ao tentar `CREATE TABLE` e ao ler ou alterar a trilha.
- [ ] Uma tabela criada por migration nova já nasce com as permissões certas.

---

## M-07 — Clínica no token

**Hoje.** O `JwtAuthConverter` lê só `preferred_username` e já busca as permissões ali.

**Melhor prática**

- A clínica vem de identidade validada pelo servidor. Valor enviado pelo cliente serve, no máximo, como seletor a ser conferido.
- Conferir também o vínculo atual, não só o que o token diz.
- Um token vale para uma clínica.

**Como fazer**

1. Ativar organizações no Keycloak e incluir o **ID** da organização no token. O alias pode mudar.
2. No converter, nesta ordem:
   1. ler as organizações do token e exigir exatamente uma;
   2. buscar a clínica em `scos_central` pelo ID da organização;
   3. exigir `ACTIVE`;
   4. definir o `TenantContext`;
   5. só então buscar as permissões.
3. Acrescentar um filtro antes da cadeia do Spring Security que limpa o contexto em `finally`.
4. Localizar o `SCOS_LOGIN` pelo `sub` (`EXTERNAL_ID`), e não pelo nome de usuário.
5. Responder 401 para token sem clínica válida e 403 para clínica suspensa ou login sem acesso, sem dizer se a clínica existe.

6. O front pede sempre `organization:<alias>`, nunca o escopo genérico, e envia em cada requisição a clínica que está na tela. O back-end só compara com a do token e responde 409 se forem diferentes.
7. O ID da organização não vem na claim por padrão. É uma opção do mapper, disponível desde o Keycloak 26.
8. Quando o recurso pedido não existe na clínica do token, responder 404, nunca 403, para não confirmar que ele existe em outra.

**Cuidado.** Dois erros conhecidos do Keycloak:

- **#35935**, em que trocar de organização mantinha a primeira. Corrigido na 26.1.0.
- **#42836**, em que renovar o token com duas abas abertas traz a organização da outra aba. Relatado na 26.3.3, sem correção que eu tenha confirmado. A comparação do passo 6 protege desse caso.

**Como provar**

- [ ] Com duas abas em clínicas diferentes e o token renovado, nenhuma gravação cai na clínica errada.

- [ ] Token sem organização, com duas ou com uma desconhecida é recusado.
- [ ] Header ou parâmetro com outra clínica não muda nada.
- [ ] Token da A não funciona depois que o login na A é desativado, mesmo antes de expirar.

---

## M-08 — Clínica nas chaves do Redis

**Hoje.** A chave de permissões é `<prefixo>:scos:authority:ctx` mais o login. O `jdempotent` usa um `namespace` fixo mais o hash do conteúdo.

**Risco.** A mesma pessoa em duas clínicas receberia na B as permissões da A. No `jdempotent`, duas clínicas enviando o mesmo conteúdo para o mesmo recurso colidiriam: a segunda poderia receber a **resposta da primeira** sem gravar nada.

**Melhor prática**

- Classificar cada cache: global (CEP, feriados), da clínica ou do usuário.
- A clínica entra na chave por infraestrutura, não por disciplina de quem escreve `@Cacheable`.
- Cache de clínica sem contexto definido falha.

**Como fazer**

1. Na Foundation, criar um ponto de extensão para o prefixo (`CacheScopeProvider`). A Foundation não conhece "clínica"; o Flow informa.
2. Aplicar no prefixo do `RedisCacheManager`, calculado a cada operação. Assim cobre também quem define a chave à mão. Confirmar esse comportamento na versão usada do Spring Data Redis.
3. Fazer o mesmo no `KeyGenerator` do `jdempotent`.
4. Marcar explicitamente os caches globais.
5. Formato: `<ambiente>:<clínica>:<cache>:<chave>`.

**Como provar**

- [ ] O mesmo login nas duas clínicas gera duas entradas, com permissões diferentes.
- [ ] Limpar o cache da A mantém o da B.
- [ ] Dois `POST` idênticos, um em cada clínica, gravam nas duas.

---

## M-09 — Revogação rápida de permissão

**Hoje.** Há duas esperas somadas:

- a view materializada, com atualização prevista a cada 30 minutos;
- o cache `scos:authority:ctx`, com TTL de 1800 segundos.

Não encontrei no Flow nenhum `@CacheEvict` nem limpeza manual. Uma permissão revogada pode continuar valendo por cerca de **uma hora**. Também não achei no repositório o script que agenda a atualização das views.

**Melhor prática.** Quem muda o acesso remove o cache na mesma operação. O TTL é só rede de segurança.

**Como fazer**

1. Trocar as views materializadas por views comuns, depois de medir com `EXPLAIN ANALYZE`.
2. Publicar um evento interno quando login, perfil, vínculo de perfil ou recurso mudar.
3. Remover a chave **depois do commit** (`@TransactionalEventListener`, fase `AFTER_COMMIT`). Antes dele, outra requisição poderia gravar de novo o valor antigo.
4. Mudança em perfil atinge vários logins: remover todos os afetados daquela clínica.
5. Reduzir o TTL para poucos minutos.
6. Incluir na chave uma **versão de permissões da clínica**, aumentada a cada mudança. Só remover não basta: uma leitura iniciada antes da mudança pode regravar o valor antigo depois da remoção.
7. Definir o que acontece com o Redis fora do ar: ler do banco, nunca liberar sem conferir.

**Como provar**

- [ ] Uma leitura lenta, iniciada antes da revogação e concluída depois, não devolve a permissão antiga às próximas requisições.

- [ ] Revogar uma permissão tem efeito na requisição seguinte.
- [ ] Bloquear um login tem efeito na requisição seguinte.
- [ ] Se a transação for desfeita, o cache não é removido.

---

## M-10 — Registro de sistemas e permissões

**Hoje.** Na subida, o `ScosSystemRegistrationService` registra sistemas e recursos por gRPC, uma vez, e guarda a credencial em um campo estático único (`ScosSystemContextHolder`). Como o registro percorre todos os sistemas encontrados, cada um sobrescreve o anterior.

**Risco.** Com um schema por clínica, só um receberia as permissões. As outras ficariam sem os recursos novos a cada versão.

**Melhor prática.** O catálogo de permissões é parte da versão do produto. Ele acompanha a migration, e não a subida da aplicação.

**Como fazer**

1. Sincronizar o catálogo no executor da M-05, logo após as migrations de cada clínica.
2. No `boot` por segmento, usar uma implementação local da busca de permissões, sem gRPC e sem segredo de sistema.
3. Manter o fluxo gRPC só para sistemas externos, com a credencial guardada por sistema.
4. Permissão removida do código fica inativa, nunca apagada.

**Como provar**

- [ ] Uma permissão nova aparece em todas as clínicas depois do deploy.
- [ ] Uma clínica cadastrada hoje tem o catálogo completo.

---

## M-11 — Jobs por clínica

**Hoje.** `LoginApprovalEscalationJob` (a cada 30 minutos) e `EmployeeReturnFromLeaveJob` (6h UTC) têm `@Scheduled` e `@Transactional` no mesmo método. Não vi trava contra execução simultânea em duas instâncias.

**Risco.** Sem clínica no contexto, os dois passam a falhar. Colocar o laço dentro do método atual poria todas as clínicas em uma transação só.

**Melhor prática**

- Separar o agendador, que percorre as clínicas, do trabalho, que é transacional e atende uma.
- Uma transação por clínica. Erro em uma é registrado, e o laço continua.
- Uma trava impede duas instâncias de processarem a mesma clínica.
- "Hoje" depende do fuso da unidade. `SCOS_COMPANY.TIME_ZONE` já existe.

**Como fazer**

```java
@Scheduled(cron = "0 0 6 * * *", zone = "UTC")
public void run() {
    for (TenantRef tenant : tenantCatalog.findActive()) {
        try {
            tenantRunner.runAs(tenant, worker::processReturns);
        } catch (Exception ex) {
            log.error("Falha no job de retorno. tenant={}", tenant.code(), ex);
        }
    }
}
```

- `worker` é **outro bean**, com o `@Transactional`. Chamada dentro da mesma classe não passa pelo proxy do Spring.
- Para a trava, `pg_try_advisory_xact_lock` por job e clínica, ou uma biblioteca como o ShedLock.

**Como provar**

- [ ] Com erro forçado na A, a B é processada.
- [ ] Duas instâncias não processam a mesma clínica ao mesmo tempo.

---

## M-12 — Contexto em tarefas assíncronas

**Hoje.** O `ScosAsyncExecutor` e o `virtualThreadExecutor` não propagam contexto. Não encontrei uso de `@Async` em produção no Flow, mas a auditoria da Foundation usa.

**Melhor prática.** O contexto é copiado quando a tarefa é criada e limpo quando termina. A cópia é feita pelo executor, não por quem chama.

**Como fazer**

1. Registrar um `ThreadLocalAccessor` para o `TenantContext` e usar o `ContextPropagatingTaskDecorator` do Spring nos executores.
2. O `virtualThreadExecutor` é um `Executor` puro e não aceita decorator. Trocar por um executor do Spring com threads virtuais.
3. Não usar `InheritableThreadLocal`: em pool, a thread guarda o valor da tarefa que a criou.
4. `CompletableFuture` sem executor explícito usa o pool comum e perde a clínica. Proibir por regra (M-16).

**Como provar**

- [ ] Uma tarefa criada na A roda com a A, mesmo que a thread tenha atendido a B antes.
- [ ] Depois da tarefa, a thread fica sem contexto.

---

## M-13 — Auditoria por clínica

**Hoje**

- O registro (`ScosAuditLog`) não tem a clínica.
- O evento passa por `@Async` e por uma fila em memória. Um consumidor agendado grava o lote, já sem contexto.
- A trilha usa `EntityManagerFactory` e pool próprios, fora do roteamento da M-02.
- A cadeia de hash é encontrada por **tabela + ID**. Os IDs do Organization são sequenciais (`IDENTITY`), então a empresa 1 existe em todas as clínicas.

**Risco.** Em uma trilha única, a cadeia de hash da empresa 1 da clínica A seguiria na empresa 1 da B. Além de misturar dados, a exportação de uma clínica quebraria a verificação.

**Melhor prática**

- A clínica é gravada no evento quando ele nasce, na thread da requisição.
- A trilha só recebe inclusão e permite detectar alteração.
- Texto clínico entra cifrado ou não entra.
- Leitura de prontuário também é auditada.

**Como fazer**

1. Acrescentar a clínica ao evento **antes** do `@Async`, por um ponto de extensão, como na M-08.
2. No consumidor, agrupar o lote por clínica e gravar cada grupo com `runAs`.
3. Aplicar o roteamento também ao `EntityManagerFactory` da auditoria, com o papel `t_<código>_audit` (M-06).
4. A fila de falhas (DLQ) segue a mesma regra.
5. Trocar `LocalDateTime` por `Instant`, como o Flow já exige no domínio. Isso muda o cálculo do hash, então precisa de versão no registro.
6. Ligar a auditoria de leitura nas entidades de prontuário (`auditRead = true`) e listar os campos clínicos em `audit-encrypt-fields`.
7. Criar uma **trilha central** para o que não tem clínica: token recusado, cadastro, suspensão, migration e acesso do operador. Sem texto clínico.
8. Definir quem lê cada trilha. O usuário principal vê só a da clínica dele, e a central é do operador.

**Cuidado.** O campo `eventOrder` recomeça a cada subida da aplicação, segundo o próprio código. Não usar sozinho para ordenar a trilha.

**Como provar**

- [ ] Alterar a empresa 1 nas duas clínicas gera duas cadeias independentes e válidas.
- [ ] Um lote com eventos misturados é gravado nos schemas certos.
- [ ] O texto do prontuário não aparece legível na trilha.

---

## M-14 — Outbox e mensagens

**Hoje.** O Organization grava eventos em `SCOS_OUTBOX_EVENT`, mas não existe o processo que os consome. O `seed_data.sql` registra isso para o tópico `KEYCLOAK_LOGIN_SYNC`.

> 🔴 **Bloqueia a equipe da clínica.** Sem esse processo, o login aprovado pelo usuário principal não é criado no Keycloak, e o funcionário não entra. Essa parte vem junto com a M-24.

**Melhor prática**

- O evento é gravado na mesma transação da mudança, no schema da clínica.
- A clínica vai no cabeçalho da mensagem, preenchida pelo publicador, nunca pelo código de negócio.
- O consumidor autentica **quem publicou**, confere se ele pode agir por aquela clínica, define o contexto e só então processa. O cabeçalho sozinho não prova nada.
- A chave que evita processamento repetido inclui a clínica.

**Como fazer**

1. O publicador percorre as clínicas como na M-11, com limite por clínica, para que uma com fila grande não atrase as demais.
2. Definir o contrato do cabeçalho antes do primeiro consumidor.
3. No tópico do Keycloak, criar ou desativar o usuário **na organização da clínica**. Desligar alguém na A não pode bloquear o acesso dele à B.

**Como provar**

- [ ] Mensagem sem clínica, ou com clínica desconhecida, vai para a fila de falhas.
- [ ] Desligar a pessoa na A mantém o acesso à B.

---

## M-15 — Composição por segmento

**Hoje**

- `@EnableJpaRepositories` e o `EntityManagerFactory` listam só `br.com.sawcunhaos.organization.domain`.
- O `server-fat` usa `@ComponentScan("br.com.sawcunhaos")`, que carrega tudo que estiver no classpath.

**Risco.** As entidades de `psychology` seriam ignoradas. E o `@ComponentScan` amplo ativaria qualquer módulo que entrasse por dependência indireta.

**Melhor prática.** Cada módulo declara o que oferece, e o `boot` escolhe o que entra.

**Como fazer**

1. Cada módulo expõe uma configuração própria (`PsychologyModuleConfiguration`).
2. O `boot` importa as configurações de forma explícita, sem varrer a raiz.
3. Os pacotes de entidades e repositórios vêm dos módulos, por uma lista de contribuições, e não de texto fixo na infraestrutura.
4. O maven-enforcer proíbe o segmento errado em cada `boot`.

**Como provar**

- [ ] O `flow-psi-boot` sobe sem nenhuma classe de `veterinary` no classpath, e vice-versa.

---

## M-16 — CI e regras de arquitetura

**Hoje.** O `AGENTS.md` do Flow registra que não há CI nem ArchUnit. A Foundation tem os dois.

**Melhor prática.** Regra que importa para isolamento é verificada por máquina a cada push.

**Como fazer**

1. Partir do `build.yml` e do módulo `archtest` da Foundation.
2. Regras iniciais:

| Regra | Protege |
|---|---|
| `api` não acessa `domain` | Convenção atual, hoje só em texto |
| Base e comum não dependem de segmento | Arquitetura 3.1 |
| Um segmento não depende de outro | Arquitetura 3.1 |
| Só `tenancy` chama `TenantContext.set` e `clear` | M-01 |
| `JdbcTemplate` e `DataSource` só em infraestrutura | M-02 |
| `CompletableFuture` só com executor explícito | M-12 |
| Texto `scos.<objeto>` proibido em `src/main` | M-03 |

3. O CI compila e testa todos os `boot` a cada mudança na base.

**Como provar**

- [ ] Uma violação proposital de cada regra reprova o build.

---

## M-17 — Testes de isolamento

**Melhor prática**

- Testar com o mesmo tipo de pool e de usuário de banco da produção.
- Usar **IDs iguais** nas duas clínicas. Com `IDENTITY` por schema, a empresa 1 existe em ambas, e um vazamento devolve o dado errado sem dar erro. Testes que esperam só "não encontrado" não pegam isso.
- Todo caso compara o **conteúdo**, não só o status HTTP.
- Usar **três clínicas**. Com duas, passam despercebidos erros de ordem e de laço.
- Tentar também **alterar, excluir e listar**, e não só ler.

**Como fazer**

1. Uma classe base com Testcontainers cria as clínicas A, B e C com os mesmos IDs, logins e CPFs, e nomes diferentes.
2. Pool de uma conexão, para forçar o reuso.
3. Cada endpoint novo entra na suíte. Um teste compara a lista de rotas com a de casos e falha se faltar algum.
4. Um caso de concorrência alterna A e B em paralelo.
5. Um caso restaura a clínica B em outro banco e confere os dados dela **e a ausência** de qualquer dado da A.

---

## M-18 — Guarda e encerramento da clínica

**Hoje.** Não existe regra de guarda nem processo de saída.

**Melhor prática.** O prazo é configuração por país e segmento, nunca número fixo no código. Encerrar é um processo com etapas, não um `DROP SCHEMA`.

**Referência de prazos no Brasil** (validar com jurídico):

| Fonte | Prazo |
|---|---|
| CFP 01/2009 | Mínimo de 5 anos, ampliável por lei ou ordem judicial |
| CFMV 1321/2020 | Mínimo de 5 anos após o último atendimento, mesmo com óbito |
| Lei 13.787/2018 | Mínimo de 20 anos após o último registro para eliminar prontuário de paciente em papel ou digitalizado. A aplicação à psicologia precisa de parecer |

**Como fazer**

1. Situação `OFFBOARDING`: bloquear novos registros, revogar acessos, exportar e manter pelo prazo.
2. Só eliminar depois do prazo, com registro do descarte e sem bloqueio judicial ativo.
3. Descartar a chave de cifragem só quando os backups também vencerem.

**Como provar**

- [ ] Nada é eliminado antes do prazo, nem por comando manual.

---

## M-19 — Entrega do prontuário ao paciente ou tutor

**Melhor prática.** A pessoa recebe o próprio prontuário por um fluxo registrado, sem depender de alguém tirar cópia da tela.

**Como fazer**

1. Registrar pedido, identificação do solicitante, prazo, entrega e comprovante.
2. Prazo configurável. Na veterinária, a CFMV 1653/2025 dá 5 dias úteis, ou até 30 com justificativa escrita.
3. Na psicologia, a nota restrita e o material de teste nunca entram na cópia.
4. Para trocar dados com outros sistemas, usar HL7 FHIR como **formato de integração**, não como modelo interno. Ele também atende veterinária, pela extensão `patient-animal` (espécie, raça e estado reprodutivo).

**Como provar**

- [ ] A cópia gerada não contém nota restrita.
- [ ] Cada entrega deixa registro de quem pediu, quem entregou e quando.

---

## M-20 — Limites por clínica

**Risco.** Uma clínica com importação grande ou erro de integração deixa as outras lentas.

**No porte atual,** com 2 clínicas na mesma instalação, basta o item 3. O resto entra conforme o número crescer.

**Como fazer**

1. Limite de requisições por clínica no gateway.
2. Limite de jobs e mensagens simultâneos por clínica.
3. `statement_timeout` para a aplicação.
4. Métricas por clínica para uso e erros.

**Como provar**

- [ ] Com a A no limite, a B mantém o tempo de resposta.

---

## M-21 — Cifragem com chave por clínica

**Hoje.** A Foundation cifra campos com um segredo por instalação e tem versão de chave.

**Melhor prática.** Usar chave por clínica quando o risco ou a norma pedir. Para prontuário e nota restrita, a recomendação é sim.

**Decidido em 2026-12-22.** A chave mestra fica em um serviço de chaves da nuvem (KMS).

**Como fazer**

1. Uma chave de dados por clínica, cifrada pela chave mestra. O banco guarda só a versão cifrada, e a chave mestra nunca sai do KMS.
   - Apagar a chave mestra exige prazo de espera e uma segunda pessoa ou conta. A aplicação só pode usar, nunca apagar.
   - Garantir a recuperação da chave mestra: réplica em outra região ou material próprio guardado fora da nuvem. Depende do fornecedor escolhido.
   - Com o KMS fora do ar, a chave já aberta continua em memória por tempo curto. Depois disso, o prontuário fica indisponível, mas nunca é gravado sem cifra.
2. Cifrar o texto clínico também na tabela principal, não só na auditoria.
3. Decidir antes como será a busca, porque campo cifrado não pode ser pesquisado por texto.

**Como provar**

- [ ] Um banco restaurado em outro servidor abre o prontuário só com acesso ao KMS.
- [ ] Quem lê o banco diretamente não lê o texto clínico.
- [ ] A chave da A não abre dado da B.

---

## M-22 — Atualizar o Keycloak

> 🟠 **Independe da multi-clínica.**

**Hoje.** O `docker-compose-keycloak.yml` usa a 26.7.3, e o README e o realm citam a 26.6.4. O realm não tem organizações ativadas nem provedor de identidade externo.

**Risco.** A CVE-2026-127227, publicada em dezembro de 2026, permite entrar como outro usuário em realms com **provedor externo** (Google, Microsoft e outros). O Keycloak corrigiu na 26.8.3. A situação da 26.7 não foi definida oficialmente, então convém tratá-la como exposta. O realm do repositório não usa provedor externo, o que tira a condição do ataque, mas isso mudaria ao ativar "Entrar com Google".

**Como fazer**

1. Subir para a 26.8.4 ou mais nova e alinhar compose, README e realm.
2. Conferir se o ambiente que está rodando tem algum provedor externo que não esteja no arquivo do repositório.
3. Só depois ativar organizações e fazer a prova P-02.

**Como provar**

- [ ] A versão em execução é a mesma dos três arquivos.

---

## M-23 — Comando de cadastro da clínica

**Hoje.** Não existe. O sistema supõe uma organização só.

**Detalhe completo:** `20261222_cadastro-de-clinica-e-empresa.md`. Em caso de diferença, vale aquele documento.

**Melhor prática (decisão D9).** Só o operador cadastra clínicas, depois de estudo e conforme a disponibilidade. Não há tela, link nem API pública.

**Como fazer**

1. Um comando à parte, executado no servidor, com credencial de operador. Ele não faz parte da aplicação que atende as clínicas.
2. Entrada: código, nome, segmento, dados da matriz, nome e e-mail do usuário principal e quem aprovou.
3. Antes de criar, conferir o segmento da instalação, o modo (`SHARED` ou `DEDICATED`), o `max-tenants` e se o código está livre.
4. Passos, na ordem da seção 3 do documento de cadastro. Repetir o comando continua de onde parou, sem duplicar.
5. Se falhar, a clínica fica em `PROVISIONING` e ninguém entra nela.
6. Opção de simulação, que mostra o que seria feito sem criar nada.
7. Comandos irmãos: listar, suspender, reativar, trocar o usuário principal e repetir migration.
8. Tudo vai para a trilha central.

**Como provar**

- [ ] Interromper em cada passo e repetir termina com uma clínica completa, sem duplicação.
- [ ] A 11ª clínica é recusada com `max-tenants: 10`, e a segunda é recusada em `DEDICATED`.
- [ ] Nenhuma rota HTTP da aplicação cria clínica.

---

## M-24 — Usuário principal e equipe da clínica

**Definido.** O operador cadastra a clínica e o usuário principal. O usuário principal cadastra a equipe.

**Hoje.** Todo login novo passa por aprovação em até três níveis: supervisor, gerente do departamento e quem tem a permissão `APPROVE_SYSTEM_ACCESS`. Níveis sem pessoa são pulados. Pelo código, só há bloqueio quando alguém decide sobre o **próprio** login. Quem pediu o acesso de outra pessoa pode aprová-lo, se tiver essa permissão.

**O que isso significa na clínica**

- O primeiro usuário não tem quem o aprove. Ele precisa nascer ativo, pelo comando da M-23.
- O perfil dele precisa incluir `APPROVE_SYSTEM_ACCESS`. Sem isso, em uma clínica pequena, nenhum funcionário seria liberado.
- Com esse perfil, ele cadastra e aprova em dois passos. Para clínicas pequenas, vale uma configuração que aprove direto o que ele mesmo cadastrar, mantendo o registro.

**Melhor prática**

- Administrar a clínica **não dá acesso a prontuário**. O acesso vem de ser o profissional responsável, e não de ter um perfil que o próprio usuário principal poderia dar a si mesmo.
- O convite serve uma vez, tem prazo curto, e a pessoa define a própria senha.
- Verificação em duas etapas obrigatória para o usuário principal.

**Como fazer**

1. Criar o perfil padrão "Administrador da clínica", instalado com o catálogo de permissões (M-10).
2. Impedir que ele conceda permissão de operador ou que o último administrador ativo seja desligado.
3. Desligar um funcionário tem efeito na requisição seguinte (M-09).
4. Se o usuário principal sair sem deixar outro, o operador troca pelo comando da M-23, com o pedido registrado.

**Como provar**

- [ ] Uma clínica recém-criada, só com o usuário principal, consegue cadastrar e liberar o primeiro funcionário sem o operador.
- [ ] O usuário principal que der a si mesmo todos os perfis da clínica continua sem ler prontuário de psicologia.
- [ ] O último administrador não pode ser desligado.

---

## M-25 — Acesso de suporte

**Risco.** Quem dá suporte costuma pedir a senha do cliente ou consultar o banco direto. Os dois expõem dado de saúde sem registro.

**Melhor prática.** O suporte não tem acesso permanente. Quando precisar entrar, há motivo, prazo e registro, e a clínica fica sabendo.

**Como fazer**

1. A clínica autoriza na própria tela, por um tempo limitado.
2. O operador entra com a conta dele, nunca com a de um funcionário.
3. Um aviso fica visível na tela durante o acesso.
4. Texto clínico permanece oculto. O suporte vê a estrutura, não o conteúdo.
5. O registro vai para a trilha da clínica e para a central.

**Como provar**

- [ ] Sem autorização ativa, o operador não entra.
- [ ] Vencido o prazo, o acesso cai sozinho.

---

## M-26 — Endereço por clínica

**Decidido.** Cada clínica entra por um subdomínio próprio.

**Melhor prática.** O endereço ajuda a escolher a clínica no login, mas não dá acesso. Quem define a clínica é o token.

**Como fazer**

1. DNS e certificado curinga por instalação.
2. Guardar `SUBDOMAIN` em `SCOS_TENANT`, único, com lista de nomes reservados.
3. Cadastrar no Keycloak o endereço de retorno exato de cada clínica, porque ele não aceita curinga no subdomínio.
4. O back-end compara o endereço com a clínica do token e responde 409 se forem diferentes. É a comparação do passo 6 da M-07.
5. Cookies só do próprio subdomínio, nunca do domínio inteiro.

**Cuidado.** A sessão do Keycloak é uma só, no endereço dele. Subdomínios separam as abas no navegador, mas não dispensam a prova P-02.

**Como provar**

- [ ] Token da A no endereço da B é recusado.
- [ ] Subdomínio desconhecido não revela se a clínica existe.

---

## M-27 — Filial e matriz única

**Decidido.** O usuário principal cadastra as filiais.

**Hoje.** A mesma rota cria matriz e filial. Sem `parentCompanyId`, cria uma matriz.

**Risco.** Quem tem `CREATE_COMPANY` abriria uma segunda matriz e usaria uma clínica como duas, sem passar pelo estudo.

**Como fazer**

1. Uma única matriz por clínica, criada só pelo programa de cadastro.
2. Pela tela, exigir `parentCompanyId`.
3. Índice único parcial no banco para empresa sem matriz.
4. Limite de unidades por clínica *(proposta)*.

**Como provar**

- [ ] Criar empresa sem `parentCompanyId` pela API é recusado.

---

## M-28 — Regras de cadastro para clínica pequena

**Hoje**

- O e-mail do funcionário precisa ser de um único domínio (`EMPLOYEE_EMAIL_DOMAIN`).
- O CNPJ da empresa é obrigatório.
- Os dados iniciais vêm do `seed_data.sql`, feito só para desenvolvimento, que dá todas as permissões a todos os perfis.

**Risco.** Uma clínica que usa Gmail não consegue cadastrar a equipe, e um profissional sem CNPJ não pode ser cliente.

**Como fazer**

1. Domínio de e-mail opcional por clínica.
2. Decidir se a clínica pode ser identificada por CPF.
3. Criar dados iniciais por segmento, com perfis de permissão mínima.

**Como provar**

- [ ] Uma clínica sem domínio próprio cadastra dois funcionários com provedores de e-mail diferentes.
- [ ] O perfil de recepção não tem permissão de prontuário nem de administração.

---

## M-29 — Anexos no S3

**Decidido.** Exames, imagens e documentos ficam em um armazenamento compatível com S3.

**Hoje.** Não existe armazenamento de arquivos no Flow.

**Melhor prática**

- Área separada por clínica e sem acesso público.
- O banco guarda os dados do arquivo e quem pode ver. O S3 guarda só o conteúdo.
- O acesso segue a mesma regra do prontuário a que o arquivo pertence.

**Como fazer**

1. Um bucket por clínica *(proposta)*, criado no cadastro. Com até 10 clínicas é administrável, e facilita exportar e encerrar.
2. O nome do arquivo no S3 é um identificador aleatório. Nome do paciente e nome original ficam só no banco.
3. O bucket vem de `SCOS_TENANT`, nunca do que o front enviou.
4. Download por link assinado, de poucos minutos, gerado depois de conferir a permissão e registrar a leitura.
5. Cifrar com a chave da clínica (M-21). Se o conteúdo for cifrado pela aplicação, o download passa por ela, e o link assinado deixa de servir. Decidir na ideia própria.
6. Limitar tamanho, conferir o tipo pelo conteúdo e verificar vírus antes de liberar.
7. Versionamento ligado e exclusão só pelo prazo de guarda (M-18).

**Como provar**

- [ ] Com o identificador de um arquivo da B, a A recebe 404.
- [ ] O endereço do arquivo sem assinatura é recusado.
- [ ] Um arquivo da psicologia só abre para quem pode ver o prontuário.

---

## M-30 — Backup e restauração

**Decidido.** Uma falha do servidor pode custar no máximo alguns minutos de dados.

**Como fazer**

1. Backup contínuo do PostgreSQL (backup completo mais arquivamento do WAL), com envio ao menos a cada 5 minutos.
2. Cópia fora do servidor e em outra conta, cifrada. A aplicação não consegue apagá-la.
3. Exportação diária de cada clínica, para recuperar uma só.
4. Incluir o banco do **Keycloak**. Sem ele, os dados voltam, mas ninguém entra.
5. Anexos com versionamento e cópia em outro local.
6. Chave mestra recuperável à parte (M-21). Backup sem a chave não abre prontuário.
7. Alerta quando o arquivamento atrasar.
8. Treinar a restauração antes da primeira clínica real e depois a cada mês.

**Cuidado.** O backup contínuo volta a instalação inteira. Para uma clínica só, restaurar em outro banco e copiar o schema. O que ela perdeu depois daquele momento não volta.

**Falta definir.** Em quanto tempo o sistema precisa voltar ao ar. É diferente de quanto dado se pode perder.

**Como provar**

- [ ] Restaurar em um servidor vazio traz dados de, no máximo, 5 minutos antes da falha, e um usuário consegue entrar.
- [ ] Restaurar a clínica A não altera a B.

---

## Decisões que travam mudanças

| Decisão | Trava | Recomendação |
|---|---|---|
| Profissional sem CNPJ | M-28 | Decidir antes de cadastrar a primeira clínica |
| Fornecedores de S3 e KMS | M-21, M-29 | Escolher os dois juntos |
| Tempo para voltar ao ar | M-30 | Definir antes de escolher o servidor |

**Aprovado, mas ainda depende de prova:** D5 e D6 da P-02, e D7 da P-04. Se a prova falhar, a decisão volta para discussão.

**Já decidido em 2026-12-22**

| Decisão | Resultado | Afeta |
|---|---|---|
| D2 | Schema por clínica, com 3 no início e 10 no cenário otimista | M-02, M-05 |
| D9 | Só o operador cadastra clínicas | M-23 |
| D10 | Um papel do banco por clínica | M-06 |
| D11 | Clínica definida por transação | M-02 |
| Equipe | O operador cria o usuário principal, e ele cadastra a equipe | M-24 |
| D5 e D6 | Organização do Keycloak por clínica, no token | M-07, M-14 |
| D7 | View comum com cache e versão de permissões na chave | M-09 |
| D8 | Auditoria por clínica, mais uma trilha central | M-13 |
| D12 | Nota restrita separada do prontuário | M-19, M-21 |
| D13 | Um subdomínio por clínica | M-26 |
| D14 | O usuário principal cadastra as filiais | M-27 |
| D15 | Anexos em armazenamento S3 | M-29 |
| D16 | Chave mestra em KMS da nuvem | M-21 |
| D17 | Perda máxima de alguns minutos de dados | M-30 |
| D18 | Agenda da veterinária compartilhada entre as unidades | Módulo `schedule` |
| D19 | Só Brasil no início | M-18, M-19 |

## Fora do escopo, mas vale conferir

- **TTL padrão do cache.** O valor padrão de `SCOS_CACHE_TTL` é `12000000`, e a Foundation o lê em **segundos**, o que dá cerca de 139 dias. Pode ter sido pensado em milissegundos. O cache de permissões não é afetado, porque tem TTL próprio.

---

## 📎 Referências

- OWASP, Multi-Tenant Security Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html (M-02, M-06, M-07, M-08, M-11, M-13, M-14, M-17)
- OWASP, Web Cache Security Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Web_Cache_Security_Cheat_Sheet.html (M-08)
- Spring, Hibernate multi-tenancy com Spring Data JPA: https://spring.io/blog/2022/07/31/how-to-integrate-hibernates-multitenant-feature-with-spring-data-jpa-in-a-spring-boot-application (M-02)
- PostgreSQL 18, schemas e `search_path`: https://www.postgresql.org/docs/18/ddl-schemas.html (M-02, M-06)
- Micrometer Context Propagation: https://docs.micrometer.io/context-propagation/reference/purpose.html (M-12)
- Hibernate 7.2, configurações de multi-tenancy: https://docs.hibernate.org/orm/7.2/javadocs/org/hibernate/cfg/MultiTenancySettings.html (M-02)
- AWS, matriz de decisão para PostgreSQL multi-tenant: https://docs.aws.amazon.com/prescriptive-guidance/latest/saas-multitenant-managed-postgresql/matrix.html (M-05)
- Microsoft, PostgreSQL multi-tenant: https://learn.microsoft.com/azure/architecture/guide/multitenant/service/postgresql (M-02, M-06)
- Keycloak: https://github.com/keycloak/keycloak/issues/35935, https://github.com/keycloak/keycloak/issues/42836 e https://github.com/keycloak/keycloak/issues/56244 (M-07, M-22)
- CFMV 1321/2020 e 1653/2025: https://www.legisweb.com.br/legislacao/?id=480427 e https://manual.cfmv.gov.br/arquivos/resolucao/1653.pdf (M-18, M-19)
- Lei 13.787/2018: https://planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13787.htm (M-18)
- HL7 FHIR, extensão `patient-animal`: https://www.hl7.org/fhir/extensions/StructureDefinition-patient-animal.html (M-19)

As práticas sem fonte indicada são recomendação de projeto, baseadas na leitura do código.
