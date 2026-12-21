---
id: G-066
tipo: gosto
titulo: Nada vaza do card
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, tabela, layout]
---

# G-066 · Nada vaza do card

## Regra
Nenhuma tabela passa da largura do card; texto comprido corta com reticências e o inteiro vai na dica.

## Por quê
Tabela vazando quebra a tela (caso real 2026-10-21).

## Quando vale
Toda tabela, em todas as larguras de conferência (G-007).

## Como aplicar
- Faz: cortar texto comprido com reticências e mostrar o inteiro na dica.
- Não faz: deixar a tabela passar da largura do card.

## Evidência
- "comeu a borda!" (sem data achada)
- Extraído de ui-gosto.md (linhas 564, 605, 638)
