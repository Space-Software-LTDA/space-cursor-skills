---
id: G-003
tipo: gosto
titulo: A conta fecha: o número bate e é real
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-20
substitui:
substituido_por:
gatilho: seed (lote 1, base do revisor do dono)
aprovado_por: dono ("Todos ok")
aprovado_em: 2026-12-20
complementado_em: 2026-12-21 (extração, "Pode mandar todos!")
tags: [gosto, ui]
---

# G-003 · A conta fecha: o número bate e é real

## Regra
Todo número mostrado é real e bate com o mesmo número em qualquer outra tela ou relatório.

## Por quê
Um número divergente destrói a confiança na tela inteira.

## Quando vale
Métricas, cards, relatórios, totais.

## Como aplicar
- Faz: conferir o mesmo número em todas as telas que o mostram.
- Não faz: número de exemplo ou fórmula diferente para o mesmo nome.

## Evidência
- "os valores tem que bater" (2026-10-22)
- "A conta fecha e o número bate" (agente miguel, linha 20)
- "tirou isso de onde?" (junto de "os valores tem que bater") (agente miguel, linha 47)
