---
id: G-107
tipo: gosto
titulo: Botão de ação começa com verbo
escopo: global
para_quem: [quem desenha tela, quem escreve texto de tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-22
substitui:
substituido_por:
gatilho: 3 (ordem explícita, "tem que virar regra")
aprovado_por: regra da escrita na hora (metodo-agentes §7.9)
aprovado_em: 2026-12-22
tags: [gosto, ui, botao, menu, texto, verbo, nome]
---

# G-107 · Botão de ação começa com verbo

## Regra
O rótulo de um botão que executa uma ação começa com verbo no infinitivo ("Ajustar saldo", "Recusar", "Exportar"), nunca com substantivo ("Ajuste de saldo"). O mesmo vale para o item de menu que executa uma ação. A mesma ação tem o mesmo nome em toda tela.

## Por quê
O dono não disse o porquê; deu a regra.

## Quando vale
Em todo botão ou item de menu que executa uma ação, em qualquer produto.

Não vale para:
- nome de registro ou de página: "Ajuste de saldo · +R$ 50,00" no Histórico continua substantivo;
- filtro, aba e título de bloco.

**Interpretação do agente, que a fala não diz:** a lista do que fica de fora, a extensão ao item de menu e a igualdade de nome entre telas. A igualdade vem do caso que originou a regra.

## Como aplicar
- Faz: escrever o que o clique faz, com o verbo na frente: "Ajustar saldo", "Recusar", "Exportar".
- Faz: antes de dar nome a um botão, ver como a mesma ação se chama nas outras telas e usar o mesmo nome.
- Não faz: "Ajuste de saldo" num botão.
- Não faz: "Ajuste de saldo…" numa tela e "Ajustar saldo…" em outra, para a mesma ação.

## Evidência
- "prefiro verbo! \"Ajustar\" botoes de ação tem que ser VERBO / inlcuisve isso temm que virar regra! a questao do VERBO! / Entao vira Ajustar Saldo!" (dono, 2026-12-22, redesenho do backoffice no projeto bet)
- Caso que originou: o mesmo botão aparecia como "Ajuste de saldo…" nas folhas laterais e "Ajustar saldo…" na ficha do usuário.
- Registro no projeto bet: `docs/demandas/2026-12-14-redesenho-backoffice/etapas/18/depositos-rodada-dono.md`, linha R55 (branch `docs/2026-12-14-redesenho-backoffice`)

## Relacionados
- [G-036](G-036-mesma-coisa-mesma-forma.md) · a mesma coisa tem a mesma forma em todo lugar; aqui, a mesma ação tem o mesmo nome
- [G-108](G-108-titulo-e-substantivo.md) · título é substantivo; botão leva verbo
