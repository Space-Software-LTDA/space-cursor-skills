---
id: G-029
tipo: gosto
titulo: Desenho aprovado antes do código; codar só com "pode codar"
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, lote de extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Todos ok" (lote 1 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, processo]
---

# G-029 · Desenho aprovado antes do código; codar só com "pode codar"

## Regra
Toda tela nova ou mudança de tela é desenhada no canvas e aprovada antes. Não mexer em código enquanto a tela e as métricas estão sendo definidas. Codar só quando o dono disser explicitamente que pode; aprovar o desenho não é ordem de codar.

## Por quê
Iterar no canvas custa muito menos que no código (do contexto).

## Quando vale
Tela nova, mudança de tela e definição de métricas de uma tela.

## Como aplicar
- Faz: desenhar no canvas, esperar o ok do desenho e esperar o "pode codar" para começar o código.
- Não faz: começar o código com o desenho ainda em discussão; tratar "aprovado" como ordem de codar.

## Evidência
- "Aprovada, pode codar" (2026-11-28)
- "Aprovado! e pode codar!" (2026-12-11)
- Extraído de ui-gosto.md (linhas 52-58)
