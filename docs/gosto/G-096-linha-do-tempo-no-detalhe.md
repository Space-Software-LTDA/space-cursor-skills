---
id: G-096
tipo: gosto
titulo: Linha do tempo no detalhe
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, detalhe, auditoria]
---

# G-096 · Linha do tempo no detalhe

## Regra
O detalhe mostra cada evento, quem fez, quando e por quê. Se o card tem altura limitada, a lista rola por dentro (G-100).

## Por quê
Explica o estado atual; nada some sem rastro.

## Quando vale
Folhas e telas de detalhe de itens com histórico.

## Como aplicar
- Faz: mostrar cada evento com quem, quando e por quê; em card de altura limitada, rolar por dentro (G-100).
- Não faz: mostrar só o estado atual, sem o rastro de como chegou nele.

## Evidência
- "não podemos perder informações! só nos logs não é confiável!" (log 2026-11-17)
- Extraído de ui-gosto.md (linhas 654, 669) / agente miguel (linha 70)
- "se o card é limitado, é só colocar um scroll no proprio card!" (2026-12-21): tirou desta regra o limite de 3–4 eventos com "Ver tudo"; ver G-100
