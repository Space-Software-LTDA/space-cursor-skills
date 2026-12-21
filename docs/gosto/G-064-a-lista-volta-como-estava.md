---
id: G-064
tipo: gosto
titulo: A lista volta como estava
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, tabela, filtro]
---

# G-064 · A lista volta como estava

## Regra
Ao voltar de um item, ordem, colunas, filtros, aba e página voltam iguais. Ordem, colunas ("Colunas · N de M") e linhas por página são preferência da pessoa, no servidor; filtros, aba e página ficam só na URL.

## Por quê
Cada pessoa tem sua necessidade; filtro em sessão abria outra aba já filtrada.

## Quando vale
Listas com ordem, colunas, filtros e paginação.

## Como aplicar
- Faz: guardar ordem, colunas e linhas por página como preferência da pessoa, no servidor; deixar filtros, aba e página só na URL.
- Não faz: guardar filtro em sessão; desfazer a ordem ao voltar de um item.

## Evidência
- "colunas de tabela! salva a ordem e etc! agora FIILTROS é só para a sessao do momento!" (2026-10-23)
- Extraído de ui-gosto.md (linhas 319-325, 604)
