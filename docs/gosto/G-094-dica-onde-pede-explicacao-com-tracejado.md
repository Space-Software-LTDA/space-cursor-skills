---
id: G-094
tipo: gosto
titulo: Dica onde pede explicação, com tracejado no valor
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, dica, tabela]
---

# G-094 · Dica onde pede explicação, com tracejado no valor

## Regra
Rótulo, ícone ou motivo que pede explicação tem dica; o texto com dica tem sublinhado tracejado no valor, nunca no cabeçalho da coluna; um tipo de dica por dado, igual em todas as telas.

## Por quê
Sem a marca ninguém descobre a dica; o usuário aprende o sistema.

## Quando vale
Todo dado, rótulo ou ícone que pede explicação (G-022).

## Como aplicar
- Faz: pôr dica no que pede explicação e sublinhado tracejado no valor; usar a mesma dica para o mesmo dado em todas as telas.
- Não faz: pôr o tracejado no cabeçalho da coluna ou dar dicas diferentes ao mesmo dado.

## Evidência
- "A regra é: se tem popUp de hover tem pontilhado" (log 2026-12-18)
- "Cadê o pontilhado?" (log 2026-12-18)
- Extraído de ui-gosto.md (linhas 664, 671, 685, 704) / agente miguel (linha 66)
