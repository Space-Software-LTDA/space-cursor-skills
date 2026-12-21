---
id: G-021
tipo: gosto
titulo: Mudança de saldo mostra antes → depois com seta colorida
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 1 (correção do dono)
aprovado_por: regra da escrita na hora (metodo-agentes §7.9)
aprovado_em: 2026-12-21
complementado_em: 2026-12-21 (extração, "Pode mandar todos!")
tags: [gosto, ui, saldo, transacao]
---

# G-021 · Mudança de saldo mostra antes → depois com seta colorida

## Regra
Toda linha que muda o saldo de alguém (depósito, saque, aposta, ajuste, bônus) mostra o saldo **antes → depois**. Ao lado, uma seta: ↑ verde (`success`) quando subiu, ↓ vermelha (`destructive`) quando desceu.

## Por quê
O efeito da transação no saldo é lido num olhar, sem fazer conta. O dono já tinha gostado disso e o agente tirou duas vezes; cada vez que some, volta como reclamação.

## Quando vale
Listas e folhas de transação, linha do tempo, modais de confirmação e o bloco do jogador numa folha de transação. Não vale para o saldo atual solto (cartão flutuante, cabeçalho), que mostra um valor só.

## Como aplicar
- Faz: usar a célula de antes → depois do DS (no backoffice do bet, `DS / Célula / Antes e depois`, com o ícone "Sinal" ligado); levar para todas as telas irmãs (G-001).
- Não faz: mostrar só o valor da transação; antes → depois sem cor e sem seta; cor sem a seta (a seta é o sinal para quem não distingue a cor).

## Evidência
- "cadê aquela coisa que eu tinha gostado [...] do saldo antes, depois tu tirou? [...] aquilo ali é incrível" (2026-12-18, redesenho do backoffice, Apostas)
- Saldo antes e depois sem cor e sem seta: "eu já tinha falado sobre isso" (2026-12-20, revisão das páginas 01–10, item A2)
- "eu tinha comentado TAMBEM pra colocar o sinal VERMELHO E VERDE pra cima e pra baixo indicando se o saldo subiu ou desceu" (2026-12-21, Depósitos)
- Seta e cor de antes → depois do saldo ("aquilo ali é incrível") (agente miguel, linha 69)
