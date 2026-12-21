---
id: G-061
tipo: gosto
titulo: Lista de dinheiro tem total
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, tabela, dinheiro]
---

# G-061 · Lista de dinheiro tem total

## Regra
Lista financeira com valores somáveis tem linha de total.

## Por quê
Fecha a conta sem calculadora (do contexto).

## Quando vale
Tabelas financeiras cujos valores podem ser somados.

## Como aplicar
- Faz: acrescentar a linha de total quando os valores são somáveis (G-003).
- Não faz: deixar a lista financeira sem total.

## Evidência
- Sem fala do dono achada; regra vinda de ui-gosto.md (linhas 575, 622)
- Extraído de ui-gosto.md (linhas 575, 622)
