---
id: G-045
tipo: gosto
titulo: Avisos discretos, sem bloco grande no topo
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, layout, alerta]
---

# G-045 · Avisos discretos, sem bloco grande no topo

## Regra
Avisos da página não viram bloco grande acima do conteúdo: ficam num ponto discreto (chip ao lado do título, sino), dispensáveis um a um.

## Por quê
Polui e empurra a tabela para baixo.

## Quando vale
Avisos e alertas da página (G-019, G-013).

## Como aplicar
- Faz: pôr os avisos num chip ao lado do título ou na aba de notificações, com destaque suficiente e dispensáveis um a um.
- Não faz: abrir um bloco grande de avisos acima da tabela.

## Evidência
- "pensa em algo menos 'MAIOR'… mais discreto e que ainda assim tenha seu destaque" (log 2026-12-18)
- "tinham que estar na aba de notificações" (log 2026-12-18)
- Extraído de agente miguel (linha 74)
