---
id: G-025
tipo: gosto
titulo: A cor de fundo não muda de uma tela para outra
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 1 (correção do dono)
aprovado_por: regra da escrita na hora (metodo-agentes §7.9)
aprovado_em: 2026-12-21
complementado_em: 2026-12-21 (extração, "Pode mandar todos!"); 2026-12-22 (evidência, blocos sem fundo numa aba)
tags: [gosto, ui, cor, fundo]
---

# G-025 · A cor de fundo não muda de uma tela para outra

## Regra
Todas as telas e folhas do mesmo produto usam os mesmos degraus de fundo do DS. Uma tela não ganha fundo de outra cor (preto num painel petróleo, por exemplo).
Tabela, card, modal e barra lateral usam só os degraus de fundo do DS, nenhuma cor inventada.

## Por quê
O incômodo não é a cor em si, é a mudança: a tela que troca de fundo parece de outro sistema.

## Quando vale
Toda tela, folha, ficha e modal de um produto.

## Como aplicar
- Faz: usar os tokens de superfície do DS na mesma ordem em todas as telas; conferir lado a lado com uma tela aprovada; usar só os degraus de fundo do DS em tabela, card, modal e barra lateral.
- Não faz: escurecer uma tela ou folha "do nada"; criar fundo próprio para uma tela; dar à barra lateral, ao fundo e aos cards cores diferentes entre si.

## Evidência
- "preto? o avaliador nao viu isso nao? por que isso passou batido?" (dono, 2026-12-22, redesenho do backoffice no projeto bet, ficha do usuário: os blocos da aba Dados estavam sem fundo, e os das outras abas tinham)
- "O fundo preto não é o que me ofende" (2026-12-18, redesenho do backoffice, rodada 4)
- Verificação facial preta enquanto o resto é "cinza meio petróleo": "Como é que do nada virou tudo preto?" (2026-12-20, KYC, item K3)
- Ficha preta "do nada" (2026-12-20, Usuários, item U3); "Esse preto aí não pegou muito não, viu?" (2026-12-20, Financeiro, item F4)
- "ficou a barra lateral numa cor, o fundo numa cor e os cards em outra cor" (log 2026-12-17)
- Por quê do acréscimo: Cada parte de uma cor pesa e parece remendo.
- Extraído também de ui-gosto.md (linha 710)
