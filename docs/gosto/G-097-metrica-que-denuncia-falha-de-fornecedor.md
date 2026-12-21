---
id: G-097
tipo: gosto
titulo: Métrica que denuncia falha de fornecedor
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, metrica, operacao]
---

# G-097 · Métrica que denuncia falha de fornecedor

## Regra
Mostrar a métrica de saúde do fornecedor (por exemplo, a conversão de pagamento por fornecedor).

## Por quê
Acha a falha antes da reclamação.

## Quando vale
Telas de operação que dependem de fornecedores externos.

## Como aplicar
- Faz: mostrar a métrica de saúde por fornecedor (por exemplo, a conversão de pagamento).
- Não faz: esperar a reclamação para descobrir que um fornecedor falhou.

## Evidência
- Sem fala do dono achada; regra vinda de ui-gosto.md (linha 662)
- Extraído de ui-gosto.md (linha 662)
