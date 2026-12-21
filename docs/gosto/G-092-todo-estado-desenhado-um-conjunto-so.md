---
id: G-092
tipo: gosto
titulo: Todo estado desenhado, um conjunto só
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, estado, tabela]
---

# G-092 · Todo estado desenhado, um conjunto só

## Regra
Vazio, carregando e erro com "Tentar novamente" ficam desenhados, num conjunto só para todas as tabelas.

## Por quê
A tela nunca fica em branco nem sem saída.

## Quando vale
Toda tabela e lista.

## Como aplicar
- Faz: desenhar vazio, carregando e erro (com "Tentar novamente") uma vez, para todas as tabelas (G-036).
- Não faz: deixar a tela em branco ou criar estado vazio próprio por tabela.

## Evidência
- "não precisa ter uma tabela sem estado para depósito e uma para saque" (log 2026-12-17)
- Extraído de ui-gosto.md (linha 660) / agente miguel (linha 32)
