---
id: G-023
tipo: gosto
titulo: Dentro de um bloco de linhas, o valor vai sem card em volta
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 1 (correção do dono)
aprovado_por: regra da escrita na hora (metodo-agentes §7.9)
aprovado_em: 2026-12-21
tags: [gosto, ui, alinhamento, bloco]
---

# G-023 · Dentro de um bloco de linhas, o valor vai sem card em volta

## Regra
Num bloco de linhas rótulo/valor, cada valor vai só como informação: sem card, fundo ou padding próprios, alinhado como as outras linhas do bloco.

## Por quê
Card dentro de card desalinha a linha ("descentralizado") e dá peso a um valor que é igual aos outros.

## Quando vale
Blocos de informação de folhas e modais (bloco do jogador, pagamento, bônus). Na tabela e na linha do tempo, a célula pode manter o fundo dela.

## Como aplicar
- Faz: o antes → depois da linha Saldo sem fundo, alinhado à direita como as outras linhas.
- Não faz: pôr um componente com fundo e borda no lugar do valor de uma linha.

## Evidência
- "E ficou desccentralizado! [...] talvez AI nao precisa ter o 'carrd' ao redor, apenas a info" (2026-12-21, redesenho do backoffice, folha de saque)
