---
id: G-048
tipo: gosto
titulo: Aba de filtro rápido não troca as colunas
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, tabela, abas]
---

# G-048 · Aba de filtro rápido não troca as colunas

## Regra
Abas que filtram a lista mantêm as mesmas colunas em todas as visões.

## Por quê
Colunas que mudam confundem; filtro só filtra.

## Quando vale
Abas que são filtros rápidos de uma mesma lista.

## Como aplicar
- Faz: manter as mesmas colunas em todas as abas de filtro.
- Não faz: trocar as colunas ao mudar de aba de filtro.

## Evidência
- "são só filtros rápidos. Não mudaria o conteúdo" (log 2026-12-17)
- "Gostei muito das abas" (log 2026-12-18)
- Extraído de ui-gosto.md (linha 693) / agente miguel (linhas 57, 67)
