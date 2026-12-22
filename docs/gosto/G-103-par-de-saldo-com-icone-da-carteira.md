---
id: G-103
tipo: gosto
titulo: O par de saldo antes → depois mostra a carteira por um ícone, com dica
escopo: global
para_quem: [quem desenha tela, quem faz front, quem mantém o DS, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 1 (fala do dono, escrita na hora, metodo-agentes §7.9)
aprovado_por: dono (fala na evidência)
aprovado_em: 2026-12-21
complementado_em: 2026-12-21 (dica completa dos valores, "Aprovado")
tags: [gosto, ui, saldo, carteira, bonus]
---

# G-103 · O par de saldo antes → depois mostra a carteira por um ícone, com dica

## Regra
Todo par de saldo antes → depois do jogador (tabelas, folhas, linha do tempo, modais) começa com um ícone da carteira daquele saldo:
- carteira (`wallet`, cor muted) = saldo real;
- presente (`gift`, na cor de bônus do DS) = saldo bônus;
- brilho (`sparkles`, muted) = rodada grátis.

O ícone tem dica (tooltip) com o nome da carteira ("Saldo real", "Saldo bônus", "Rodada grátis"); a conta do caminho do dinheiro fica na dica dos valores. O ícone é parte do componente do par (`DS / Célula / Antes e depois`), desligado por padrão e ligado onde o par é saldo de jogador.

## Por quê
Diz de qual carteira é o saldo sem gastar coluna nem texto, e deixa bônus e real diferentes de relance. Complementa G-021 (o par com a seta do meio) e segue G-008 (cor só do DS e com propósito: a cor de bônus só no presente).

## Quando vale
Em toda tela que mostra o saldo do jogador antes e depois de um movimento: apostas, depósitos, saques, ajustes, bônus, ficha do jogador.

## Como aplicar
- Faz: ligar o ícone no componente do par onde ele é saldo de jogador; um ícone por par, com a dica do nome da carteira.
- Faz: deixar a conta (aposta, prêmio, ajuste) na dica dos valores, não na do ícone.
- Faz: os valores do par abrem a dica completa (`DS / Tooltip / Completo`): título com o ícone da carteira e o nome do jogador; uma linha por passo (saldo antes; cada movimento com hora, com sinal e cor: saída em vermelho, entrada em verde); divisor; "Depois" em negrito; e a outra carteira com "não mudou" quando ela não mexeu.
- Faz: manter a dica curta do ícone (só o nome da carteira) junto da dica completa dos valores.
- Não faz: coluna ou texto "Real"/"Bônus" ao lado do par; ícone sem dica; ícone num par que não é saldo de jogador; cor fora do DS.

## Evidência
- "Gostei do icone que voce tinha colocado no CHIP de saldo viu! por mim isso vira padrao no sistema todo!" e "E ele precisa ter um tollTIp!" (dono, 2026-12-21, redesenho do backoffice; no projeto bet, página Apostas)
- "naaao, faz um negocio mais elaborado quando bota em cima do saldo!" e, ao ver o resultado, "Aprovado" (dono, 2026-12-21, redesenho do backoffice; no projeto bet, página Apostas)

## Relacionados
- [G-021](G-021-saldo-antes-depois-com-seta.md) · saldo antes → depois com a seta do meio
- [G-008](G-008-cor-com-proposito.md) · cor só do DS e com propósito
