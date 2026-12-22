# Avaliação de Skills para o SCOS

**Data**: 2026-12-22  
**Status**: 🔄 Aguardando escolha. Nada foi instalado  
**Relacionado**: `20261222_mudancas-e-melhores-praticas-multi-clinica.md` (itens M-xx)

---

## Resumo

- **Instalar agora:** 4 skills prontas, que ajudam nas primeiras mudanças.
- **Deixar para quando precisar:** outras 4.
- **Criar:** 4 skills próprias. Nenhuma das skills Java clonadas trata multi-tenancy por schema no Hibernate, e não encontrei uma dedicada a Liquibase.

Popularidade vem do skills.sh, consultado em cópias de 20 e 22/12/2026. Instalação mede adoção, não qualidade. Não encontramos avaliações escritas por usuários.

## Lote 1 — instalar agora

| # | Skill | Origem e commit | Ajuda em | Instalações | Licença |
|---|---|---|---|---|---|
| 1 | `spring-boot-testing` | github/awesome-copilot, `skills/spring-boot-testing`, `162f673b` | M-17 | 2,3 mil | MIT |
| 2 | `java-testcontainers` | github/awesome-copilot, `skills/java-testcontainers`, `162f673b` | M-17 | 101 | MIT |
| 3 | `supabase-postgres-best-practices` | supabase/agent-skills, `skills/supabase-postgres-best-practices`, `c9be0e9` | M-06, M-09, M-11 | 526,8 mil | MIT |
| 4 | `java-hibernate-jpa` | github/awesome-copilot, `skills/java-hibernate-jpa`, `162f673b` | M-02, M-09 | 119 | MIT |

As quatro contêm só arquivos Markdown, sem script nem hook.

**Cuidados**

- **1 e 2:** escritas para Spring Boot 4 e Testcontainers 2. Não ensinam teste de isolamento entre clínicas.
- **3:** a separação do projeto é por schema, então a parte de RLS é secundária. A descrição é ampla, e ela deve ser acionada com frequência.
- **4:** prefere `SEQUENCE`, e o projeto usa `IDENTITY`. Não aceitar a troca automaticamente. A sugestão sobre `autocommit` precisa ser testada junto com a M-02.

## Lote 2 — quando a mudança chegar

| Skill | Origem e commit | Quando | Atenção |
|---|---|---|---|
| `securing-apps` | p2-inc/keycloak-skills, `plugins/phasetwo/skills/securing-apps`, `aba6e28` | M-07 | O plugin completo declara um servidor externo (`mcp.phasetwo.io`). A skill irmã `keycloak` usa organizações da Phase Two, incompatíveis com as nativas. Licença CC BY-SA 4.0 |
| `postgres-database-migration` | timescale/pg-aiguide, `skills/postgres-database-migration`, `973ba41` | M-05 | **Tem um erro de sintaxe para PostgreSQL 18**, descrito abaixo. Licença Apache 2.0 |
| `github-actions-hardening` | github/awesome-copilot, `skills/github-actions-hardening`, `162f673b` | M-16 | Só segurança do CI, sem ArchUnit. MIT, 4,1 mil instalações |
| `differential-review` | trailofbits/skills, `plugins/differential-review`, `c8b8821` | Revisão de M-02, M-07, M-08 e M-13 | Exemplos quase todos de Solidity. Pede acesso a escrita e terminal. CC BY-SA 4.0, 14,3 mil instalações |

**Correção na `postgres-database-migration`.** Ela sugere `ALTER COLUMN ... SET NOT NULL NOT VALID` e `VALIDATE NOT NULL ON`, que não existem. O correto no PostgreSQL 18:

```sql
ALTER TABLE orders ADD CONSTRAINT orders_status_nn NOT NULL order_status NOT VALID;
ALTER TABLE orders VALIDATE CONSTRAINT orders_status_nn;
```

## Só se surgir a necessidade

- **Privacidade:** `803-regulations-gdpr` (jabrena/cursor-rules-java, Apache 2.0) e `lgpd` ou `hipaa-compliance` (Sushegaad, MIT). Servem de roteiro de revisão, não de parecer jurídico.
- **Integração clínica:** `fhir-developer` (anthropics/healthcare). Não vimos arquivo de licença na raiz.
- **Contrato gRPC:** `protobuf-grpc-api-review` (awesome-copilot).

## Descartadas

| Skill | Motivo |
|---|---|
| `spring-boot` (SivaLabs) | Boa, mas impõe convenções diferentes das do SCOS. Vale como fonte para a M-16 |
| `dr-jskill` | Cria projeto novo, roda scripts e baixa conteúdo externo |
| `spring-boot-team-harness` | Altera build, CI, hooks e `AGENTS.md` por script |
| `spring-security` (awesome-copilot) | Repete a `securing-apps` |
| `security-review` (Sentry) | Não cobre Java |
| `healthcare-phi-compliance` | Focada em Supabase e TypeScript |

Para ADR e arquitetura, as skills do BMAD já atendem.

## Skills próprias a criar

| Skill | Cobre | Quando |
|---|---|---|
| **`scos-tenancy`** | M-01, M-02, M-03, M-08, M-11 a M-14 | Primeiro, como regras. Exemplos depois da M-02 pronta |
| `scos-tenant-migrations` | M-04, M-05, M-06, M-10 | Depois da P-01 |
| `scos-isolation-tests` | M-17 | Junto com a M-02 |
| `scos-keycloak-org` | M-07, M-14 | Depois da P-02 |

Fechar uma skill antes da prova técnica fixaria um padrão que ainda pode mudar.

## Regras de instalação

1. Copiar **só a pasta da skill**, no commit avaliado, para `.claude/skills/<nome>/`.
2. Ler a pasta inteira antes. Na avaliação, parte das referências foi vista por amostragem.
3. Registrar origem, commit e licença.
4. Evitar o instalador automático e plugins completos, que podem trazer outra versão, servidor externo ou hook.
5. Testar em uma tarefa real antes do lote seguinte.
