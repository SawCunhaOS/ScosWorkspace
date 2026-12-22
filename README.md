# SCOS Workspace

![License](https://img.shields.io/badge/License-Apache%202.0-yellowgreen)
![Ecossistema](https://img.shields.io/badge/Ecossistema-SawCunhaOS-blue)

Workspace que agrupa os repositórios Git independentes do ecossistema **SCOS**
(SawCunha Open System) lado a lado, e hospeda a instalação compartilhada das
ferramentas de IA (skills do Claude Code, BMAD Method) usadas para trabalhar
neles. Este próprio diretório é um repositório Git (`SawCunhaOS/ScosWorkspace`),
mas os três repositórios de produto abaixo dele **não são submódulos** — são
clones comuns, cada um com seu próprio remote, branch e histórico, ignorados
por este repo.

## Visão geral

O ecossistema SCOS é dividido em três repositórios com uma cadeia de
dependência estrita — `bom → Foundation → Flow` — e este workspace existe por
dois motivos:

1. **Ponto de trabalho único** para quem desenvolve nos três ao mesmo tempo,
   sem precisar navegar entre clones separados.
2. **Instalação central de ferramental de IA** — skills do Claude Code e o
   framework [BMAD Method](https://github.com/bmad-code-org) ficam instalados
   aqui uma vez (`.claude/`, `_bmad/`) e são usados através dos três repos, em
   vez de duplicados em cada um.

Não há build agregador aqui: não existe `pom.xml` na raiz. Cada comando Maven
roda de dentro do repo relevante (`cd SawCunhaOS-Foundation && mvn ...`).

## Estrutura

```mermaid
graph TD
    subgraph WS["SCOS/  —  repo git próprio (SawCunhaOS/ScosWorkspace)"]
        CLAUDE[".claude/skills/<br/>39 skills — 3 do scos-map + 36 do BMAD"]
        BMADDIR["_bmad/<br/>instalação BMAD Method v7.2.1<br/>(core-tools, method, tea)"]
        OUT["_bmad-output/<br/>artefatos gerados, uma pasta<br/>initiative-* por projeto"]
        WSMAP[".scos-map/workspace.json<br/>índice agregado + conflitos entre repos"]
    end

    subgraph BOM["sawcunha-open-system-bom/<br/>repo git próprio"]
        BOMMAP[".scos-map/index.json"]
    end
    subgraph FOUND["SawCunhaOS-Foundation/<br/>repo git próprio"]
        FMAP[".scos-map/index.json"]
    end
    subgraph FLOW["SawCunhaOS-Flow/<br/>repo git próprio — o produto"]
        LMAP[".scos-map/index.json"]
    end

    WSMAP -.aponta para.-> BOMMAP
    WSMAP -.aponta para.-> FMAP
    WSMAP -.aponta para.-> LMAP

    BOM -->|BOM de versões, import scope| FOUND
    FOUND -->|scos-foundation -SNAPSHOT via ~/.m2| FLOW
```

| Diretório | É rastreado por este repo? | Conteúdo |
|---|---|---|
| `.claude/skills/` | sim | Skills do Claude Code: 3 do `scos-map` + 36 do BMAD Method |
| `_bmad/` | sim | Instalação do BMAD Method v7.2.1 (módulos `core-tools`, `method`, `tea`) |
| `_bmad-output/` | sim | Artefatos do BMAD, uma pasta `initiative-<slug>/` por projeto (PRD, arquitetura, `tickets/` com epics e stories, `archive-v6/`), mais `backlog/` e `archive/`. Os repos de produto não guardam artefatos BMAD |
| `.scos-map/` | sim | Índice estrutural agregado do workspace — ver seção dedicada abaixo |
| `sawcunha-open-system-bom/` | **não** (repo próprio) | BOM de versões |
| `SawCunhaOS-Foundation/` | **não** (repo próprio) | Biblioteca fundacional Java |
| `SawCunhaOS-Flow/` | **não** (repo próprio) | Produto — motor de identidade/organização de um ISP |

## Os trabalhos

| Repositório | GitHub | O que é |
|---|---|---|
| `sawcunha-open-system-bom/` | `SawCunhaOS/sawcunha-open-system-bom` | BOM (`packaging=pom`, sem código) — alinha versões de dependência e convenções de build para todo o ecossistema |
| `SawCunhaOS-Foundation/` | `SawCunhaOS/SawCunhaOS-Foundation` | Biblioteca fundacional Java: auditoria, privacidade/masking LGPD, tratamento de exceção RFC 9457, idempotência, cache, utils |
| `SawCunhaOS-Flow/` | `SawCunhaOS/SawCunhaOS-Flow` (artifactId `flow`) | O produto: motor de identidade/organização/governança de acesso de um ISP. Módulo ativo: `organization` |

Detalhe de arquitetura, convenções e estado de sprint de cada um está no
`README.md` do próprio repo — não duplicado aqui (ver `CLAUDE.md` deste
workspace).

## Ferramentas de IA instaladas aqui

- **Claude Code skills** (`.claude/skills/`) — 39 skills: 36 do BMAD Method e 3
  deste workspace (`scos-map`, `scos-map-build` e `scos-query`, ver abaixo).
- **BMAD Method** (`_bmad/`) — v7.2.1, com os módulos `core-tools`, `method` e
  `tea` (Test Architect). Comece pela skill `bmad`. A configuração do time fica em
  `_bmad/custom/`; as versões das skills, em `skills-lock.json`. Para atualizar:
  `npx bmad-method update`.
- **Saída do BMAD** (`_bmad-output/initiative-<slug>/`) — PRD, arquitetura, epics
  e stories de cada projeto. Só o workspace guarda artefatos BMAD; os antigos do
  Flow estão no histórico git dele
  (`git -C SawCunhaOS-Flow show e56929b^:_bmad-output/<arquivo>`).

## Foco: a skill `scos-map`

`scos-map` (`ferramentas/scos-map/`, acionado pelas skills `scos-query` e
`scos-map-build`) é o ponto focal deste workspace: um
**índice estrutural de repositório**, não um grafo de código nem substituto
da leitura do código-fonte. Ele responde "onde mora o quê, com que
configuração, com quais dependências e versões, e como os módulos se
relacionam" sem que um agente de IA precise ler o repositório inteiro para
descobrir isso — e é o único mecanismo deste workspace capaz de comparar
versões de biblioteca **entre** os três repositórios ao mesmo tempo.

### Por que existe

Perguntas sobre organização de código ("onde fica a config de X", "quem usa
essa dependência", "existe ciclo entre esses pacotes") custam caro em tokens
se resolvidas lendo código-fonte bruto. `scos-map` pré-computa esses fatos
uma vez, em arquivos JSON pequenos e versionados por módulo, e um agente só
abre o fato específico que a pergunta exige.

### Como funciona — pipeline em tiers

```mermaid
flowchart LR
    A["scos-map.py workspace ."] --> B{"raiz tem 1 projeto<br/>ou vários lado a lado?"}
    B -->|1 projeto| C["scan ."]
    B -->|vários| D["um scan por projeto"]

    D --> E["Tier 1 — segundos, sem build<br/>layout · config · deps · docs"]
    E -->|"--tier 2<br/>precisa target/classes"| F["Tier 2 — bytecode<br/>ciclos · deps não usadas/não declaradas"]
    F -->|"--tier 3<br/>precisa java-callgraph.jar"| G["Tier 3 — callgraph<br/>método chama método"]

    D --> H["workspace.json<br/>agrega o index.json de cada projeto"]
    H --> I["conflitos_de_versao_cruzados<br/>+ achados globais<br/>(único fato que nenhum mapa individual vê)"]
```

- **Tier 1** (padrão, `scan .`) — layout, config, dependências declaradas e
  docs. Roda sempre, em segundos, sem compilar nada. Cobre a maioria das
  perguntas de navegação.
- **Tier 2** (`--tier 2`) — exige `target/classes` compilado; o script
  **nunca compila sozinho**. Lê bytecode para achar ciclos entre pacotes,
  dependência usada mas não declarada no `pom.xml`, e dependência declarada
  mas não usada.
- **Tier 3** (`--tier 3 --callgraph-jar <path>`) — grafo método-a-método via
  `java-callgraph`. Só sob pedido explícito.

Cada fato carrega seu próprio nível de confiança (`alta`, `resolvida`,
`declarada`, `media`, `heurística`) e estado de frescor (`fresco` /
`obsoleto` — obsoleto significa que o fonte mudou depois do fato ser gerado).

### Saída no disco

```
<projeto>/.scos-map/
├── index.json              # único arquivo que precisa ser lido sempre
├── files.tsv                # tabela de arquivos (path, módulo, tipo, churn 90d...) — consultar com grep/awk, não carregar inteiro
└── facts/
    ├── _reactor.json         # módulos do reator, fronteiras, conflitos de versão internos
    └── <módulo>/
        ├── layout.json
        ├── config.json
        ├── deps.json
        ├── docs.json
        ├── bytecode.json     # tier 2
        └── callgraph.json    # tier 3

SCOS/.scos-map/
└── workspace.json           # agrega o index.json de cada projeto + conflitos_de_versao_cruzados + achados globais
```

Em modo workspace, o roteiro é sempre: ler `workspace.json` primeiro, escolher
o projeto relevante em `projetos[]`, abrir só o `index.json` dele, e dentro
dele abrir só os fatos que a pergunta exige — nunca todos de uma vez.

### Resultado atual deste workspace

Última geração: `2026-12-22T18:55:09Z` (`scos-map workspace . --tier 2 --compile --full`).
Regenere com `scos-map.py workspace . --only <projeto>` sempre que um projeto
mudar significativamente — um fato "obsoleto" ainda responde, mas avisa que as
fontes mudaram desde que foi gerado.

| Projeto | Arquivos | Fontes → Mapa | Redução | Tempo |
|---|---:|---|---:|---:|
| `SawCunhaOS-Flow` | 957 | 4,2 MB → 1,0 MB | 4,1× | 232,6 s |
| `SawCunhaOS-Foundation` | 455 | 1,8 MB → 375 KB | 5,0× | 180,7 s |
| `sawcunha-open-system-bom` | 26 | 93 KB → 17 KB | 5,6× | 5,3 s |
| **Total** | **1438** | — | — | — |

**Conflitos de versão cruzados** (só visíveis comparando os três repos ao
mesmo tempo — nenhum `index.json` individual enxerga isso sozinho):

| Biblioteca | Versões |
|---|---|
| `org.jetbrains:annotations` | `13.0` em 8 módulos do Flow; `17.0.0` em `flow-organization-boot` e em `jdempotent`, da Foundation |
| `org.springframework.kafka:spring-kafka-bom` | `4.1.1` no Flow; `4.1.0` na BOM |

**Outros achados** (até o tier 2; o callgraph não rodou, por falta do
`java-callgraph.jar`):

- 2 ciclos de pacotes: `flow-organization-domain`, entre sete pacotes `internal`,
  e `SawCunhaOS-Foundation/jdempotent`, entre `redis.configuration` e
  `redis.repository`.
- 29 dependências declaradas e não usadas (predominantemente em
  `SawCunhaOS-Flow/infrastructure` e `SawCunhaOS-Flow/security/flow-security-starter`).
- 0 dependências usadas e não declaradas.
- 29 pontos de entrada, 208 lacunas de análise mapeadas.

### Comandos essenciais

```bash
python3 ferramentas/scos-map/scos-map.py status .          # já existe mapa? o que está obsoleto?
python3 ferramentas/scos-map/scos-map.py workspace .       # (re)gera o mapa dos 3 projetos + conflitos cruzados
python3 ferramentas/scos-map/scos-map.py workspace . --only SawCunhaOS-Foundation   # reprocessa só um projeto
python3 ferramentas/scos-map/scos-map.py workspace . --all # tier 3 completo, compila e usa Maven online
python3 ferramentas/scos-map/scos-map-query.py --help       # consulta: 13 subcomandos, um por tipo de pergunta
```

Para perguntas, use a skill `scos-query`, que chama o `scos-map-query.py`. Regras de uso: nunca ler todos os fatos "para
ter o quadro completo"; respeitar o nível de confiança de cada fato;
`metodos_sem_chamador` do callgraph **não** é lista de código morto
(endpoints HTTP, `@Scheduled` e `@EventListener` nunca têm chamador estático);
doc antiga ao lado de código recente é sinal de defasagem, não de verdade.
