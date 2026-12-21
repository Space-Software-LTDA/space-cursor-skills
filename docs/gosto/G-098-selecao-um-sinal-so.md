---
id: G-098
tipo: gosto
titulo: Seleção com um sinal só; fundo e borda juntos só em card de escolha única
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 2 (decisão numa escolha)
aprovado_por: dono, 2026-12-21, "Aprovo"
aprovado_em: 2026-12-21
tags: [gosto, ui, selecao, cor]
---

# G-098 · Seleção com um sinal só; fundo e borda juntos só em card de escolha única

## Regra
Em lista, aba, chip e barra lateral, o item selecionado ganha **um sinal só**: borda primária de 1 px **ou** fundo suave (`primary-soft`), o mesmo em todo o produto. Em **card de escolha única** (plano, forma de pagamento, opção grande em que só um vale), o selecionado ganha fundo suave **e** borda primária. Brilho e anel nunca.

## Por quê
Lista, aba e chip se repetem muito na tela: dois sinais em cada um gastam a cor primária, que precisa ser rara para chamar atenção. No card de escolha única o clique é a decisão da tela e precisa ficar bem visível ("vibrante"). É o padrão de mercado (Linear, Stripe, Material).

## Quando vale
Todo estado selecionado, em qualquer produto.

## Como aplicar
- Faz: um sinal só em lista, aba, chip e barra lateral; fundo + borda no card de escolha única; o mesmo padrão em todas as telas (G-036).
- Não faz: fundo + borda em item de lista ou aba; anel, brilho ou sombra colorida em qualquer seleção (G-038); um padrão de seleção diferente por tela.

## Evidência
- "Quando aperta ele fica vibrante, bonito" (log 2026-12-12, card de escolha com fundo e borda)
- Contradição com a regra "borda OU fundo, nunca os dois" (ui-gosto.md e DS do bet) decidida pelo dono em 2026-12-21: "Aprovo" à proposta "um sinal só em lista, aba, chip e barra lateral; fundo mais borda só em card de escolha única".
- Extraído de ui-gosto.md (linhas 138-143, 345-350), candidato #65 da extração.
