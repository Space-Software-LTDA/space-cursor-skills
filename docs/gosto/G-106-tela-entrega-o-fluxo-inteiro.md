---
id: G-106
tipo: gosto
titulo: Cada tela entrega o fluxo inteiro desenhado, com instâncias do componente de origem
escopo: global
para_quem: [quem planeja a rodada de telas, quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-22
substitui:
substituido_por:
gatilho: 1 (correção do dono)
aprovado_por: regra da escrita na hora (metodo-agentes §7.9)
aprovado_em: 2026-12-22
tags: [gosto, ui, tela, fluxo, componente, instancia, dica, folha-lateral, modal]
---

# G-106 · Cada tela entrega o fluxo inteiro desenhado, com instâncias do componente de origem

## Regra
Cada tela entrega o fluxo inteiro desenhado: a dica ao passar o mouse, o menu, a folha lateral e o modal que ela abre, mesmo quando são iguais aos de outra página. Cada peça repetida é instância do componente de origem, nunca cópia. Escrever na legenda que "abre a mesma de lá" não conta como feito.

## Por quê
O que se constrói é o fluxo, não telas soltas: sem as peças desenhadas, o dono não consegue percorrer a tela e o comportamento pedido se perde numa anotação. A instância evita o custo da repetição: a mudança é feita na fonte e vale em todas; com cópia, muda-se a cor numa tela e a outra fica para trás.

## Quando vale
Em toda tela desenhada ou redesenhada, principalmente nas que juntam dados de outras páginas (G-102), em que é tentador só apontar para a origem.

## Como aplicar
- Faz: listar, antes de desenhar, tudo o que a tela abre (passar o mouse, clicar, menu) e desenhar cada item junto dela.
- Faz: se a peça já existe em outra página, torná-la componente e usar a instância, trocando só os dados do exemplo.
- Faz: mudar a aparência no componente de origem, nunca na instância de uma tela só.
- Faz: na entrega, dizer que está parcial o que só tem anotação; o revisor confere cada comportamento pedido contra o desenho.
- Não faz: marcar como feito um clique, uma dica ou uma folha que só aparece na legenda.
- Não faz: copiar a peça de outra página e editar a cópia.

## Evidência
- "a gente não está construindo apenas telas novas, a gente está construindo o fluxo todo. E o fluxo todo exige você colocar os tooltips, mesmo que sejam iguais. Obviamente, a alteração ela precisa ser feita no componente, para a gente não ficar com tela duplicada. Ai, nossa, eu troquei a cor aqui e não troquei lá. Não. Tem que ser o componente justamente para a gente trocar na fonte e trocar em tudo. Porém, tem que ter o fluxo completo." (dono, 2026-12-22, redesenho do backoffice no projeto bet)
- Caso que originou: na ficha do usuário, a folha lateral que abre ao clicar no saque tinha virado só um texto na legenda, marcado como feito.

## Relacionados
- [G-102](G-102-tela-que-junta-reaproveita-a-origem.md) · a tela que junta dados reaproveita a página de origem; aqui, o reaproveitado também aparece desenhado
- [G-036](G-036-mesma-coisa-mesma-forma.md) · um componente por coisa; aqui, a peça repetida é instância dele
