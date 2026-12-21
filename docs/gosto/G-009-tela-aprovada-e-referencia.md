---
id: G-009
tipo: gosto
titulo: A tela aprovada ou a de produção é a referência
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-20
substitui:
substituido_por:
gatilho: seed (lote 1, base do revisor do dono)
aprovado_por: dono ("Todos ok")
aprovado_em: 2026-12-20
complementado_em: 2026-12-21 (extração, "Pode mandar todos!")
tags: [gosto, ui]
---

# G-009 · A tela aprovada ou a de produção é a referência

## Regra
Antes de redesenhar, olhar como é a tela em produção ou a aprovada e manter o que lá funciona.
O redesenho não inventa nem perde informação: campos, colunas, KPIs e ações da tela aprovada ficam; muda o visual e o que tiver motivo escrito.

## Por quê
Usuários estranham layout novo; mudar o que funciona derruba resultado.

## Quando vale
Redesenho de tela que já existe.

## Como aplicar
- Faz: partir da de produção e mudar só o pedido; perguntar "algo útil da tela aprovada sumiu?" e manter campos, colunas, KPIs e ações.
- Não faz: reinventar a informação que já está certa; apagar configuração ou campo da tela aprovada sem motivo escrito.

## Evidência
- "As informações lá estão perfeitas, não é para mudar" (2026-12-16)
- "Eu quero a que eu já tenho hoje [...] por questão de funcionalidade" · "eu prefiro a minha tela atual" · "eu já tenho um modal de depósito aprovado. Em vez de você usar [...] não ficou legal" (2026-12-20, revisão das páginas 01–10 do redesenho do backoffice, itens U17, E3, U6; ligado pela escrita na hora em 2026-12-21)
- "você 'apagou' as configurações antigas!" (log 2026-11-24)
- Por quê do acréscimo: A tela aprovada tem o que é útil na operação.
- Extraído também de ui-gosto.md (linha 678) / agente miguel (linha 36)
- Comparar lado a lado com a tela fechada e a versão aprovada; "Algo útil da tela aprovada sumiu?" (agente miguel, linhas 33, 36; ui-gosto.md, linha 715)
