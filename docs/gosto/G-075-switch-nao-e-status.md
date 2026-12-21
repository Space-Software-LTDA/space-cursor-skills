---
id: G-075
tipo: gosto
titulo: Switch não é status
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, tabela, status]
---

# G-075 · Switch não é status

## Regra
Switch só liga/desliga; o estado e os erros ficam numa coluna Status (selo ícone + texto), nunca ao lado do nome.

## Por quê
O switch sozinho apagou as mensagens de erro.

## Quando vale
Listas com itens ativáveis e estados de erro.

## Como aplicar
- Faz: usar o switch só para ligar/desligar e mostrar estado e erros numa coluna Status com selo de ícone + texto (G-008).
- Não faz: deixar o switch como único sinal de estado ou ao lado do nome.

## Evidência
- "Você apagou as mensagens de erro!" (sem data achada)
- Extraído de ui-gosto.md (linhas 589, 634)
