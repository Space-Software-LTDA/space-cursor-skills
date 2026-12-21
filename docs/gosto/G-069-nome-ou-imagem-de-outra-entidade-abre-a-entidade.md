---
id: G-069
tipo: gosto
titulo: Nome ou imagem de outra entidade abre a entidade
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, tabela, navegacao]
---

# G-069 · Nome ou imagem de outra entidade abre a entidade

## Regra
Imagem, logo ou nome de outra entidade é link para a tela dela.

## Por quê
É o que se espera ao clicar.

## Quando vale
Células que mostram outra entidade (jogador, jogo, provedora).

## Como aplicar
- Faz: tornar o nome ou a imagem da outra entidade um link para a tela dela.
- Não faz: mostrar o nome de outra entidade sem levar a ela.

## Evidência
- "ao clicar no nome do jogador eu espero que abra o jogador!" (log 2026-11-26)
- Extraído de ui-gosto.md (linha 607)
