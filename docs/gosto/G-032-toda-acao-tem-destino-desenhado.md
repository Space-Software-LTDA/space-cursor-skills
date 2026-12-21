---
id: G-032
tipo: gosto
titulo: Toda ação tem o destino desenhado
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, lote de extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Todos ok" (lote 1 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, fluxo]
---

# G-032 · Toda ação tem o destino desenhado

## Regra
Todo botão, item de ⋮ e coisa que parece clicável tem o popup ou a tela de destino desenhada, e abre o que se espera.

## Por quê
Destino não desenhado vira suposição no código; coisa que parece clicável e não faz nada é affordance morta (do contexto).

## Quando vale
Qualquer tela ou fluxo desenhado.

## Como aplicar
- Faz: desenhar o destino de cada ação visível, ou tirar a ação.
- Não faz: deixar botão ou item de menu sem destino; deixar o destino para o código inventar.

## Evidência
- "Esse botão abre o quê?" (sem data achada)
- Extraído de ui-gosto.md (linha 62) / agente miguel (linha 32)
