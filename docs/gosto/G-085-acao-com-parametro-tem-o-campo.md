---
id: G-085
tipo: gosto
titulo: Ação com parâmetro tem o campo
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, botao, formulario]
---

# G-085 · Ação com parâmetro tem o campo

## Regra
Ação que depende de um valor (por exemplo, qual rollover) abre modal com o campo dele.

## Por quê
A pessoa não sabe o que vai acontecer.

## Quando vale
Ações cujo resultado depende de um valor escolhido.

## Como aplicar
- Faz: abrir modal com o campo do valor antes de executar a ação.
- Não faz: executar a ação com valor implícito.

## Evidência
- Sem fala do dono achada; regra vinda de ui-gosto.md (linha 696)
- Extraído de ui-gosto.md (linha 696)
