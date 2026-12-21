---
id: G-065
tipo: gosto
titulo: A busca abre sempre vazia
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, tabela, filtro]
---

# G-065 · A busca abre sempre vazia

## Regra
A caixa de busca nunca é guardada (nem sessão, nem URL, nem preferência).

## Por quê
A lista voltava filtrada pelo e-mail buscado em outro momento.

## Quando vale
Toda caixa de busca de lista (G-064 define o resto do estado da lista).

## Como aplicar
- Faz: abrir a busca sempre vazia.
- Não faz: guardar o texto da busca em sessão, URL ou preferência.

## Evidência
- "o input de texto de busca, ele nao pode SALVAR, isso tem que vir sempre vazio!" (2026-10-23)
- Extraído de ui-gosto.md (linha 324)
