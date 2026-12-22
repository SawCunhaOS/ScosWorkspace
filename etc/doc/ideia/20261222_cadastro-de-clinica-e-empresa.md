# Cadastro de Clínica e de Outras Empresas

**Data**: 2026-12-22  
**Status**: 🔄 Em Análise  
**Tipo**: ⚙️ Operação | 🔒 Segurança | 🗄️ Banco de Dados  
**Depende de**: `20261222_arquitetura-multi-clinica-e-segmentos.md` (seção 3.10)  
**Detalha**: M-23, M-24 e M-26 a M-28 do catálogo de mudanças

---

## Resumo

- **Nome da funcionalidade**: `clinic-provisioning`
- **Em uma frase**: Só o operador cadastra uma clínica, com um comando no servidor que cria schema, permissões, organização no Keycloak, matriz e usuário principal.
- **Não é outro sistema.** É um programa pequeno, no mesmo repositório do Flow, que executa e encerra.

Este documento descreve a ideia. Nenhum código foi alterado.

---

## 1️⃣ Qual cadastro usar

"Empresa nova" pode significar quatro coisas, e cada uma tem um caminho:

| Situação | Quem faz | Como | Cria schema? |
|---|---|---|---|
| Clínica nova, em um segmento que já existe | Operador | Comando de cadastro | Sim |
| Empresa de outro segmento que já existe (ex.: veterinária) | Operador | O mesmo comando, na instalação daquele segmento | Sim |
| Filial de uma clínica já cadastrada | Usuário principal da clínica | Tela do sistema | Não |
| Empresa de um segmento que ainda não existe | Desenvolvimento, depois operador | Criar o módulo, o `boot` e a instalação. Depois, o comando | Sim |

```mermaid
graph TD
  A["Empresa nova"] --> B{"É unidade de uma clínica já cadastrada?"}
  B -->|Sim| C["Usuário principal cadastra a filial"]
  B -->|Não| D{"O segmento já existe?"}
  D -->|Sim| E{"A instalação tem vaga?"}
  D -->|Não| F["Criar módulo, boot e instalação"]
  F --> G["Operador executa o comando"]
  E -->|Sim| G
  E -->|Não| H["Aumentar o limite, após estudo, ou criar outra instalação"]
  H --> G
```

**O segmento não é escolhido livremente.** Cada instalação tem um só. O comando recebe o segmento apenas para conferir, e recusa se for diferente do da instalação.

**Outro CNPJ do mesmo dono.** Se as unidades vão compartilhar cadastro, é filial. Se os dados precisam ficar separados, é outra clínica.

---

## 2️⃣ Programa de cadastro

### Onde fica

- Módulo novo no Flow, com nome provisório `flow-admin`, sem porta HTTP.
- Usa os mesmos changelogs do Liquibase e as mesmas regras de domínio da aplicação.
- Tem a mesma versão da aplicação instalada. Versão diferente é recusada.
- Roda no servidor, por quem tem acesso de operador.

**Por que separado da aplicação.** Criar schema e papel exige permissão forte no banco e no Keycloak. A aplicação, que fica na internet, nunca deve ter essa permissão.

### Comandos

| Comando | Faz |
|---|---|
| `clinica criar` | Cadastra uma clínica |
| `clinica criar --simular` | Confere tudo e mostra o que faria, sem criar |
| `clinica listar` | Mostra clínicas, situação e versão |
| `clinica continuar` | Retoma um cadastro interrompido |
| `clinica suspender` e `reativar` | Bloqueia e libera o acesso |
| `clinica reenviar-convite` | Gera um convite novo |
| `clinica trocar-principal` | Troca o usuário principal, com o pedido registrado |
| `clinica migrar` | Repete a migration de uma clínica |

### Dados de entrada

```yaml
clinica:
  codigo: psi_a              # vira t_psi_a no banco; não muda depois
  subdominio: clinica-a      # clinica-a.<domínio da instalação>
  segmento: PSYCHOLOGY       # só para conferência
matriz:
  nome: Clínica A LTDA
  nome-tratamento: Clínica A
  cnpj: "<14 caracteres>"
  data-fundacao: 2020-01-01
  ramo-de-atividade: Psicologia
  fuso: America/Fortaleza
usuario-principal:
  nome: Maria Exemplo
  cpf: "<11 dígitos>"
  email: maria@exemplo.com
  data-nascimento: 1985-05-10
aprovacao:
  aprovado-por: <operador>
  data: 2026-12-22
  max-unidades: 3            # proposta; ver seção 4
```

O arquivo contém dado pessoal. Ele não vai para o Git nem para o log, e é apagado depois do cadastro.

`codigo` e `subdominio` são campos separados porque `_` serve para o banco, mas não é válido em nome de site. Nomes como `www`, `api`, `auth` e `admin` são reservados.

### Credenciais do programa

| Onde | Permissão |
|---|---|
| PostgreSQL | `scos_migrator`: cria papel e schema, **sem ser superusuário** |
| Keycloak | Conta de serviço que gerencia organizações, usuários e o client do front |
| Armazenamento S3 | Criar a área da clínica |
| Serviço de chaves (KMS) | Gerar a chave da clínica. Não pode apagar a chave mestra |

Nenhuma delas é entregue à aplicação.

---

## 3️⃣ Cadastro da clínica, passo a passo

| # | Passo | Se repetir |
|---|---|---|
| 0 | **Conferir** segmento, modo, `max-tenants`, código, subdomínio, dados e serviços no ar | Confere de novo |
| 1 | Gravar `SCOS_TENANT` como `PROVISIONING` e registrar na trilha central | Usa a linha existente |
| 2 | Criar os papéis `t_<código>_app` e `t_<código>_audit`, o schema e as permissões | Pula o que existe |
| 3 | Rodar as migrations no schema | O Liquibase pula as já aplicadas |
| 4 | Tirar do papel da aplicação o acesso à trilha | Mesmo resultado |
| 5 | Gerar a chave de cifragem no KMS e guardar só a versão cifrada | Mantém a existente. **Nunca gera outra** |
| 6 | Criar a área de anexos no S3 | Pula se existir |
| 7 | Gravar os dados iniciais e o catálogo de permissões | Atualiza pelo código |
| 8 | Criar a organização no Keycloak e liberar o endereço da clínica no client do front | Busca antes de criar |
| 9 | Criar a matriz | Busca pelo CNPJ |
| 10 | Criar o usuário principal no Keycloak, sem senha, e incluí-lo na organização | Busca pelo e-mail |
| 11 | Criar o funcionário e o login, já `ACTIVE`, ligado ao Keycloak pelo `sub` | Busca pelo `sub` |
| 12 | **Conferir** a clínica: lê os próprios dados e é recusada ao tentar ler outra | Confere de novo |
| 13 | Mudar para `ACTIVE` e registrar na trilha central | Sem efeito |
| 14 | Enviar o convite | Reenvio por comando próprio |

O convite é o último passo. Assim, ninguém recebe acesso a uma clínica incompleta.

```mermaid
sequenceDiagram
  participant O as Operador
  participant P as flow-admin
  participant B as PostgreSQL
  participant S as KMS e S3
  participant K as Keycloak
  participant U as Usuário principal
  O->>P: clinica criar --simular
  P-->>O: o que será criado
  O->>P: clinica criar
  P->>B: registro PROVISIONING, papéis, schema e tabelas
  P->>S: chave e área de anexos
  P->>B: dados iniciais e matriz
  P->>K: organização, endereço e usuário
  P->>B: funcionário e login ativo
  P->>B: confere isolamento e muda para ACTIVE
  P->>K: pede o envio do convite
  K-->>U: e-mail para definir a senha
```

### Se falhar

- A clínica continua em `PROVISIONING`, e ninguém entra.
- O programa mostra o passo e o motivo. `clinica continuar` retoma dali.
- Nada é desfeito sozinho. Apagar um cadastro incompleto é outro comando, com confirmação, e só vale para clínica que nunca ficou `ACTIVE`.

### Usuário principal que já existe

Uma pessoa pode trabalhar em duas clínicas da mesma instalação. Se o e-mail já existir no Keycloak:

- usar a mesma conta e incluir a pessoa na nova organização;
- criar funcionário e login só no schema da nova clínica;
- **não mexer na senha**. Ela recebe um aviso, e não um convite para definir senha;
- avisar o operador que a conta já existia, para ele confirmar que é a mesma pessoa.

### Dados iniciais

O `seed_data.sql` atual **não serve para clínica**:

- é manual e feito para desenvolvimento;
- cita `scos.` fixo;
- cria uma empresa de exemplo;
- vincula **todas** as permissões a **todos** os perfis.

É preciso um conjunto próprio, por segmento, com:

- naturezas jurídicas, CNAEs, tipos de endereço e contato e motivos;
- tópico `KEYCLOAK_LOGIN_SYNC`, sem o qual a aprovação de login falha;
- configurações da clínica;
- um departamento e um cargo "Administração", porque todo funcionário exige cargo;
- perfil "Administrador da clínica", com `APPROVE_SYSTEM_ACCESS`;
- perfis do segmento, como psicólogo, veterinário e recepção.

### Endereço da clínica

- Cada clínica tem o próprio subdomínio. Um DNS curinga e um certificado curinga evitam configurar o servidor a cada cadastro.
- O Keycloak não aceita curinga no meio do endereço de retorno do login. Por isso o passo 8 cadastra o endereço exato de cada clínica.
- O front descobre pelo subdomínio qual organização pedir no login.
- **O subdomínio não dá acesso.** A clínica continua vindo do token. O back-end compara os dois e recusa se forem diferentes.
- Subdomínio desconhecido mostra uma página genérica, sem dizer se a clínica existe.

---

## 4️⃣ Filial

**Decidido em 2026-12-22:** o usuário principal cadastra as filiais, sem passar pelo operador.

- Não cria schema, organização nem endereço. É uma linha em `SCOS_COMPANY` ligada à matriz.
- A rota já existe no Organization.

**O que precisa mudar.** A mesma rota cria matriz e filial: sem `parentCompanyId`, cria uma **matriz**. Quem tiver `CREATE_COMPANY` poderia criar uma segunda matriz e usar uma clínica como se fossem duas, sem passar pelo estudo.

1. Permitir uma única matriz por clínica, criada só pelo programa de cadastro.
2. Pela tela, exigir `parentCompanyId`.
3. Garantir também no banco, com índice único parcial para empresa sem matriz.

**Proposta: limite de unidades.** Como a entrada depende de disponibilidade, gravar em `SCOS_TENANT` um `max-unidades` combinado no estudo. Abaixo dele, a clínica abre filiais sozinha. Acima, o operador aumenta.

---

## 5️⃣ Equipe da clínica

1. O usuário principal cadastra o funcionário e o login.
2. O login nasce como `PENDING_APPROVAL`.
3. Ele aprova, porque tem `APPROVE_SYSTEM_ACCESS`.
4. O sistema cria a pessoa no Keycloak e na organização da clínica, e envia o convite.

> 🔴 **O passo 4 ainda não existe.** A aprovação grava o evento `KEYCLOAK_LOGIN_SYNC` no outbox, mas não há quem o processe. O próprio `seed_data.sql` registra que o processo não foi feito. Sem ele, o funcionário é aprovado e não consegue entrar. Precisa entrar na primeira versão (M-14).

---

## 6️⃣ Empresa de outro segmento

**Segmento que já existe.** Mesmo comando e mesmos passos. Mudam os dados iniciais, os perfis e as tabelas do segmento.

**Segmento que ainda não existe:**

1. Escrever a ideia do segmento, com as regras e a norma da profissão.
2. Criar o módulo do segmento, que depende do comum e da base, nunca de outro segmento.
3. Definir a visibilidade entre unidades. Sem ela, a aplicação não sobe.
4. Definir perfis, permissões e dados iniciais.
5. Criar o `boot` do segmento.
6. Preparar a instalação: banco, realm, Redis, S3, chave mestra, domínio e backup.
7. Escolher `SHARED` ou `DEDICATED` e o `max-tenants`.
8. Cadastrar a primeira empresa com o comando.

Os passos 1 a 7 acontecem uma vez por segmento. Daí em diante, só o 8.

---

## 7️⃣ O que o código atual impede

Conferido no `develop` do Flow, por leitura.

| Hoje | Problema para clínica | Mudança |
|---|---|---|
| Só aceita e-mail de **um** domínio (`EMPLOYEE_EMAIL_DOMAIN`) | Clínica pequena costuma usar Gmail ou e-mails variados. O cadastro seria recusado | Tornar a regra opcional por clínica |
| CNPJ é obrigatório na empresa | Psicólogo ou veterinário que atende como pessoa física não teria como ser cadastrado | Decidir (seção 9) |
| Login sempre nasce `PENDING_APPROVAL` | O primeiro usuário não tem quem o aprove | Criação já ativa, só pelo programa |
| Funcionário exige cargo, nascimento, admissão e tipo de contrato | Sócio ou autônomo não tem admissão nem contrato CLT | Conferir se os tipos atuais atendem |
| A rota de empresa cria matriz | Ver seção 4 | Uma matriz por clínica |
| Nada processa o `KEYCLOAK_LOGIN_SYNC` | Funcionário aprovado não entra | M-14 |

---

## 8️⃣ O que já foi testado

Em um PostgreSQL 19 de teste (PGlite), com duas clínicas e só com SQL:

| Caso | Resultado |
|---|---|
| Criar papéis e schemas **sem ser superusuário** (`CREATEROLE` e `CREATE` no banco) | Funcionou |
| Repetir a criação da clínica A | Sem erro |
| Papel da A ler a clínica B | Recusado |
| Papel da aplicação ler ou gravar na trilha | Recusado |
| Papel da auditoria incluir na trilha | Funcionou |
| Papel da auditoria alterar, apagar ou ler a empresa | Recusado |
| Aplicação criar schema, criar papel ou assumir o papel da auditoria | Recusado |

**Não testado:** PostgreSQL 18, Liquibase, Keycloak, S3, KMS e o programa em si, que não existe.

### Critérios de aceite

- [ ] Interromper em cada passo e continuar termina com uma clínica completa, sem duplicação.
- [ ] A simulação não cria nada em nenhum dos serviços.
- [ ] Código, subdomínio ou CNPJ de matriz repetido é recusado antes do passo 1.
- [ ] Segmento diferente do da instalação é recusado.
- [ ] Acima do `max-tenants`, ou na segunda clínica de uma `DEDICATED`, o cadastro é recusado.
- [ ] O operador nunca vê a senha do usuário principal.
- [ ] O usuário principal entra, cadastra e libera um funcionário, que consegue entrar, sem o operador.
- [ ] Pela tela, ninguém cria uma segunda matriz nem outra clínica.
- [ ] Entrar pelo subdomínio da B com um token da A é recusado.
- [ ] Continuar um cadastro nunca troca a chave de cifragem.

---

## 9️⃣ Em aberto

1. **Profissional sem CNPJ:** aceitar CPF como identificação da clínica ou atender só quem tem CNPJ?
2. **Limite de unidades:** aprovar o `max-unidades`?
3. **Aprovação da equipe:** manter dois passos (cadastrar e aprovar) ou aprovar direto o que o usuário principal cadastrar?
4. **Domínio do sistema** e fornecedores de S3 e KMS.
5. **Validade do convite:** proposta de 72 horas, com reenvio pelo operador.

---

## 📎 Referências

- Keycloak, endereço exato por subdomínio: https://forum.keycloak.org/t/wildcard-prefix-for-subdomains/23199 e https://forum.keycloak.org/t/using-keycloak-for-a-multi-tenant-app-that-uses-subdomains-for-its-tenants/5379
- Código: `CompanyServiceBean`, `EmployeeServiceBean`, `LoginServiceBean`, `LoginApprovalRequestServiceBean`, `etc/api/organization/ScosOrganization_Company.yml` e `etc/database/organization/seed_data.sql`
