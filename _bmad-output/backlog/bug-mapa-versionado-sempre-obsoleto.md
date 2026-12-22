---
type: story
title: "Mapa recém-gravado não aparece como obsoleto no scos-query"
sources:
- _bmad-output/initiative-scos-map-query/deferred-work.md
after: []
refined: false
hitl: false
risk: medium
---

# Mapa recém-gravado não aparece como obsoleto no scos-query

## Description

O mapa registra o HEAD do momento em que foi gerado. Ao gravá-lo no repositório, o commit avança o HEAD, e o CLI passa a responder `estado=obsoleto` mesmo sem mudança de código. O aviso perde valor, porque aparece sempre.

Verify: depois de gerar e commitar o mapa, sem outra mudança, a consulta responde `fresco`. Com um commit que altere código, responde `obsoleto`.

## References

- código — {project-root}/ferramentas/scos-map/scos_map_query/fatos.py, `Mapa._estado`, `_commits_desde` e `Workspace._estado_de`

## Notes

- Open question: ignorar commits que só mexem em `.scos-map/` ou usar o estado por fato, como o `scos-map.py status` já faz?
