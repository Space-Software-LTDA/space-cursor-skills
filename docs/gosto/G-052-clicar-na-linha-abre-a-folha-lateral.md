---
id: G-052
tipo: gosto
titulo: Clicar na linha abre a folha lateral
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, tabela, folha]
---

# G-052 · Clicar na linha abre a folha lateral

## Regra
A linha inteira é clicável e abre uma folha lateral com o detalhe e as ações, sem sair da lista.

## Por quê
Vê, decide e passa ao próximo sem perder a posição.

## Quando vale
Listas de operação com detalhe por item.

## Como aplicar
- Faz: abrir a folha lateral ao clicar em qualquer ponto da linha, com detalhe e ações.
- Não faz: forçar a saída da lista para ver o detalhe.

## Evidência
- "Muito legal isso" (log 2026-12-16)
- Extraído de ui-gosto.md (linhas 606, 651) / agente miguel (linha 65)
