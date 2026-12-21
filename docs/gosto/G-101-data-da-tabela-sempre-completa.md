---
id: G-101
tipo: gosto
titulo: Coluna de data mostra a data completa, nunca só a hora
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 1 (correção do dono)
aprovado_por: regra da escrita na hora (metodo-agentes §7.9)
aprovado_em: 2026-12-21
complementado_em: 2026-12-21 (preferência pelo rótulo "Data")
tags: [gosto, ui, tabela, data]
---

# G-101 · Coluna de data mostra a data completa, nunca só a hora

## Regra
Toda coluna de data numa tabela ou lista mostra o dia e a hora juntos (por exemplo, "21/12 14:32"), mesmo quando o evento é de hoje. Nunca só a hora.

## Por quê
Só a hora obriga a deduzir o dia e incomoda o dono ("me dá uma certa agonia"); numa lista que mistura dias, a hora sozinha é ambígua. A posição da coluna é outra regra (G-026); as colunas pelo evento, G-090.

## Quando vale
Colunas de data e hora em tabelas e listas (transações, eventos, históricos), em qualquer posição.

## Como aplicar
- Faz: dia/mês e hora em toda linha, no mesmo formato da tela irmã (G-022).
- Não faz: mostrar só "14:32" para os eventos de hoje; trocar a data por "hoje" ou por tempo relativo sem a data.

## Evidência
- "essa data [na extrema] direita que tem na tabela me dá uma certa agonia [...] tá só o horário, não acho legal. Para mim tem que ter a data completa [...] um dia ali" (2026-12-21, redesenho do backoffice, Depósitos)
- Complemento (não muda a regra): o dono prefere o rótulo "Data" para a coluna de data. "Mantem solicitado MAAS confesso que prefiro Data!" (2026-12-21, redesenho do backoffice, Saques × Depósitos; no bet ficou "Solicitado" em Saques, decisão D-008 do projeto)
