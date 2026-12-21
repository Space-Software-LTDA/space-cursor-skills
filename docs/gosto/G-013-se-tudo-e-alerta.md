---
id: G-013
tipo: gosto
titulo: Se tudo é alerta, nada é alerta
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

# G-013 · Se tudo é alerta, nada é alerta

## Regra
Vermelho só em erro ou bloqueio; chamar atenção só o que pede ação (pendente, risco).
Alerta e estado ficam em superfície neutra + borda; a cor vai só no ícone (em caixa suave) ou num selo pequeno; ação dentro do alerta é neutra.

## Por quê
O olho precisa ir ao grave.

## Quando vale
Status, alertas, avisos.

## Como aplicar
- Faz: destacar só o que pede ação; usar superfície neutra com borda no alerta, cor só no ícone (em caixa suave) ou no selo, e ação neutra dentro dele.
- Não faz: tela cheia de vermelho; pintar o painel inteiro do alerta ou pôr botão colorido dentro dele.

## Evidência
- "tem muita coisa VERMELHA na tela! se tudo é alerta nada é alerta" (2026-12-18)
- "esse botão verde circulado dentro do card laranja e vermelho ficou uma merda" (log 2026-12-18)
- "faz um ícone com fundo" (log 2026-12-19)
- Por quê do acréscimo: Painel pintado grita mais que a ação; cor sobre cor briga.
- Extraído também de ui-gosto.md (linhas 181, 283) / agente miguel (linha 73)
- "Se tudo é alerta nada é alerta!" também no revisor (agente miguel, linhas 19, 50)
