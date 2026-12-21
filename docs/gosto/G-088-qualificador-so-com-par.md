---
id: G-088
tipo: gosto
titulo: Qualificador só com par
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, texto, metrica]
---

# G-088 · Qualificador só com par

## Regra
"Total", "agora" e similares só aparecem quando há outro valor para comparar.

## Por quê
Sozinho fica ambíguo.

## Quando vale
Rótulos de métricas e cards.

## Como aplicar
- Faz: usar o qualificador só quando há outro valor com que contrastar.
- Não faz: pôr "Total" ou "agora" num número que não tem par.

## Evidência
- "não precisa desse total [...] fica ambíguo" (log 2026-12-17)
- Extraído de ui-gosto.md (linha 694)
