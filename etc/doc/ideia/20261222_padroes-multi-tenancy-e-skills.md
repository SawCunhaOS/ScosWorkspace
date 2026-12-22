# Multi-Tenancy: Padrões de Mercado e Skills

**Data**: 2026-12-22  
**Status**: 📚 Pesquisa de apoio. As mudanças aprovadas estão em `20261222_mudancas-e-melhores-praticas-multi-clinica.md`, que vale em caso de diferença  
**Escopo**: multi-tenancy em geral, sem ligação com clínicas nem com Java. A última parte diz o que se aplica ao SCOS

---

## 1. O que o mercado faz

### Três modelos, e a mistura entre eles

| Modelo | Como separa | Quando aparece | Custo |
|---|---|---|---|
| **Pool** | Mesmas tabelas, `tenant_id` + RLS | Padrão da maioria dos SaaS | Menor |
| **Bridge** | Mesma infraestrutura, um schema ou banco por cliente | Número moderado de clientes, exportação ou restauração por cliente | Médio |
| **Silo** | Recurso dedicado por cliente | Contrato, regulação ou cliente muito grande | Maior |

A recomendação da AWS é decidir **por camada**, e não para o sistema todo: aplicação compartilhada, banco separado por cliente e dedicado só para quem o contrato exige.

### Células: a forma de crescer

A Shopify divide a plataforma em *pods*, unidades completas e isoladas, cada uma com vários lojistas. Uma falha fica contida no pod. A empresa relatou ter passado de cem pods sem voltar a ter queda geral grave.

O equivalente no SCOS é a **instalação**. Crescer significa abrir outra instalação, e não aumentar a primeira sem limite.

### Dois planos

- **Plano de controle:** cadastro, planos, situação, versão, cobrança e suporte. É de quem opera.
- **Plano de aplicação:** o produto que o cliente usa.

São sistemas com usuários, permissões e auditoria separados.

---

## 2. Consensos encontrados

1. **O cliente vem da identidade verificada**, nunca de header, URL ou corpo.
2. **O banco também impõe o limite.** Filtro só no código é uma questão de tempo.
3. **O esquecimento falha fechado:** devolve nada ou dá erro.
4. **Contexto por transação (`SET LOCAL`), não por sessão.** Em pool, o que fica na conexão pode passar para o próximo cliente.
5. **O usuário da aplicação não é dono das tabelas** nem tem poder de ignorar as regras.
6. **Os vazamentos ocorrem fora da requisição:** jobs, cache, exportação, busca e relatórios.
7. **O teste precisa provar a negativa:** o cliente A usando o identificador do B tem que ser recusado.
8. **Recurso de outro cliente responde 404**, não 403, para não confirmar que existe.
9. **Limite por cliente**, não só global.
10. **Suporte entrando como o cliente** tem prazo, aviso na tela e auditoria.
11. **Migration em ondas**, com poucos trabalhadores, `lock_timeout`, registro por cliente e retomada.
12. **Medir uso por cliente desde o início**, porque reconstruir depois é impreciso.

---

## 3. A pergunta incômoda: schema por cliente é a escolha certa?

**O mercado não recomenda schema por cliente como padrão.** Das fontes lidas, a maioria indica tabelas compartilhadas com `tenant_id` e RLS.

| Fonte | Posição |
|---|---|
| AWS | Aceita o modelo para número moderado de clientes. Alerta para o catálogo do banco, que pode chegar a dezenas de GB |
| PlanetScale | Em geral não recomenda. Diz que dificilmente passa de algumas centenas de clientes |
| Skills lidas | Quase todas indicam tabela compartilhada. Uma indica schema ou banco separado quando há regulação forte por cliente |

A PlanetScale vende PostgreSQL gerenciado, então tem interesse comercial. Os limites de quantidade citados em blogs variam de cerca de cem a dois mil, sem medição publicada. Servem de alerta, não de número para projeto.

**A crítica mais importante dela é de segurança:** se o mesmo usuário do banco acessa todos os schemas, a separação é organização, e não barreira.

### Comparação para o SCOS

| Critério | Tabela única + RLS | **Schema por cliente** | Banco por cliente |
|---|---|---|---|
| Exportar ou restaurar um cliente | Difícil | Bom | Melhor |
| Cliente exclusivo e compartilhado com o mesmo código | Sim | Sim | Sim |
| Mudança nas tabelas atuais | Todas, com chaves e consultas | Pouca | Pouca |
| Migrations | Uma | Uma por cliente | Uma por cliente |
| Pool de conexões | Um | Um | Um por cliente |
| Milhares de clientes | Sim | Não | Não |
| Barreira imposta pelo banco | RLS | **Só com um papel por cliente** | Conexão |

**Decidido em 2026-12-22: schema por cliente.** Porte de 3 clientes no início (2 de psicologia e 1 de veterinária) e 10 no cenário otimista, bem abaixo da faixa em que as fontes relatam problema. A primeira versão está em `20261222_arquitetura-multi-clinica-e-segmentos.md`, com ondas de migration, limites por cliente e medição adiados.

**Condições recomendadas:**

1. Um papel do banco por cliente (item 4.1).
2. Contexto por transação (item 4.2).
3. Um ponto de atenção de cem clientes por instalação. Chegando perto, abrir outra instalação ou rever o modelo.
4. Executor de migrations com registro e retomada. No início, um cliente por vez. Ondas só com mais clientes.

**Quando trocar para tabela única + RLS:** se a meta passar a milhares de clientes pequenos por instalação, ou se precisar de relatório cruzando clientes. O cadastro só pelo operador, já decidido, afasta esse cenário.

---

## 4. Mudanças propostas no catálogo

### 4.1 M-06: um papel do banco por cliente (🟠 → 🔴)

Hoje o documento deixa o papel por clínica como algo a decidir antes da produção. A proposta é tornar **obrigatório**.

- Cada schema pertence ao migrador, e só o papel daquele cliente tem acesso aos dados.
- O usuário da aplicação não tem acesso direto a schema nenhum. Ele só pode assumir o papel do cliente.
- Consulta com o schema de outro cliente escrito à mão recebe erro de permissão **do banco**.

**Limite.** Quem conseguir executar SQL livre na conexão ainda pode trocar de papel. O papel protege contra erro de programação, não contra injeção de SQL.

### 4.2 M-02: contexto por transação

O modelo atual usa `setSchema`, que vale para a sessão. A proposta é aplicar no início de cada transação:

```sql
SET LOCAL ROLE t_clinica_a_app;
SET LOCAL search_path = t_clinica_a;
```

- No `commit` ou `rollback`, a conexão volta sozinha ao schema vazio.
- Resolve o cuidado já anotado sobre `rollback` com `autoCommit=false`.
- Permite usar PgBouncer em modo `transaction`.
- O nome do papel e do schema vem do cadastro central e é validado, porque esses comandos não aceitam parâmetro.

**Prova nova, P-05:** confirmar em que ponto o Hibernate obtém a conexão e se uma sessão com duas transações reaplica o contexto. Se não reaplicar, a segunda deve falhar, nunca ler outro cliente.

### 4.3 M-05: migrations em ondas

- Primeiro um cliente interno, depois um grupo pequeno, depois os demais.
- De quatro a oito trabalhadores, com `lock_timeout` curto.
- Tabela com alvo, situação, tentativas e último erro.
- A aplicação aceita a versão anterior e a nova durante a passagem.

### 4.4 M-07: resposta para recurso de outro cliente

Manter 403 para clínica suspensa ou login sem acesso, e usar **404** quando o recurso pedido não pertence ao cliente do token.

### 4.5 M-17: três clientes no teste

Dois clientes escondem erros de ordem e de laço. Incluir também tentativa de **alterar, excluir e listar**, além de ler.

### 4.6 Itens novos

| Mudança | Por quê | Situação |
|---|---|---|
| Plano de controle separado | Operador e cliente não podem dividir login, permissão nem auditoria | No catálogo, como M-23 |
| Acesso de suporte | Entrar como o cliente só com motivo, prazo, aviso na tela e auditoria | No catálogo, como M-25 |
| Medição por cliente | Uso, custo e erros por cliente, para achar abuso e definir preço | Adiado pelo porte |
| Endereço por cliente | Definir subdomínio, caminho ou domínio próprio. O endereço escolhe a tela, e o token decide o acesso | No catálogo, como M-26: um subdomínio por clínica |

---

## 5. Skills de multi-tenancy avaliadas

Lidas nos repositórios em 2026-12-22, sem instalar nem executar. "Não vi" significa que não encontrei o número.

| Skill | Origem e commit | Popularidade | Licença | Veredito |
|---|---|---|---|---|
| **`saas-multi-tenancy`** | 05-deepak-patidar/claude-skills, `1235bf3` | Não vi | MIT | **Instalar.** A melhor visão geral |
| **Lente SaaS da AWS** | aws-samples/sample-well-architected-skills-and-steering, `references/lenses/saas`, `e81835b` | Não vi | MIT-0 | **Usar em revisão.** Fonte oficial |
| **`multi-tenant-isolation.md`** | aws/agent-toolkit-for-aws, dentro de `architect-for-startups`, `a3d724c` | Não vi | Apache 2.0 | **Usar como referência.** Excelente em decisão por camada |
| `multi-tenant-architecture` | mblode/agent-skills, `62166b6` | 1,5 mil instalações, 71 estrelas | MIT | **Depois**, para subdomínio e domínio próprio |
| `saas-multi-tenant` | sickn33/antigravity-awesome-skills, `4d26a7e` | Não vi o número da skill. O repositório soma 549,5 mil instalações | MIT e CC BY 4.0 | Não instalar. Boa lista de erros, exemplos em TypeScript |
| `qdrant-multitenancy` | qdrant/skills, `f4baed7` | Não vi | Apache 2.0 | Só se houver busca vetorial |
| `multi-tenant-saas-architecture` | peterbamuhigire/skills-web-dev, `b74b878` | Não vi | MIT | Não instalar. Pede quatro outras skills antes |
| `multi-tenancy` | mwigge/agent-toolkit-bundle, `07f7500` | Não vi | Apache 2.0 | Não instalar. Básica, em Python e TypeScript |
| `ccc-saas` | KevinZai/commander, `1e65471` | Não vi | MIT | **Evitar.** O exemplo de isolamento tem erro grave |

**`saas-multi-tenancy`**
- Um arquivo de texto só, sem scripts.
- Cobre contexto fora da requisição, teste entre clientes, ciclo de vida, limites e acesso de suporte.
- Autor individual e sem sinal de popularidade. Entra pelo conteúdo.
- **Supõe tabela única com `tenant_id`.** Sem ajuste, pode sugerir colunas que o SCOS não terá. Instalar com uma nota no `AGENTS.md`: aqui a separação é por schema e papel.

**Lente SaaS da AWS**
- Seis arquivos, um por pilar. Serve para revisar o desenho, e não para gerar código.
- O repositório indica uma sucessora no pacote oficial, que consulta a documentação na hora.
- Copiar só a pasta da lente. O conjunto completo traz dezenas de arquivos sem uso aqui.

**`ccc-saas`: por que evitar.** O exemplo define o cliente dentro de uma transação, mas executa a consulta pela conexão global, fora dela. A regra do banco não receberia o cliente certo. O filtro de subdomínio também tem uma condição sempre verdadeira, então nunca identifica o cliente.

**Lição geral.** Popularidade não garantiu qualidade: a melhor visão geral veio de um repositório sem destaque.

---

## 6. Skill própria: `scos-tenancy`

Continua fazendo falta. Das skills lidas, as que tratam schema por cliente o fazem em poucas linhas, e nenhuma cobre Hibernate com papel por cliente.

**Conteúdo proposto**

1. Regras fixas: os doze consensos e as decisões do SCOS.
2. Lista de revisão para cada mudança: consulta, cache, job, mensagem, exportação, log e migration.
3. Teste padrão com três clientes.
4. Exemplos em Java, acrescentados depois das provas P-02 e P-05.

Usa a `saas-multi-tenancy` como inspiração, com crédito, e corrige o modelo para schema e papel. **Quando ela existir, a genérica pode sair**, para não haver duas orientações diferentes.

---

## 7. Decisões para você

1. ~~Quantos clientes por instalação?~~ Respondido: 3 no início e 10 no cenário otimista.
2. ~~Aprova papel por cliente e contexto por transação?~~ Aprovado.
3. ~~O cliente terá endereço próprio?~~ Respondido: um subdomínio por clínica.
4. ~~Haverá cadastro por conta própria?~~ Respondido: não. Só o operador cadastra, depois de estudo e conforme a disponibilidade.

---

## 📎 Fontes

- AWS, matriz de decisão para PostgreSQL: https://docs.aws.amazon.com/prescriptive-guidance/latest/saas-multitenant-managed-postgresql/matrix.html
- AWS, SaaS Lens, modelos silo, pool e bridge: https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/silo-pool-and-bridge-models.html
- AWS, plano de controle e cadastro: https://aws.amazon.com/blogs/apn/tenant-onboarding-best-practices-in-saas-with-the-aws-well-architected-saas-lens
- PlanetScale, modelos de tenancy em Postgres: https://planetscale.com/blog/approaches-to-tenancy-in-postgres
- Shopify, arquitetura de pods: https://shopify.engineering/a-pods-architecture-to-allow-shopify-to-scale
- Migrations por schema: https://www.zero-downtime-schema.com/ci-cd-migration-automation/multi-tenant-schema-migrations/rolling-out-migrations-across-schema-per-tenant-databases/
- OWASP, Multi-Tenant Security: https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html
- `SET LOCAL ROLE` e contexto por transação: https://encore.dev/articles/postgres-row-level-security-multi-tenant
- Popularidade da skill da mblode: https://www.skills.sh/mblode/agent-skills/multi-tenant-architecture e https://skillfed.io/mblode/agent-skills/multi-tenant-architecture

Da Shopify, da SaaS Lens e do texto sobre `SET LOCAL ROLE`, usei os trechos devolvidos pela busca, sem abrir a página inteira.
