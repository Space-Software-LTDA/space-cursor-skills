---
id: G-074
tipo: gosto
titulo: Reordenar só em modo de ordem, com Cancelar que desfaz
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, lista, botao]
---

# G-074 · Reordenar só em modo de ordem, com Cancelar que desfaz

## Regra
O botão "Reordenar" mostra as alças; "Concluir" grava, "Cancelar" restaura a ordem de antes. Fora do modo, sem alça.

## Por quê
Arrasto acidental muda a ordem sem volta (do contexto).

## Quando vale
Listas cuja ordem a pessoa pode mudar.

## Como aplicar
- Faz: entrar num modo de ordem com "Reordenar", gravar em "Concluir" e restaurar em "Cancelar".
- Não faz: deixar alças sempre à mostra ou gravar a ordem sem possibilidade de desfazer.

## Evidência
- Sem fala do dono achada; regra vinda de ui-gosto.md (linhas 590, 635)
- Extraído de ui-gosto.md (linhas 590, 635)
