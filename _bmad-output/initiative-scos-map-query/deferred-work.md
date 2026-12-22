- source_spec: `_bmad-output/initiative-scos-map-query/tickets/epic-consulta-compacta-e-confiavel-dos-fatos-de-projeto/tickets/story-teto-de-saida-e-flags-comuns-plan.md`
  summary: **RESOLVIDO em 2026-12-22.** Documentar `--limit/--bytes/--all/--base` no `--help` dos subcomandos.
  evidence: `--help` imprime só o `AJUDA` literal do comando; o agente não descobre as flags comuns nem a exclusão de `--all`.

## Deferred from: code review (2026-10-02, Epic 4 stories 4.1–4.4, sem spec)

- **RESOLVIDO em 2026-12-22, com autorização do usuário.** `AGENTS.md` (parágrafo de "Índice estrutural", ~l. 50–60) ainda descreve `scos-map` como a skill que "só consulta o mapa" e não cita `scos-query`. Fora do escopo da 4.4 ("sem outras mudanças de conteúdo"); atualizar com autorização explícita, pois é arquivo de contexto de agente.

## Conferência de 2026-12-22

- source_spec: `_bmad-output/initiative-scos-map-query/tickets/epic-consultas-profundas-de-bytecode-testes-e-callgraph-tier-2-e-3/tickets/story-consulta-tests-plan.md`
  summary: **NÃO SE CONFIRMA.** A nota "estado sempre `fresco`" da consulta `tests`.
  evidence: `Mapa._estado` compara o HEAD do mapa com o do repositório. Com a Foundation 16 commits à frente do mapa, `tests SawCunhaOS-Foundation cache` respondeu `estado=obsoleto commits_desde_o_mapa=16`. O fato continua fora do índice, e módulo sem `tests.json` continua dando exit 3, com a ação de gerar o mapa.
- source_spec: `_bmad-output/initiative-scos-map-query/tickets/epic-consulta-compacta-e-confiavel-dos-fatos-de-projeto/tickets/story-consulta-de-layout-ponta-a-ponta-com-envelope-de-confianca-plan.md`
  summary: Com o mapa versionado no repositório, o CLI responde `obsoleto` logo depois do commit que grava o mapa.
  evidence: O mapa guarda o HEAD de antes do próprio commit. No Flow, o `scos-map.py status` dá todos os fatos como frescos, e o CLI responde `estado=obsoleto`. Ver `_bmad-output/backlog/bug-mapa-versionado-sempre-obsoleto.md`.
- source_spec: `ferramentas/scos-map/scos-map.py` (`_maven_resolved`)
  summary: O gerador reaproveita `target/.scos-map-tree.txt` incompleta, mesmo com `--full`.
  evidence: O cache só é invalidado quando o `pom.xml` é mais novo. Gerando antes de instalar os módulos irmãos do Flow no `~/.m2`, a árvore de `flow-audit-infrastructure` ficou com 8 transitivas em vez de 287, com `confianca=resolvida`, e o resumo acusou 27 dependências ausentes que não existem. Contorno: apagar `target/.scos-map-*` e gerar de novo.
