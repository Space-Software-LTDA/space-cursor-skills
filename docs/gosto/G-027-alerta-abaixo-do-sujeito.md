---
id: G-027
tipo: gosto
titulo: Numa folha de detalhe, o alerta vem abaixo do jogador
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 1 (correção do dono)
aprovado_por: regra da escrita na hora (metodo-agentes §7.9)
aprovado_em: 2026-12-21
tags: [gosto, ui, alerta, folha]
---

# G-027 · Numa folha de detalhe, o alerta vem abaixo do jogador

## Regra
Na folha de detalhe de uma transação, o bloco de quem ela trata (o jogador) vem primeiro e o alerta logo abaixo dele, nunca no topo da folha.

## Por quê
Primeiro se sabe de quem é a transação; o alerta só faz sentido lido junto do jogador. É o padrão de todas as folhas.

## Quando vale
Folhas e painéis laterais de transação (saque, depósito, aposta). Complementa G-019 (principal no topo, alerta discreto).

## Como aplicar
- Faz: cabeçalho → bloco do jogador → alerta → resto.
- Não faz: alerta acima do jogador, logo abaixo do título.

## Evidência
- "o alerta ficou lá em cima [...] O alerta desce para baixo do jogador, isso aí tem que ser padrão." (2026-12-20, Apostas, item A3)
