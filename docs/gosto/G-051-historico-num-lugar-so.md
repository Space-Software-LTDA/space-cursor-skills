---
id: G-051
tipo: gosto
titulo: Histórico num lugar só; log não vira tela
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, auditoria, navegacao]
---

# G-051 · Histórico num lugar só; log não vira tela

## Regra
O histórico de uma entidade fica numa tela só ("Histórico" no ⋮ de cada item); registro técnico vai numa tela de Auditoria com filtro por tipo.

## Por quê
Auditar sem caçar em várias telas; menu não incha.

## Quando vale
Histórico de entidades e registros técnicos (logs).

## Como aplicar
- Faz: oferecer "Histórico" no ⋮ de cada item e reunir os registros técnicos numa tela de Auditoria com filtro por tipo.
- Não faz: espalhar o histórico em várias telas ou transformar cada log em item de menu.

## Evidência
- "numa paulada só" (log 2026-12-16)
- "prefiro ter uma aba de auditoria e lá dentro" (sem data achada)
- Extraído de ui-gosto.md (linhas 655, 687)
