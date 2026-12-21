---
id: G-021
tipo: gosto
titulo: Mudança de saldo mostra antes → depois com a seta do meio em tendência colorida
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

# G-021 · Mudança de saldo mostra antes → depois com a seta do meio em tendência colorida

## Regra
Toda linha que muda o saldo de alguém (depósito, saque, aposta, ajuste, bônus) mostra o saldo **antes → depois**. A própria seta do meio, entre o valor antigo e o novo, vira o ícone de tendência: Lucide `trending-up` em `success` quando o saldo sobe, `trending-down` em `destructive` quando desce. Sem mudança (antes = depois), fica a seta neutra. Não há seta extra no fim.

## Por quê
O efeito da transação no saldo é lido num olhar, sem fazer conta. O dono já tinha gostado disso e o agente tirou duas vezes; cada vez que some, volta como reclamação.

## Quando vale
Listas e folhas de transação, histórico e linha do tempo do movimento (na folha e na dica de histórico que abre da linha da lista), modais de confirmação e o bloco do jogador numa folha de transação. Não vale para o saldo atual solto (cartão flutuante, cabeçalho), que mostra um valor só.

## Como aplicar
- Faz: no histórico do movimento que mexeu no saldo (depósito pago, saque pago ou estornado), o evento mostra o saldo antes → depois, na folha e na dica de histórico da lista, igual nas telas irmãs.
- Faz: usar a célula de antes → depois do DS (no backoffice do bet, `DS / Célula / Antes e depois`, componente `q2cec`, exemplos "Saldo · subiu" e "Saldo · desceu"); levar para todas as telas irmãs (G-001).
- Não faz: mostrar só o valor da transação; antes → depois sem cor e sem seta; cor sem a forma da tendência (o desenho do ícone é o sinal para quem não distingue a cor); seta extra depois do valor novo.

## Evidência
- "cadê aquela coisa que eu tinha gostado [...] do saldo antes, depois tu tirou? [...] aquilo ali é incrível" (2026-12-18, redesenho do backoffice, Apostas)
- Saldo antes e depois sem cor e sem seta: "eu já tinha falado sobre isso" (2026-12-20, revisão das páginas 01–10, item A2)
- "eu tinha comentado TAMBEM pra colocar o sinal VERMELHO E VERDE pra cima e pra baixo indicando se o saldo subiu ou desceu" (2026-12-21, Depósitos)
- Seta e cor de antes → depois do saldo ("aquilo ali é incrível") (agente miguel, linha 69)
- "Nao falei de colocar a SETA no final! falei de colocar a seta DO MEIO apontando! e tem uma seta que estamos usando antes que ela é 'Quase' um N ai ela vai pra cima e pra baixo!" (2026-12-21, correção do registro)
- Entrega aprovada: "gostei muito do que você fez de colocar o saldo no histórico. É muito bom o saldo no histórico" e "o tooltip [...] do histórico, era bom colocar o saldo lá também" (2026-12-21, redesenho do backoffice, Depósitos)
