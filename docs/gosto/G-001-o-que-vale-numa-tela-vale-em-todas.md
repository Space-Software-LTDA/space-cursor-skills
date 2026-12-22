---
id: G-001
tipo: gosto
titulo: O que vale numa tela vale em todas
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-20
substitui:
substituido_por:
gatilho: seed (lote 1, base do revisor do dono)
aprovado_por: dono ("Todos ok")
aprovado_em: 2026-12-20
complementado_em: 2026-12-21 (extração, "Pode mandar todos!"); 2026-12-22 (evidência, abas da mesma ficha)
tags: [gosto, ui]
---

# G-001 · O que vale numa tela vale em todas

## Regra
Corrigir um defeito ou aplicar um ajuste em todas as telas irmãs, todos os produtos e todos os componentes iguais, não só no exemplo apontado.

## Por quê
Corrigir só o exemplo obriga o dono a achar o mesmo defeito tela por tela.

## Quando vale
Toda correção visual ou de comportamento.

## Como aplicar
- Faz: procurar o mesmo padrão no sistema inteiro antes de entregar.
- Não faz: entregar só a tela citada.

## Evidência
- Caso de 2026-12-22 (redesenho do backoffice no projeto bet): o fundo dos blocos foi corrigido em duas abas da ficha do usuário e não na aba Dados; o dono achou ("por que isso passou batido?"). Abas da mesma tela também são irmãs.
- "Ajusta isso em todos os provedores" (2026-11-12)
- "Pedido numa tela vale para o mesmo componente em todas as telas" (ui-gosto.md, linha 63)
- "O que ele pede numa tela vale para todas, e corrigir só o exemplo é falha" (agente miguel, linha 16)
- Erro repetido: "no depósito nós não temos esse tooltip [...] de histórico igual tem no saque. Lembre-se, quando fizer um canto, tem que fazer no outro" e "você arrumou [a rolagem] no histórico do depósito, não arrumou no saque [...] Na linha do tempo do saque tá igual. Tem que ajustar lá também" (2026-12-21, redesenho do backoffice, Depósitos × Saques)
