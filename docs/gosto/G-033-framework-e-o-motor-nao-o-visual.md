---
id: G-033
tipo: gosto
titulo: O framework é o motor, não o visual
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, lote de extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Todos ok" (lote 1 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, ds, componente]
---

# G-033 · O framework é o motor, não o visual

## Regra
Tela nova parte do que o canvas exporta; o DS vence o padrão do framework. Select, data, tooltip, login social e peças de terceiros vestem o DS. Peça com o visual cru do framework é reprovada, mesmo funcionando.

## Por quê
Peça crua destoa e parece outro sistema (do contexto).

## Quando vale
Telas com componentes de framework ou de biblioteca de terceiros.

## Como aplicar
- Faz: vestir a peça com o DS (G-002, G-008); trocar a lib se ela não deixa vestir.
- Não faz: entregar select, data, tooltip ou login com o visual padrão do framework.

## Evidência
- "esse dropdown é horroroso" (log 2026-10-28)
- "Usa uma LIB melhor de data! com range bonitinho" (log 2026-10-26)
- Extraído de ui-gosto.md (linhas 64, 70, 197-198) / agente miguel (linha 57)
