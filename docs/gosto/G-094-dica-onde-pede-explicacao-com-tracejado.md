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
complementado_em: 2026-12-22 (valor dentro do par antes → depois, escrita na hora); 2026-12-22 (evidência, rollover da lateral do depósito)
tags: [gosto, ui, dica, tabela]
---

# G-094 · Dica onde pede explicação, com tracejado no valor

## Regra
Rótulo, ícone ou motivo que pede explicação tem dica; o texto com dica tem sublinhado tracejado no valor, nunca no cabeçalho da coluna; um tipo de dica por dado, igual em todas as telas. Vale também para o valor com dica dentro do par antes → depois (G-021, G-103).

## Por quê
Sem a marca ninguém descobre a dica; o usuário aprende o sistema.

## Quando vale
Todo dado, rótulo ou ícone que pede explicação (G-022).

## Como aplicar
- Faz: pôr dica no que pede explicação e sublinhado tracejado no valor; usar a mesma dica para o mesmo dado em todas as telas.
- Não faz: pôr o tracejado no cabeçalho da coluna ou dar dicas diferentes ao mesmo dado.

## Evidência
- "SIM" (dono, 2026-12-22, redesenho do backoffice no projeto bet), em resposta a: pontilhado no rollover da lateral do depósito?
- "Esse cara tem tollTip em TODOS OS CANTOS nao? ele tinha que ter o pontilhado em baixo" (dono, 2026-12-22, redesenho do backoffice no projeto bet, ficha do usuário, sobre o par de saldo antes → depois). Interpretação do agente: a marca vai embaixo do valor final do par, e só no par que tem dica.
- "A regra é: se tem popUp de hover tem pontilhado" (log 2026-12-18)
- "Cadê o pontilhado?" (log 2026-12-18)
- Extraído de ui-gosto.md (linhas 664, 671, 685, 704) / agente miguel (linha 66)
