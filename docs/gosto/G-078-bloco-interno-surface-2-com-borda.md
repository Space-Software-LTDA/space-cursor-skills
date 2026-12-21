---
id: G-078
tipo: gosto
titulo: Bloco dentro de card, folha ou modal = surface-2 + borda
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, cor, superficie]
---

# G-078 · Bloco dentro de card, folha ou modal = surface-2 + borda

## Regra
Resumo ou bloco interno usa a superfície um degrau acima (surface-2) + borda, nunca o fundo da página nem card sobre card sem contorno.

## Por quê
Cor que já existe no DS e lê bem.

## Quando vale
Blocos dentro de card, folha ou modal.

## Como aplicar
- Faz: usar surface-2 com borda no bloco interno.
- Não faz: usar o fundo da página no bloco interno ou card sobre card sem contorno.

## Evidência
- "esse fundo em contraste com o texto branco da direita não tá agradável!" (log 2026-12-19)
- Extraído de ui-gosto.md (linhas 168-169, 748) / agente miguel (linha 72)
