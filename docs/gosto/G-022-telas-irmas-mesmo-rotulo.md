---
id: G-022
tipo: gosto
titulo: Telas irmãs mostram a mesma informação com o mesmo rótulo e formato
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
tags: [gosto, ui, padrao, consistencia]
---

# G-022 · Telas irmãs mostram a mesma informação com o mesmo rótulo e formato

## Regra
Quando duas telas irmãs (depósito × saque, aposta × bônus) mostram a mesma informação, ela tem o mesmo rótulo, a mesma ordem e o mesmo formato nas duas. Só muda o que é próprio de cada uma (por exemplo, o saque mostra o limite).

## Por quê
Rótulo ou formato diferente para a mesma coisa faz o dono parar e comparar, e parece erro. G-001 manda levar a correção para as irmãs; esta regra manda que elas já nasçam iguais.

## Quando vale
Cards, blocos de informação, colunas e resumos que aparecem em mais de uma tela do mesmo tipo.

## Como aplicar
- Faz: "Depósitos em 24 h · 1 · R$ 200,00" e "Saques em 24 h · 1 de 3 · R$ 3.400,00" (mesma janela, mesmo formato; o saque acrescenta o limite).
- Não faz: "Depósitos hoje" numa tela e "Saques em 24H" na outra; quantidade num card e valor no outro.

## Evidência
- "Note a falta de Padrao entre os dois cards! 1 de saque e outro de Deposito [...] 'Depositos Hoje' 1 - VALOR [...] 'Saques em 24H' 1 de 3" (2026-12-21, redesenho do backoffice, Depósitos)
- GO-HINT-TYPES: "Mesmo dado, mesma dica" (ui-gosto.md, linha 671)
