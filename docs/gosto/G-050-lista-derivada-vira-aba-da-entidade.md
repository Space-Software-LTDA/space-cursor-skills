---
id: G-050
tipo: gosto
titulo: Lista derivada vira aba da entidade
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, navegacao]
---

# G-050 · Lista derivada vira aba da entidade

## Regra
Lista que depende de uma entidade é aba na tela dela, não item novo no menu.

## Por quê
Menu inchado (do contexto).

## Quando vale
Lista que só existe em função de uma entidade (por exemplo, as transações de um jogador).

## Como aplicar
- Faz: pôr a lista como aba na tela da entidade.
- Não faz: criar item de menu para uma lista que depende de outra entidade.

## Evidência
- Sem fala do dono achada; regra vinda de ui-gosto.md (linha 596)
- Extraído de ui-gosto.md (linha 596)
