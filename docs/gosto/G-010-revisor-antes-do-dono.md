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
complementado_em: 2026-12-21 (lote 1 da extração, "Todos ok")
tags: [gosto, ui]
---

# G-010 · Revisor antes de chegar no dono

## Regra
Toda entrega passa por revisão (revisor sem contexto e especialistas) antes de ir ao dono.
A revisão é julgamento, não só medição: o revisor mede e julga se está bom, com nota de 0 a 10 e o que levaria a 10. Abaixo de 8 volta antes de chegar ao dono.

## Por quê
O dono não quer fazer o papel de QA.

## Quando vale
Toda tela, fluxo ou entrega.

## Como aplicar
- Faz: revisar, corrigir e só então mostrar.
- Não faz: mandar para o dono achar o erro.
- Faz: pedir sempre a nota de 0 a 10 e como melhorar; ser crítico com tudo.
- Não faz: revisar só medindo (botão no tamanho certo) sem julgar se está bom.

## Evidência
- "Todo problema que eu vi, você tem que passar por um revisor antes de me passar" (2026-12-11)
- "não é só 'medir' os botões! é ver se tá bom… o revisor tem que ser CRÍTICO com tudo!" (log 2026-12-18)
- "Pede sempre uma nota de 0 a 10 e como poderia melhorar!" (log 2026-12-18)
- Por quê do acréscimo: cinco rodadas deixaram passar botão fora do tamanho só medindo (do contexto).
- Extraído de agente miguel (linhas 24, 113)
