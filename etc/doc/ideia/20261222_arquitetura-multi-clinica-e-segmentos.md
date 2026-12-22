# Arquitetura Multi-Clínica e Segmentos por Instalação

**Data**: 2026-12-22  
**Status**: 🔄 Em Análise  
**Tipo**: 🏛️ Arquitetura | 🔒 Segurança | 🗄️ Banco de Dados

---

## ⚠️ Princípio SRP — Uma Funcionalidade por Ideia

- **Nome da funcionalidade**: `multi-clinic-segment-architecture`
- **Resumo em uma frase**: Permite que a mesma base do Flow gere um produto por segmento (psicologia, veterinária e outros), com cada instalação atendendo de uma a várias clínicas isoladas por schema.

Este arquivo é a **ideia guarda-chuva da arquitetura**. Ele define as decisões e a ordem. Cada fase da seção 4 vira uma ideia própria antes de ser implementada.

**Fora deste arquivo:**
- Regras de negócio de paciente, agenda, prontuário e recebimento.
- Regras de estoque, vacina, exame e internação.
- Front-end.
- Módulos do provedor de internet. A arquitetura não impede que ele seja mais um segmento.

---

## 1️⃣ Visão

### Problema

O Flow hoje atende uma única organização por instalação:

- Todas as tabelas ficam em um schema só, `scos`.
- CPF do funcionário, e-mail do funcionário, CNPJ e login são únicos no banco inteiro.
- O token diz quem é a pessoa, mas não diz em qual clínica ela está.
- O cache de permissões usa só o login como chave.

Com duas clínicas no mesmo banco, os dados se misturariam, e um profissional que atende nas duas não poderia ser cadastrado na segunda.

### Objetivo

- Um código só, com uma instalação por segmento.
- Uma instalação atende de uma a várias clínicas.
- Uma instalação pode ser exclusiva de uma clínica, por configuração.
- Uma clínica pode ter matriz e filiais.
- Nenhuma clínica acessa dado de outra, em nenhuma camada.

### Vocabulário

| Termo | Significado | No SCOS |
|---|---|---|
| Segmento | Psicologia, veterinária, outros | Módulo Maven próprio e um `boot` |
| Instalação | Um ambiente rodando um segmento | Um deploy, um banco, um realm no Keycloak |
| Clínica | O cliente (tenant) | Um schema no PostgreSQL |
| Unidade | Matriz ou filial da clínica | `SCOS_COMPANY`, com `PARENT_COMPANY_ID` |

```mermaid
graph TD
  subgraph IP["Instalação Psi (compartilhada)"]
    PA["Clínica A"] --> PA1["Matriz"]
    PB["Clínica B"] --> PB1["Matriz"]
    PB1 --> PB2["Filial"]
  end
  subgraph IV["Instalação Vet (exclusiva)"]
    VC["Clínica C"] --> VC1["Matriz"]
    VC1 --> VC2["Filial"]
  end
```

---

## 2️⃣ Requisitos

### Funcionais

- [ ] **RF-01**: Cada segmento gera a própria imagem. A imagem de um segmento não contém classes nem migrations de outro.
- [ ] **RF-02**: A instalação roda em modo `SHARED` (várias clínicas) ou `DEDICATED` (uma só).
- [ ] **RF-03**: Em `DEDICATED`, cadastrar a segunda clínica é recusado pelo back-end.
- [ ] **RF-04**: Cadastrar uma clínica cria schema, tabelas, dados iniciais, organização no Keycloak e o primeiro administrador, sem passo manual.
- [ ] **RF-05**: Uma pessoa pode ter acesso a mais de uma clínica e trabalha em uma por vez.
- [ ] **RF-06**: Suspender uma clínica bloqueia o acesso dela sem afetar as outras.
- [ ] **RF-07**: Cada segmento define o que uma unidade enxerga da outra.
- [ ] **RF-08**: Uma clínica pode ser movida de uma instalação compartilhada para uma exclusiva.
- [ ] **RF-09**: Só o operador cadastra clínicas. O produto não tem tela, link nem API pública para isso.
- [ ] **RF-10**: O cadastro é recusado quando a instalação atinge o máximo de clínicas configurado.

### Não-Funcionais

- [ ] **RNF-01**: **Falha fechada.** Acesso ao banco sem clínica definida gera erro. Nunca existe schema padrão silencioso.
- [ ] **RNF-02**: A clínica vem sempre do token validado. Header, parâmetro ou corpo da requisição não a definem.
- [ ] **RNF-03**: A falha de migration em uma clínica não impede as outras de funcionar.
- [ ] **RNF-04**: Um teste automático prova o isolamento em banco, cache, fila, job e auditoria.
- [ ] **RNF-05**: A instalação exclusiva roda sem Eureka, Kafka nem Config Server.

---

## 3️⃣ Arquitetura

### 3.1 Módulos

```
flow
├── BASE       security, organization, audit, geotemporal, notification, infrastructure
├── TENANCY    tenancy                    (novo: contexto, roteamento, provisionamento)
├── COMUM      customer, schedule, receivable                                    (novos)
├── SEGMENTO   psychology | veterinary                                           (novos)
└── BOOT       flow-psi-boot | flow-vet-boot                                     (novos)
```

```mermaid
graph LR
  PSIB["flow-psi-boot"] --> PSI["psychology"]
  VETB["flow-vet-boot"] --> VET["veterinary"]
  PSI --> COM["comum"]
  VET --> COM
  COM --> BASE["base"]
  BASE --> TEN["tenancy (contexto)"]
```

**Regras de dependência**

1. A base e o comum nunca dependem de um segmento.
2. Um segmento nunca depende de outro.
3. A base não tem `if` por segmento. Onde o comportamento varia, a base ou o comum define uma interface e o segmento a implementa.
4. Tabela da base ou do comum não tem coluna nem chave estrangeira para tabela de segmento.

As regras viram teste com ArchUnit. A Foundation já tem o módulo `archtest`; o Flow ainda não tem nada que as verifique.

**`boot` por segmento.** É a raiz de composição, só com dependências e configuração. O `AGENTS.md` deixa em aberto se o deployável é o `server-fat` ou o `flow-organization-boot`. Nesta proposta, o deployável passa a ser o `boot` do segmento, e o `server-fat` serve de ponto de partida.

### 3.2 Banco de dados

```
banco da instalação
├── scos_central        cadastro das clínicas
├── scos_geotemporal    país, cidade, feriado, CEP (compartilhado, sem dado de clínica)
├── t_<código_a>        organization + comum + segmento + auditoria da clínica A
└── t_<código_b>        organization + comum + segmento + auditoria da clínica B
```

**`scos_central.SCOS_TENANT`**

| Coluna | Uso |
|---|---|
| `TENANT_ID` | Identificador interno (UUID) |
| `CODE` | Código curto, único e imutável |
| `NAME` | Nome da clínica |
| `SCHEMA_NAME` | Schema da clínica, único, gerado pelo sistema |
| `DB_ROLE` | Papel do banco da clínica, único, gerado pelo sistema |
| `SUBDOMAIN` | Endereço da clínica, único |
| `STORAGE_BUCKET` | Área de anexos da clínica no S3 |
| `DATA_KEY_ENCRYPTED` | Chave de cifragem da clínica, cifrada pela chave mestra do KMS |
| `IDP_ORGANIZATION_ID` | Organização correspondente no Keycloak, única |
| `STATUS` | `PROVISIONING`, `ACTIVE`, `SUSPENDED`, `MIGRATION_FAILED`, `OFFBOARDING` |
| `SCHEMA_VERSION` | Última versão aplicada com sucesso |

`SCHEMA_NAME` é sempre lido desta tabela e validado contra um formato fixo. Nunca é montado com texto vindo do usuário.

**O que o schema por clínica resolve sem mexer nas tabelas:** as chaves únicas de CPF, e-mail, CNPJ e login passam a valer por clínica.

### 3.3 Identidade: como o sistema sabe a clínica

- Um realm por instalação e uma **organização do Keycloak por clínica**.
- O front pede o token para uma organização específica (`scope=organization:<alias>`).
- O back-end exige **exatamente uma** organização no token. Nenhuma ou mais de uma é recusada.
- Trocar de clínica significa obter outro token.
- O login nunca usa o escopo genérico `organization`, só `organization:<alias>`.
- O front informa em cada requisição a clínica que está na tela. O back-end **compara** com a do token e recusa se forem diferentes (409). O valor do front nunca escolhe a clínica.

**Por que comparar.** Há um erro relatado no Keycloak (#42836, na 26.3.3): com duas abas em clínicas diferentes, renovar o token pode trazer a organização da outra aba. Sem a comparação, a pessoa gravaria na clínica errada sem perceber. Não confirmei se já foi corrigido.

O acesso depende de duas verificações: o token pertence à organização, **e** existe `SCOS_LOGIN` ativo no schema daquela clínica. Remover só uma já bloqueia.

**Nome de usuário.** O `preferred_username` é único no realm, mas `SCOS_LOGIN` passa a ser por clínica. Se a clínica A já usa `maria`, a clínica B não poderia criar outra `maria`. Proposta: usar o e-mail como nome de usuário no Keycloak e ligar a pessoa ao `SCOS_LOGIN` pelo `sub`, gravado em `EXTERNAL_ID`. Quando o e-mail já existe na instalação, a clínica envia um convite, e a tela não revela que a pessoa trabalha em outro lugar.

### 3.4 Fluxo de uma requisição

```
Front ── Bearer token (organização = clínica A) ──► filtro externo (abre o escopo)
                                                        ▼
                                       Spring Security valida o JWT
                                                        ▼
                              JwtAuthConverter lê a organização do token
                                                        ▼
                    scos_central: organização → clínica ativa → schema (com cache)
                                                        ▼
                               TenantContext = clínica A
                                                        ▼
                   permissões do login, já lidas no schema da clínica A
                                                        ▼
                          use case → Hibernate → conexão no schema A
                                                        ▼
                      filtro externo limpa o TenantContext no finally
```

**A ordem importa.** O `JwtAuthConverter` atual já busca as permissões durante a conversão do token. A clínica precisa ser definida ali, depois da validação do JWT e antes dessa busca. Um filtro anterior leria um token não validado, e um posterior chegaria tarde.

**Conexão**

- Hibernate com `MultiTenantConnectionProvider` e `CurrentTenantIdentifierResolver`, sobre o `ScosDataSource` atual.
- Um pool único. No início de cada transação, a conexão assume o papel e o schema da clínica com `SET LOCAL`. No `commit` ou `rollback`, volta sozinha ao estado sem clínica.
- Cada clínica tem um papel próprio no banco. O usuário da aplicação não acessa schema nenhum diretamente, só pode assumir o papel de uma clínica.
- O `search_path` contém só o schema da clínica. Nenhuma extensão pode ser necessária fora do `pg_catalog`. Hoje só encontrei o uso de `gen_random_uuid()`, que é nativo.
- O nome do papel e do schema vem de `SCOS_TENANT` e é validado, porque esses comandos não aceitam parâmetro.

### 3.5 Tudo que roda fora da requisição

| Ponto | Regra |
|---|---|
| Cache Redis | Toda chave leva a clínica: `<prefixo>:<clínica>:<cache>:<chave>` |
| Idempotência (`jdempotent`) | Mesma regra de chave |
| Job agendado | Percorre as clínicas ativas, uma transação por clínica. Erro em uma não para as outras |
| `@Async` | O contexto é copiado para a thread e limpo no fim |
| Outbox | A tabela fica no schema da clínica. O evento publicado leva a clínica no cabeçalho |
| Auditoria | A clínica é capturada **ao enfileirar**. O consumidor agrupa o lote por clínica antes de gravar |
| gRPC | A clínica vai em metadata assinada ou no próprio token, nunca só no corpo da mensagem |
| Log e métricas | `tenant` no MDC. Em métricas, só se o número de clínicas for pequeno |

### 3.6 Permissões

As views `vw_login_context` e `vw_authority_response` são materializadas, com atualização prevista a cada 30 minutos. Com um schema por clínica, seria um agendamento por clínica, e uma permissão revogada continuaria valendo até a próxima atualização. O cache Redis soma mais 30 minutos a essa espera.

**Proposta:** trocar por views comuns, com o resultado em cache Redis e remoção da chave quando login, perfil ou recurso mudar. O volume por clínica é pequeno, o que torna a view materializada pouco necessária. Validar com `EXPLAIN ANALYZE` antes de decidir.

Os sistemas e recursos (`SCOS_SYSTEM`, `SCOS_RESOURCE`) também ficam no schema de cada clínica. O registro feito na inicialização precisa ocorrer em todas elas e no cadastro de uma nova.

### 3.7 Um processo só

O `flow-security-starter` busca permissões por gRPC. No `boot` por segmento, tudo está no mesmo processo. Proposta: uma implementação local da busca de autoridade para os `boot` de segmento, mantendo a versão gRPC para sistemas externos.

### 3.8 Visibilidade entre unidades

Entre clínicas, a separação é física. Entre matriz e filial, é regra de negócio. O comum define o contrato, e o segmento decide:

```java
public interface RecordVisibilityPolicy {
    VisibilityScope scopeFor(RecordType type, ScosSecurityContext user);
}
```

| Dado | Psicologia | Veterinária |
|---|---|---|
| Cadastro do cliente ou paciente | Todas as unidades | Todas as unidades |
| Agenda | Todas as unidades | Todas as unidades |
| Prontuário | Só o psicólogo responsável, até na mesma unidade | Todas as unidades |
| Nota restrita | Só o autor. Não faz parte do prontuário | Não se aplica |

**Prontuário e nota restrita são dois registros diferentes.** É o padrão nos dois lados:

- **Estados Unidos (HIPAA):** as notas de psicoterapia ficam separadas do prontuário, e o direito de acesso do paciente não as alcança.
- **Brasil (CFP 01/2009):** o paciente tem acesso integral ao prontuário. O que precisa de restrição vai no registro documental, à parte. Material de teste fica em pasta exclusiva do psicólogo.

Consequências:

- "Só o psicólogo responsável" vale para a equipe da clínica. O paciente ou o representante legal recebe o prontuário por um fluxo próprio, com registro da entrega.
- A nota restrita é outra tabela, com permissão e cifragem próprias. Nunca entra na cópia entregue nem em relatório.
- Existe acesso excepcional, com motivo obrigatório, prazo e auditoria.

O filtro é aplicado na consulta, não depois de carregar os dados. Sem uma política registrada, a aplicação não sobe.

### 3.9 Modos de instalação

```yaml
scos:
  installation:
    mode: SHARED     # SHARED | DEDICATED
    max-tenants: 10  # ignorado em DEDICATED, que aceita sempre uma
```

| | `SHARED` | `DEDICATED` |
|---|---|---|
| Clínicas | Várias | Uma |
| Cadastro de outra clínica | Permitido | Recusado |
| Início com mais de uma clínica no cadastro | Normal | Aplicação não sobe |
| Schema por clínica | Sim | Sim |
| Código | O mesmo | O mesmo |

Manter o schema por clínica no modo exclusivo é o que permite mover uma clínica entre instalações.

**Infraestrutura mínima da exclusiva:** aplicação, PostgreSQL, Keycloak e Redis. O cache da Foundation 1.2.0 já aceita Redis simples, sem Sentinel.

### 3.10 Cadastro e atualização de clínicas

O passo a passo completo, com filial e empresa de outro segmento, está em `20261222_cadastro-de-clinica-e-empresa.md`. Aqui fica o resumo.

**Quem cadastra: só o operador (D9).** A clínica entra depois de um estudo, conforme a disponibilidade. Antes de cadastrar, definir:

- segmento e instalação, compartilhada ou exclusiva;
- espaço: número de clínicas, disco e tempo de backup;
- matriz, filiais e quantidade de usuários;
- dados a importar do sistema anterior;
- contrato, prazo de guarda e responsável pela clínica.

O estudo fica fora do sistema. Só a clínica aprovada vira `SCOS_TENANT`, com quem aprovou e a data na trilha central.

O comando roda com credencial própria de operador, que nenhum usuário de clínica possui.

**Quem faz o quê**

| Ação | Operador | Usuário principal da clínica |
|---|---|---|
| Cadastrar, suspender e encerrar clínica | Sim | Não |
| Criar o usuário principal | Sim | Não |
| Substituir o usuário principal | Sim, com pedido registrado | Não |
| Cadastrar filial | Não | Sim |
| Cadastrar e desligar funcionários da clínica | Não | Sim |
| Ver dados clínicos | Não | Só pelas regras da seção 3.8 |

Ser usuário principal não dá acesso a prontuário. Na psicologia, ele continua restrito ao psicólogo responsável.

**Passos do comando** (cada um pode ser repetido sem duplicar nada):

1. Grava `SCOS_TENANT` como `PROVISIONING`.
2. Cria o papel do banco e o schema, com as permissões.
3. Roda as migrations.
4. Cria a chave de cifragem e a área de anexos.
5. Insere os dados iniciais e registra sistemas e permissões.
6. Cria a organização no Keycloak e libera o subdomínio.
7. Cria a matriz e o usuário principal.
8. Confere o isolamento e muda para `ACTIVE`.
9. Envia o convite, para a pessoa definir a própria senha. O operador nunca a conhece.

**Atualização de versão**

- As migrations rodam como etapa separada do deploy, antes de subir a aplicação nova: primeiro `scos_central`, depois cada clínica.
- Se uma clínica falhar, ela fica como `MIGRATION_FAILED` e sem acesso. As outras seguem, e o comando pode ser repetido só para ela.
- Mudança que quebra compatibilidade vai em duas versões: uma adiciona, a seguinte remove.

### 3.11 Decisões técnicas

Todas foram aprovadas em 2026-12-22. D5, D6 e D7 ainda dependem das provas P-02 e P-04.

| # | Decisão | Escolha | Alternativa descartada | Motivo |
|---|---|---|---|---|
| D1 | Separação de segmento | Instalação e `boot` próprios | Todos na mesma instalação | Decisão de produto. Elimina ativação de módulo por cliente |
| D2 | Separação de clínica | Schema por clínica | `tenant_id` em toda tabela | Isola melhor dado de saúde, preserva as chaves únicas e permite exportar uma clínica |
| D3 | Clínica única | Mesmo código, modo `DEDICATED` | Versão single-tenant separada | Evita manter dois caminhos |
| D4 | Unidade | `SCOS_COMPANY` com hierarquia | Um schema por filial | Já existe, e as unidades compartilham dados |
| D5 | Origem da clínica | Organização no token | Header ou subdomínio | O token é assinado e validado |
| D6 | Identidade | Um realm, uma organização por clínica | Um realm por clínica | Permite a mesma pessoa em duas clínicas |
| D7 | Permissões | View comum com cache e versão na chave | View materializada por clínica | Revogação rápida e sem um job por clínica |
| D8 | Auditoria | No schema da clínica, mais uma trilha central para eventos sem clínica | Só schema central com coluna de clínica | Acompanha a clínica na exportação e ainda registra token recusado, cadastro, suspensão, migration e acesso do operador |
| D9 | Cadastro de clínica | Só pelo operador, por comando | Cadastro pelo próprio cliente | Entrada depende de estudo e disponibilidade. Também reduz a superfície de ataque |
| D10 | Barreira no banco | Um papel do banco por clínica | Um usuário único com acesso a todos os schemas | O PostgreSQL recusa a consulta ao schema errado |
| D11 | Clínica na conexão | Definida por transação, com `SET LOCAL` | Definida por sessão, com `setSchema` | A conexão volta limpa sozinha, inclusive em erro |
| D12 | Anotação do psicólogo | Nota restrita separada do prontuário | Tudo no prontuário | O paciente tem acesso ao prontuário |
| D13 | Endereço | Um subdomínio por clínica | Endereço único ou domínio próprio | Identifica a clínica no login sem configurar cada uma à mão |
| D14 | Filial | Cadastrada pelo usuário principal | Só pelo operador | Dá autonomia à clínica. A matriz continua só com o operador |
| D15 | Anexos | Armazenamento S3, com área por clínica | Disco do servidor ou banco | Separação, backup e mudança de servidor mais simples |
| D16 | Chave mestra | KMS da nuvem | Cofre próprio ou segredo no servidor | Uso controlado e registrado, sem manter um cofre |
| D17 | Perda máxima de dados | Alguns minutos | Horas ou um dia | Prontuário não pode ser refeito |
| D18 | Agenda da veterinária | Compartilhada entre as unidades | Separada por unidade | Igual à psicologia |
| D19 | Países | Só Brasil no início | Vários | Uma só regra de guarda e acesso |

**D2 confirmada em 2026-12-22.** Porte inicial de 3 clínicas (2 de psicologia e 1 de veterinária) e 10 no cenário otimista. Nesse tamanho, as desvantagens do schema por clínica (migrations repetidas e catálogo grande) são pequenas.

**Quando rever D2:** se a meta passar de cem clínicas em uma instalação. Cem é um ponto de atenção escolhido com folga, e não um limite técnico: nem AWS nem Microsoft publicam um para PostgreSQL comum. O custo de migrations e do catálogo do PostgreSQL cresce com clínicas × tabelas. A saída pode ser dividir em mais instalações, sem mudar o código.

---

## 4️⃣ Implementação

### O que o código tem hoje

O detalhe de cada mudança, com a melhor prática e o teste, está em `20261222_mudancas-e-melhores-praticas-multi-clinica.md`.

Conferido no `develop` do Flow e na `release/1.2.0` da Foundation, por leitura, sem executar.

| Onde | Situação | O que precisa mudar |
|---|---|---|
| `ScosFlow*LiquibaseConfiguration` (organization, audit, geotemporal) | Usam `MultiTenantSpringLiquibase`, mas **nenhuma define a lista de schemas** | Hoje roda só no `default-schema`. Passar a lista e tirar da subida da aplicação |
| `VwAuthorityResponseRepository`, `CompanyRepository`, `ResourceRepository` | Consultas nativas com `scos.` escrito | Remover o schema fixo |
| `geotemporal/.../checks.yml` | `ALTER TABLE scos.scos_*`, com o schema fixo | Remover o schema fixo |
| `geotemporal/.../checks.yml`, `function.yml` e `triggers.yml` | Citam tabelas e funções do **organization** (company, employee, login) | Parece cópia. Limpar antes de separar os schemas |
| `ScosSecurityService` | Cache `scos:authority:ctx` com chave só pelo login | **Vazaria permissão entre clínicas.** Incluir a clínica |
| `JwtAuthConverter` | Lê só `preferred_username` | Ler a organização e definir a clínica antes de buscar as permissões |
| `ScosDataSourceConfiguration` | `@EnableJpaRepositories` cobre só `organization.domain` | Incluir comum e segmento por composição |
| `LoginApprovalEscalationJob`, `EmployeeReturnFromLeaveJob` | Rodam uma vez, no schema único | Percorrer as clínicas |
| `vw_cront_job_configure.sql` | Remove o job de atualização das views. Não achei no repositório o script que o cria | Confirmar onde é criado. Some se D7 for aceita |
| Raiz do Flow | Sem CI e sem ArchUnit | Criar os dois antes do segundo `boot` |

### Primeira versão: 3 clínicas

```
Instalação Psi (SHARED)          Instalação Vet (DEDICATED)
├── scos_central                 ├── scos_central
├── scos_geotemporal             ├── scos_geotemporal
├── t_psi_a                      └── t_vet_a
└── t_psi_b
```

As duas instalações podem começar no mesmo servidor, com bancos, realms e Redis separados. A veterinária só precisa subir quando o módulo dela existir. A exportação de uma clínica cobre a mudança de servidor depois.

| Entra agora | Entra simples | Fica para depois |
|---|---|---|
| Contexto, roteamento e schema (M-01 a M-05) | Migrations em sequência, uma clínica por vez, com registro e retomada | Ondas e trabalhadores em paralelo |
| Um papel do banco por clínica e contexto por transação (M-02, M-06) | Cadastro de clínica por comando do operador, sem tela | Tela interna de cadastro, só para o operador |
| Clínica no token e nas chaves de cache (M-07, M-08) | Jobs em laço, uma clínica por vez | Limites por clínica (M-20), além de um `statement_timeout` |
| Auditoria por clínica e testes de isolamento (M-13, M-17) | Plano de controle como comandos de operador, com auditoria | Painel de operação, cobrança e medição por cliente |
| Nota restrita, cifragem e anexos (M-21, M-29) | Backup contínuo do banco inteiro, mais exportação diária por clínica (M-30) | PgBouncer, Kafka e Eureka |

**O que não pode ser simplificado pelo tamanho pequeno:** isolamento, papel por clínica, auditoria e cifragem. Com duas clínicas já é possível vazar dado de uma para a outra, e corrigir depois exige mexer em dados reais.

### Fases

**Fase 0: provas técnicas.** Responder antes de construir:

- [ ] **P-01**: As migrations com `sqlFile` (views e funções) criam os objetos no schema da clínica ou no `currentSchema` da URL? São 47 `sqlFile` só no Organization, e o comportamento não foi confirmado em fonte oficial.
- [ ] **P-02**: Com duas abas em clínicas diferentes, cada uma mantém a própria organização **depois de renovar o token** (#42836)? O erro da 26.0.7 ao trocar de organização (#35935) foi corrigido na 26.1.0. Testar na 26.8.4 ou mais nova.
- [ ] **P-03**: Com 10 e com 50 schemas, quanto levam as migrations e a exportação de uma clínica? É só confirmação, com cinco vezes de folga sobre o cenário otimista.
- [ ] **P-04**: View comum atende o tempo de resposta das permissões?
- [ ] **P-05**: Em que ponto o Hibernate obtém a conexão, e uma sessão com duas transações reaplica papel e schema? Se não reaplicar, a segunda precisa falhar, nunca ler outra clínica.

**Fase 1: contexto e roteamento**

- [ ] **T-01**: Módulo `tenancy`, com `TenantContext`, resolver e connection provider, falhando sem clínica.
- [ ] **T-02**: Schema `scos_central` e `SCOS_TENANT`.
- [ ] **T-03**: Remover `scos.` fixo do SQL e do Java.
- [ ] **T-04**: Limpar as migrations do `geotemporal` e mover para schema próprio.

**Fase 2: identidade e isolamento**

- [ ] **T-05**: Organização no token e definição da clínica no `JwtAuthConverter`.
- [ ] **T-06**: Clínica nas chaves de cache e de idempotência.
- [ ] **T-07**: Permissões conforme D7.
- [ ] **T-08**: Jobs, `@Async`, outbox e auditoria com clínica.
- [ ] **T-09**: Suíte de isolamento com duas clínicas.

**Fase 3: operação**

- [ ] **T-10**: Comando de cadastro de clínica, só para o operador.
- [ ] **T-11**: Executor de migrations com repetição por clínica.
- [ ] **T-12**: Modos `SHARED` e `DEDICATED`.
- [ ] **T-13**: Exportar e importar uma clínica.

**Fase 4: segmentos**

- [ ] **T-14**: CI e ArchUnit com as regras de 3.1.
- [ ] **T-15**: `flow-psi-boot`, só com a base.
- [ ] **T-16**: Contrato de visibilidade.
- [ ] **T-17**: Módulos comuns e `psychology`, cada um com a própria ideia.
- [ ] **T-18**: `flow-vet-boot` e `veterinary`.

### Critério de pronto da arquitetura (fim da Fase 3)

Com as clínicas A e B na mesma instalação, usando só o Organization:

1. O mesmo CPF e o mesmo login existem nas duas, com permissões diferentes.
2. Com IDs iguais nas duas, um token da A sempre recebe o conteúdo da A. Para um ID que só existe na B, recebe "não encontrado".
3. O mesmo login entra na A e na B em seguida, e cada resposta traz as permissões certas.
4. Uma consulta sem clínica definida gera erro.
5. O job roda nas duas, mesmo com erro forçado na primeira.
6. A auditoria de cada uma contém só os próprios eventos.
7. A migration quebrada na B não derruba a A.
8. Em `DEDICATED`, cadastrar a segunda clínica é recusado.
9. A clínica B é exportada e funciona em uma instalação nova.
10. O usuário principal de uma clínica não consegue cadastrar outra clínica por nenhum caminho.
11. Uma consulta com o schema da B escrito à mão, durante uma transação da A, é recusada pelo PostgreSQL.

### Riscos e Edge Cases

1. **Contexto não limpo.** Uma thread reutilizada atenderia com a clínica anterior. Mitigação: `finally` obrigatório e teste com requisições alternadas.
2. **SQL nativo com schema escrito.** Ignora o roteamento. Mitigação: verificação no CI que reprova `scos.` em SQL e Java.
3. **Auditoria com texto clínico.** A trilha guarda o registro antes e depois. O segmento precisa listar os campos sensíveis em `audit-encrypt-fields`, porque a lista vazia grava texto legível.
4. **Acesso do operador da instalação.** Quem administra o banco enxerga os schemas. Para prontuário, avaliar cifragem de campo também na tabela principal, com chave por clínica.
5. **Restaurar uma clínica só.** O backup físico (PITR) restaura o banco inteiro. Recuperar uma clínica exige restaurar à parte e copiar o schema.
6. **Exportação não é só o schema.** Inclui usuários e organização no Keycloak, anexos e chaves de cifragem.
7. **Clínica suspensa com token válido.** O status precisa ser verificado a cada requisição, com cache curto e remoção ao suspender.

---

## ❓ Em Aberto

1. **Prontuário quando o psicólogo sai da clínica ou transfere o paciente:** proposta com base no art. 15 do Código de Ética do psicólogo: transferência formal ao substituto, com motivo, data e auditoria; sem substituto, o prontuário fica lacrado até haver um. Validar com o CRP.
2. ~~Quantas clínicas por instalação compartilhada?~~ Respondido: 3 no início e 10 no cenário otimista. D2 confirmada.
3. ~~Agenda da veterinária~~ Respondido: compartilhada (D18).
4. ~~D5 a D8 e a nota restrita~~ Respondido: aprovadas.
5. ~~Anexos~~ Respondido: armazenamento S3 (D15). Falta escolher o fornecedor, junto com o KMS.
6. ~~Em que países vai operar?~~ Respondido: só no Brasil, no início (D19).
7. ~~Quem cadastra os funcionários?~~ Respondido: o operador cadastra a clínica e o usuário principal, e o usuário principal cadastra a equipe.
8. **Profissional sem CNPJ:** poderá ser cadastrado como clínica? Hoje o CNPJ é obrigatório.
9. **Tempo para voltar ao ar** depois de uma falha.
10. **Notificações e importação** dos dados do sistema anterior: cada uma terá a própria ideia.

---

## 📎 Referências

- `etc/doc/Briefing.md`: escopo original (provedor de internet, Fase 1)
- `etc/doc/ideia/20260709_isolamento-permissoes-por-sistema-multi-tenant.md`: separa permissões **por sistema**, não por clínica. As duas ideias são complementares
- `AGENTS.md`: decisão pendente sobre o deployável
- Keycloak, escopo de organização: https://www.keycloak.org/2026/04/org-groups
- Keycloak, erro ao trocar de organização, corrigido na 26.1.0: https://github.com/keycloak/keycloak/issues/35935
- Keycloak, organização muda ao renovar o token: https://github.com/keycloak/keycloak/issues/42836
- AWS, matriz de decisão para PostgreSQL multi-tenant: https://docs.aws.amazon.com/prescriptive-guidance/latest/saas-multitenant-managed-postgresql/matrix.html
- Microsoft, PostgreSQL multi-tenant: https://learn.microsoft.com/azure/architecture/guide/multitenant/service/postgresql
- HHS, notas de psicoterapia na HIPAA: https://www.hhs.gov/hipaa/for-professionals/faq/does-parent-have-right-receive-copy-psychotherapy-notes-about-childs-mental-health-treatment.html
- CFP 01/2009, registro documental: https://www.rj.gov.br/degase/sites/default/files/arquivo_texto/Resolu%C3%A7%C3%A3o%2001%202009%20-%20Registros%20documentais.pdf
- Hibernate, configurações de multi-tenancy: https://docs.hibernate.org/orm/7.2/javadocs/org/hibernate/cfg/MultiTenancySettings.html
