---
id: G-109
tipo: gosto
titulo: A coluna "Ações" é fixa no fim da tabela
escopo: global
para_quem: [quem desenha tela, quem faz front, quem mantém o DS, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-23
substitui:
substituido_por:
gatilho: 1 (fala do dono, escrita na hora, metodo-agentes §7.9)
aprovado_por: dono (fala na evidência)
aprovado_em: 2026-12-23
tags: [gosto, ui, tabela, acoes, colunas, rolagem]
---

# G-109 · A coluna "Ações" é fixa no fim da tabela

## Regra
A coluna "Ações" é sempre a última da tabela e fica fixa no fim: com rolagem horizontal, as outras colunas rolam e ela continua visível.

**Interpretação do agente:** como não pode ser escondida, ela não entra na lista nem na contagem do botão "Colunas · N de M".

## Por quê
O dono não disse o porquê. Lido do contexto: quem opera a lista precisa alcançar a ação da linha sem rolar até o fim, e o contador só faz sentido com colunas que a pessoa pode ligar e desligar.

## Quando vale
Em toda tabela que tem a coluna "Ações", em todas as larguras de tela.

## Como aplicar
- Faz: fixar a coluna no fim da tabela e conferir no print com a tabela rolada, não só na posição inicial.
- Faz (interpretação): contar no "N de M" só as colunas que a pessoa pode esconder, igual em todas as telas.
- Não faz: deixar "Ações" sumir na rolagem ou ficar no meio da tabela.
- Não faz (interpretação): oferecer "Ações" para esconder ou reordenar no seletor de colunas.

## Evidência
- "Ajustar, a coluna AçÃO é uma coluna FIXA na tabela! mesmo com SCROOL ela sempre fica fixa no final" (dono, 2026-12-23, redesenho do backoffice no projeto bet), em resposta ao achado: o botão "Colunas" ora conta "Ações", ora não. Ficar fora da contagem e da lista é leitura do agente; a fala diz só que a coluna é fixa.

## Relacionados
- [G-017](G-017-acoes-da-linha-em-icone.md) · ações da linha em ícone
- [G-064](G-064-a-lista-volta-como-estava.md) · a lista volta como estava (botão "Colunas · N de M")
- [G-066](G-066-nada-vaza-do-card.md) · nada vaza do card
