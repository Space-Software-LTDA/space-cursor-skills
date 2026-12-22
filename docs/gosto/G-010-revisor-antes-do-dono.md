---
id: G-010
tipo: gosto
titulo: Revisor antes de chegar no dono
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-20
substitui:
substituido_por:
gatilho: seed (lote 1, base do revisor do dono)
aprovado_por: dono ("Todos ok")
aprovado_em: 2026-12-20
complementado_em: 2026-12-21 (lote 1 da extração, "Todos ok"); 2026-12-22 (comparar com as outras abas da página, "SIM, deve!"); 2026-12-22 (erro do revisor atualiza as instruções dele)
tags: [gosto, ui]
---

# G-010 · Revisor antes de chegar no dono

## Regra
Toda entrega passa por revisão (revisor sem contexto e especialistas) antes de ir ao dono.
A revisão é julgamento, não só medição: o revisor mede e julga se está bom, com nota de 0 a 10 e o que levaria a 10. Abaixo de 8 volta antes de chegar ao dono.
O revisor sempre compara a tela alterada com as outras abas da mesma página.
Quando o dono acha um erro que o revisor deixou passar, as instruções do revisor são atualizadas na mesma rodada.

## Por quê
O dono não quer fazer o papel de QA.

## Quando vale
Toda tela, fluxo ou entrega.

## Como aplicar
- Faz: mandar ao revisor as outras abas da página junto da que mudou, e pedir a comparação entre elas.
- Faz: a cada erro que o dono pegou e o revisor não, corrigir a tela e escrever nas instruções do revisor o que ele não viu e como conferir da próxima vez.
- Faz: revisar, corrigir e só então mostrar; pedir sempre a nota de 0 a 10 e como melhorar; ser crítico com tudo.
- Não faz: corrigir só a tela e deixar o revisor igual; mandar para o dono achar o erro; revisar só medindo (botão no tamanho certo) sem julgar se está bom.

## Evidência
- "OK, pode fazer, e quando ele "errar" voce precisa atualizar ele!" (dono, 2026-12-22, redesenho do backoffice no projeto bet), em resposta a atualizar as instruções do avaliador para ele comparar as outras abas da página. "Na mesma rodada" é leitura do agente.
- "preto? o avaliador nao viu isso nao? por que isso passou batido?" (dono, 2026-12-22, redesenho do backoffice no projeto bet, ficha do usuário). Causa: o revisor recebeu só o que tinha mudado, sem as abas irmãs.
- "SIM, deve!" (dono, 2026-12-22, redesenho do backoffice no projeto bet), em resposta a "Posso tornar regra o avaliador sempre comparar a tela alterada com as outras abas da mesma página?".
- "Todo problema que eu vi, você tem que passar por um revisor antes de me passar" (2026-12-11)
- "não é só 'medir' os botões! é ver se tá bom… o revisor tem que ser CRÍTICO com tudo!" (log 2026-12-18)
- "Pede sempre uma nota de 0 a 10 e como poderia melhorar!" (log 2026-12-18)
- Por quê do acréscimo: cinco rodadas deixaram passar botão fora do tamanho só medindo (do contexto).
- Extraído de agente miguel (linhas 24, 113)
