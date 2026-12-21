---
id: G-041
tipo: gosto
titulo: Nada se sobrepõe
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, lote de extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Todos ok" (lote 1 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, camadas]
---

# G-041 · Nada se sobrepõe

## Regra
Menu e popup ficam por cima de tudo. Barra que aparece (seleção) substitui a faixa ou ganha faixa própria, nunca cobre outro controle.

## Por quê
Esconde controle e parece erro de montagem.

## Quando vale
Menus, popups e barras que aparecem sobre a tela.

## Como aplicar
- Faz: colocar menu e popup na camada mais alta; dar faixa própria à barra de seleção.
- Não faz: deixar peça cobrindo outro controle.

## Evidência
- "o PopUp dos 3 pontinhos tá sobreposto abaixo dos botões" (log 2026-11-26)
- Extraído de ui-gosto.md (linha 705) / agente miguel (linha 39)
