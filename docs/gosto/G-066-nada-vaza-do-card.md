---
id: G-066
tipo: gosto
titulo: Nada vaza do card
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
complementado_em: 2026-12-23 (margem mantida antes das reticências, escrita na hora)
tags: [gosto, ui, tabela, layout]
---

# G-066 · Nada vaza do card

## Regra
Nenhuma tabela passa da largura do card; texto comprido corta com reticências e o inteiro vai na dica. O corte acontece antes da margem: o texto nunca encosta na coluna vizinha.

**Interpretação do agente:** valor em dinheiro e selo não são cortados; a coluna alarga ou o nome encurta.

## Por quê
Tabela vazando quebra a tela (caso real 2026-10-21).

## Quando vale
Toda tabela, em todas as larguras de conferência (G-007).

## Como aplicar
- Faz: cortar texto comprido com reticências e mostrar o inteiro na dica.
- Faz: manter a margem entre as colunas também na tela de 1280 e só então cortar com reticências.
- Não faz (interpretação): cortar valor em dinheiro ou selo com reticências.
- Não faz: deixar a tabela passar da largura do card.

## Evidência
- "Da uma margem de espaço e coloca .... quando nao couber mais" (dono, 2026-12-23, redesenho do backoffice no projeto bet), em resposta ao achado: textos e valores quase encostando em tela de 1280. Não cortar dinheiro nem selo é leitura do agente.
- "comeu a borda!" (sem data achada)
- Extraído de ui-gosto.md (linhas 564, 605, 638)

## Relacionados
- [G-104](G-104-texto-da-tabela-nao-encosta-na-borda.md) · texto da tabela não encosta na borda
- [G-105](G-105-tela-usa-o-espaco-disponivel.md) · sem reticências com espaço sobrando ao lado
