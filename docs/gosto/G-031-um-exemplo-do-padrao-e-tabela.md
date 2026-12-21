---
id: G-031
tipo: gosto
titulo: Um exemplo do padrão + tabela de conteúdos, não instância por instância
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, lote de extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Todos ok" (lote 1 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, processo, componente]
---

# G-031 · Um exemplo do padrão + tabela de conteúdos, não instância por instância

## Regra
Para confirmação, modal, menu ⋮ e toast: desenhar um exemplo e listar o conteúdo de cada caso numa tabela no doc. No código, um componente só, alimentado por essa tabela.

## Por quê
Desenhar cada instância gasta tempo e tokens sem informação nova (do contexto).

## Quando vale
Padrões que se repetem com conteúdo diferente (confirmações, modais, menus, toasts).

## Como aplicar
- Faz: um exemplo desenhado + tabela de conteúdos; um componente no código (G-002).
- Não faz: desenhar uma instância por caso.

## Evidência
- "Tá gastando meus tokens à toa!" (sem data achada)
- Extraído de ui-gosto.md (linha 61)
