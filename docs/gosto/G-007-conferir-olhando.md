---
id: G-007
tipo: gosto
titulo: Conferir olhando a imagem
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-20
substitui:
substituido_por:
gatilho: seed (lote 1, base do revisor do dono)
aprovado_por: dono ("Todos ok")
aprovado_em: 2026-12-20
complementado_em: 2026-12-21 (lote 1 da extração, "Todos ok"); 2026-12-21 (extração, "Pode mandar todos!")
tags: [gosto, ui]
---

# G-007 · Conferir olhando a imagem

## Regra
Conferir tela pela imagem (print em detalhe), nunca só lendo a estrutura de nós ou o código.
Para cada peça, exportar o PNG do canvas e o print logado do estado real (modal aberto, menu aberto, hover), comparar item a item e com uma tela irmã aprovada. A entrega leva os pares. No admin, conferir em 1280, 1536 e 1920 (1536 = monitor do dono a 125%).

## Por quê
Telas "aprovadas" por leitura chegaram erradas.

## Quando vale
Toda entrega visual e toda revisão.

## Como aplicar
- Faz: print inteiro e de cada parte, com zoom; levar na entrega os pares canvas × print, em todos os estados e nas três larguras do admin.
- Não faz: aprovar pela árvore de nós; validar só em 1440; dar a suíte verde como prova sem comparar com o canvas.

## Evidência
- "lembra de validar com IMAGENS" (2026-11-28)
- "quando você fizer um componente novo baseado no PENCIL você OBRIGATORIAMENTE [...] PRECISA comparar os dois VISUALMENTE SEMPRE!" (2026-11-26, citada em ui-gosto.md)
- "VERGONHOSA!" (log 2026-11-26)
- Por quê do acréscimo: suíte verde sem comparar entregou telas fora do canvas; validar só em 1440 deixou tabela vazar do card.
- Extraído de ui-gosto.md (linhas 65-72, 561-564)
- "Ver para crer. Eu exijo que os revisores avaliem visualmente" (agente miguel, linhas 23, 31)
- "Revisão visual só pelo HTML ou pelo código não vale" (ui-gosto.md, linha 65)
