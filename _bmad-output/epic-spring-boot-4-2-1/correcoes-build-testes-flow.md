# Corrigir o build e os testes do SawCunhaOS-Flow

Você está no repositório `SawCunhaOS/SawCunhaOS-Flow`, branch `develop` (validado no commit `1c08e86`).

## Objetivo

Fazer `mvn verify` passar em todos os módulos, sem desligar regra de build e sem pular teste.

## Antes de começar

1. Leia o `AGENTS.md` do repositório e siga as regras dele.
2. Instale no `~/.m2`, nesta ordem, com `mvn clean install -DskipTests`:
   - `sawcunha-open-system-bom`, branch `fix/1.4.4` (gera o `scos-bom` 1.4.4-SNAPSHOT);
   - `SawCunhaOS-Foundation`, branch `release/1.2.0`.
3. Use Java 25, Maven 3.9.12 ou mais novo, e Docker ligado. As portas 5432, 6379, 7080 e 8090 precisam estar livres.
4. Crie uma branch a partir da `develop`. Não faça commit nem push sem a minha autorização.
5. Rode `mvn verify -fae` e confirme os erros abaixo antes de mudar qualquer coisa. Se algum não aparecer, me avise e não aplique a correção dele.

## Decisão que é minha

O `organization-boot` está configurado para Redis Sentinel (porta 26379). O `server-fat` e o `etc/infra/docker-compose-redis.yml` usam Redis simples (porta 6379). Pergunte antes de aplicar a correção 4:

- **A. Redis simples no `organization-boot`**, igual ao `server-fat`. É a opção testada, e está no patch.
- **B. Manter Sentinel** e subir um Sentinel para os testes. Não foi testada. Nesse caso, não altere `bootstrap.yml`, `application.yml` nem `application-dev.yml` na parte do Redis.

## Correções

### 1. Conflitos de versão (`RequireUpperBoundDeps`), no `pom.xml` da raiz

| Dependência | Hoje | Precisa | Quem pede |
|---|---|---|---|
| `com.google.errorprone:error_prone_annotations` | 2.48.0 | 2.50.0 | gRPC 1.83.1 |
| `io.projectreactor:reactor-core` | 3.8.6 | 3.8.7 | `reactor-extra` 3.6.1 |
| `com.squareup.okio:okio` | 3.4.0 | 3.6.0 | `okhttp` 4.12.0 |
| `com.google.protobuf:protobuf-java` | 4.34.2 | 4.35.1 | dependência do `flow-organization-grpc-boot` |

Fixe as quatro no `dependencyManagement` e atualize o comentário que explica o motivo. O `reactor-core` 3.8.6 vem fixado no `pom.xml` da Foundation. Diga se vale corrigir lá depois, mas não altere a Foundation nesta tarefa.

### 2. `container_name` no compose do Redis

Em `etc/infra/docker-compose-redis.yml`, remova `container_name: redis-standalone`. O Testcontainers recusa essa propriedade, e isso derruba os 508 testes do `organization-boot`.

### 3. Namespace obrigatório do `jdempotent`

A Foundation 1.2.0 exige `scos.jdempotent.namespace`. O `server-fat` já define `scos_flow`. O `organization-boot` não define, e o contexto Spring não sobe. Adicione `namespace: scos_organization` no `bootstrap.yml` dele.

### 4. Topologia do Redis no `organization-boot`

Depende da minha resposta acima. Sem ela, 13 testes de idempotência falham com 409 ou 404: o `jdempotent` não acha o Redis e segue sem proteção (fail-open).

### 5. Variáveis dos contêineres de teste

O `ScosOrganizationTestUtil` sobe os composes, mas não informa usuário e senha. Passe com `withEnv`, usando os mesmos valores do `application-test.yml`.

## Só investigar e me relatar

Vi estes pontos por leitura, sem testar. Não corrija sem me perguntar:

- `server-fat/src/main/resources/application.yml` não define `scos.cache.host`, mas o `bootstrap.yml` dele usa essa chave. Fora do perfil `dev`, pode não subir.
- Os `bootstrap.yml` ainda trazem `cryptography.algorithm: md5`. A Foundation migrou para SHA-256. Confirme se a chave ainda é lida.
- Com a opção A, `SCOS_CACHE_MASTER` e `SCOS_CACHE_SENTINELS` dão lugar a `SCOS_CACHE_HOST` no `organization-boot`. Liste o que muda no deploy.

## Restrições

- Não use `-Denforcer.skip`, `-DskipTests` nem `@Disabled` para chegar ao verde.
- Preserve as quebras de linha: `bootstrap.yml` do `organization-boot` usa CRLF.
- Não altere regra de negócio nem o conteúdo dos testes.

## Pronto quando

- `mvn verify -fae` termina com `BUILD SUCCESS`, sem variável de ambiente extra no terminal.
- O total é de 1.193 testes, sem falhas (508 no `organization-boot`).
- Você me mostra o diff, o resumo por correção e as respostas da seção de investigação.

## Patch de referência (opção A)

Foi testado e passou. Use como guia e confira cada trecho. As quebras de linha foram normalizadas para LF, então `git apply` pode falhar no `bootstrap.yml`.

```diff
diff --git a/etc/infra/docker-compose-redis.yml b/etc/infra/docker-compose-redis.yml
index 3edb709..743fac0 100644
--- a/etc/infra/docker-compose-redis.yml
+++ b/etc/infra/docker-compose-redis.yml
@@ -7,7 +7,6 @@ services:
   redis:
     image: redis:8.10.1-alpine
     hostname: redis
-    container_name: redis-standalone
     deploy:
       resources:
         limits:
diff --git a/organization/flow-organization-boot/src/main/resources/application-dev.yml b/organization/flow-organization-boot/src/main/resources/application-dev.yml
index 42647e4..3042359 100644
--- a/organization/flow-organization-boot/src/main/resources/application-dev.yml
+++ b/organization/flow-organization-boot/src/main/resources/application-dev.yml
@@ -50,11 +50,10 @@ scos:
     key-prefix: 'api::'
     time-to-live: 12000000
     timeout: 5000ms
-    port: 26379
+    host: localhost
+    port: 6379
     database: 0
-    master: scos_master
     password: scos#2026
-    sentinels: localhost:26379
   privacy:
     enabled: true
     strict: false
diff --git a/organization/flow-organization-boot/src/main/resources/application.yml b/organization/flow-organization-boot/src/main/resources/application.yml
index 713759a..8affb18 100644
--- a/organization/flow-organization-boot/src/main/resources/application.yml
+++ b/organization/flow-organization-boot/src/main/resources/application.yml
@@ -53,8 +53,7 @@ scos:
     port: ${SCOS_CACHE_PORT}
     database: ${SCOS_CACHE_DATABASE}
     password: ${SCOS_CACHE_PASSWORD}
-    master: ${SCOS_CACHE_MASTER}
-    sentinels: ${SCOS_CACHE_SENTINELS}
+    host: ${SCOS_CACHE_HOST}
   privacy:
     enabled: ${SCOS_PRIVACY_ENABLED}
     strict: ${SCOS_PRIVACY_STRICT}
diff --git a/organization/flow-organization-boot/src/main/resources/bootstrap.yml b/organization/flow-organization-boot/src/main/resources/bootstrap.yml
index 90c4fd3..78058ce 100644
--- a/organization/flow-organization-boot/src/main/resources/bootstrap.yml
+++ b/organization/flow-organization-boot/src/main/resources/bootstrap.yml
@@ -61,9 +61,7 @@ spring:
       port: ${scos.cache.port}
       password: ${scos.cache.password}
       timeout: ${scos.cache.timeout}
-      sentinel:
-        master: ${scos.cache.master}
-        nodes: ${scos.cache.sentinels}
+      host: ${scos.cache.host}
         
   datasource:
     url: ${scos.datasource.url}
@@ -198,6 +196,7 @@ scos:
       default-schema: ${scos.audit.liquibase.default-schema}
   jdempotent:
     enabled: true
+    namespace: scos_organization
     cache:
       redis:
         expirationTimeHour: ${scos.jdempotent.expiration-time-hour}
diff --git a/organization/flow-organization-boot/src/test/java/br/com/sawcunhaos/organization/boot/infrastructure/ScosOrganizationTestUtil.java b/organization/flow-organization-boot/src/test/java/br/com/sawcunhaos/organization/boot/infrastructure/ScosOrganizationTestUtil.java
index ae3abd0..a7dab2c 100644
--- a/organization/flow-organization-boot/src/test/java/br/com/sawcunhaos/organization/boot/infrastructure/ScosOrganizationTestUtil.java
+++ b/organization/flow-organization-boot/src/test/java/br/com/sawcunhaos/organization/boot/infrastructure/ScosOrganizationTestUtil.java
@@ -60,11 +60,20 @@ public class ScosOrganizationTestUtil extends ScosOrganizationWiremockUtil {
 
     protected static final ComposeContainer COMPOSE_CONTAINER_REDIS = new ComposeContainer(
             new File("../../etc/infra/docker-compose-redis.yml")
-    ).withBuild(true);
+    ).withBuild(true)
+            .withEnv("REDIS_PASSWORD", "scos#2026");
 
     protected static final ComposeContainer COMPOSE_CONTAINER_POSTGRESQL = new ComposeContainer(
             new File("../../etc/infra/docker-compose-database.yml")
-    ).withBuild(true);
+    ).withBuild(true)
+            .withEnv("POSTGRES_USER", "scos")
+            .withEnv("POSTGRES_PASSWORD", "scos#2026")
+            .withEnv("POSTGRES_DB", "scos")
+            .withEnv("APP_DB_USER", "scos")
+            .withEnv("APP_DB_PASSWORD", "scos#2026")
+            .withEnv("KC_DB_USER", "keycloak")
+            .withEnv("KC_DB_PASSWORD", "scos#2026")
+            .withEnv("KC_DB_NAME", "keycloak");
 
     static {
         COMPOSE_CONTAINER_REDIS.start();
diff --git a/organization/flow-organization-boot/src/test/resources/application-test.yml b/organization/flow-organization-boot/src/test/resources/application-test.yml
index 089523f..fa70b22 100644
--- a/organization/flow-organization-boot/src/test/resources/application-test.yml
+++ b/organization/flow-organization-boot/src/test/resources/application-test.yml
@@ -61,11 +61,10 @@ scos:
     key-prefix: 'api::'
     time-to-live: 12000000
     timeout: 5000ms
-    port: 26379
+    host: localhost
+    port: 6379
     database: 0
-    master: scos_master
     password: scos#2026
-    sentinels: localhost:26379
   privacy:
     enabled: true
     strict: false
diff --git a/pom.xml b/pom.xml
index e76265f..1637bf4 100644
--- a/pom.xml
+++ b/pom.xml
@@ -122,7 +122,22 @@
             <dependency>
                 <groupId>com.google.errorprone</groupId>
                 <artifactId>error_prone_annotations</artifactId>
-                <version>2.48.0</version>
+                <version>2.50.0</version>
+            </dependency>
+            <dependency>
+                <groupId>io.projectreactor</groupId>
+                <artifactId>reactor-core</artifactId>
+                <version>3.8.7</version>
+            </dependency>
+            <dependency>
+                <groupId>com.squareup.okio</groupId>
+                <artifactId>okio</artifactId>
+                <version>3.6.0</version>
+            </dependency>
+            <dependency>
+                <groupId>com.google.protobuf</groupId>
+                <artifactId>protobuf-java</artifactId>
+                <version>4.35.1</version>
             </dependency>
 
             <dependency>
```
