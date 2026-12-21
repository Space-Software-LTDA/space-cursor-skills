---
id: G-099
tipo: gosto
titulo: Card de KPI tem 3 submétricas reais, o mesmo número em toda a fileira
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 2 (decisão numa escolha)
aprovado_por: dono, 2026-12-21, "Aprovo"
aprovado_em: 2026-12-21
tags: [gosto, ui, kpi, metricas]
---

# G-099 · Card de KPI tem 3 submétricas reais, o mesmo número em toda a fileira

## Regra
O padrão do card de KPI é **3 submétricas**, com rótulo e fórmula do dicionário de métricas do projeto. Todos os cards de uma fileira têm o **mesmo número** de submétricas. **Nunca inventar** submétrica para completar: se uma métrica não tem 3 reais, a fileira inteira usa menos (2 ou 1) e o caso vai ao dono, que decide se a métrica nova entra no dicionário.

## Por quê
Fileira com cards de alturas e conteúdos diferentes fica torta (G-039). Submétrica inventada ou repetida para preencher quebra a confiança no número (G-003).

## Quando vale
Toda fileira de cards de KPI, em qualquer painel.

## Como aplicar
- Faz: começar pelos cards que já existem no painel principal, com as mesmas submétricas; buscar as 3 no dicionário; igualar a fileira pelo menor número real; anotar a métrica que faltou e perguntar ao dono.
- Não faz: inventar submétrica, repetir o mesmo dado em outra forma ou pôr um traço para fechar 3; misturar na mesma fileira card com 3 e card com 2.

## Evidência
- Contradição entre GP-KPI-3SUB do ui-gosto.md ("Card de KPI tem 3 submétricas") e a base do agente miguel ("mesmo número de submétricas", sem inventar para preencher) decidida pelo dono em 2026-12-21: "Aprovo" à proposta "3 submétricas como padrão, o mesmo número em toda a fileira e nunca inventar submétrica para completar".
- Extraído de ui-gosto.md (linha 599, GP-KPI-3SUB) / agente miguel (linha 71).
