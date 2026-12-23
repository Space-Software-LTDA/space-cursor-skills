---
id: G-108
tipo: gosto
titulo: Título é substantivo, curto, sem verbo conjugado nem pergunta
escopo: global
para_quem: [quem desenha tela, quem escreve texto de tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-23
substitui:
substituido_por:
gatilho: 3 (ordem explícita, "precisamos ter uma regra para os titulos")
aprovado_por: dono, 2026-12-23, "Aprovei a regra!"
aprovado_em: 2026-12-23
tags: [gosto, ui, titulo, texto, substantivo, nome, tabela, card]
---

# G-108 · Título é substantivo, curto, sem verbo conjugado nem pergunta

## Regra
Título é substantivo, com ou sem complemento, de 1 a 3 palavras sem contar "de/do/da". Sem verbo conjugado, sem pergunta, sem "este/ela/agora" e sem símbolo.

Exceções: modal de confirmação e nome de métrica do dicionário.

É a irmã da G-107: **botão leva verbo, título leva substantivo.**

## Por quê
O título dá nome ao conteúdo; o botão diz o que o clique faz. Título em forma de pergunta ou de frase fica feio e demora mais para ler. Motivo tirado do contexto: o dono chamou "Por que foi pedido" de horrível e achou "Motivo do KYC" muito melhor.

## Quando vale
Título de página, bloco, card, lateral e coluna de tabela, em qualquer produto.

## Como aplicar
- Faz: testar pondo "o/a/os/as" na frente. "O motivo do KYC" funciona; "o por que foi pedido", não.
- Faz: trocar a pergunta pelo substantivo que a responde:

| Em vez de | Usar |
|---|---|
| por que | Motivo |
| como | Cálculo ou Regra |
| quem | Responsável |
| o que mudou | Alteração |
| de onde | Origem |
| quando | Data ou Prazo |

- Pode: particípio usado como adjetivo ("Contas ligadas", "Dados informados").
- Pode: contador ao lado do título ("Contas ligadas · 2").
- Não faz: "Por que foi pedido" (vira "Motivo do KYC"); "×" ou "→" no título.

## Evidência
- "que titulo HORRIVEL! precisamos ter uma regra para os titulos igual fizemos a regra do VERBO" (dono, 2026-12-23, redesenho do backoffice no projeto bet), sobre o bloco "Por que foi pedido" da análise do KYC
- "SObre o titulo, exato, motivo do KYC é muito melhor do que Por que foi pedido / Mas linguisticamente qual seria a regra?" (dono, 2026-12-23, mesma conversa)
- "Aprovei a regra! escreve na memoria e altera ! no sistema todo! e coloca no dicionari" (dono, 2026-12-23, mesma conversa). O texto da regra é do agente; onde vale, o teste, a tabela de troca, o particípio, o contador e os símbolos foram mostrados ao dono antes do OK.

## Relacionados
- [G-107](G-107-botao-de-acao-comeca-com-verbo.md) · botão de ação começa com verbo
- [G-086](G-086-rotulo-do-dicionario-nada-coloquial.md) · o rótulo vem do dicionário do produto
- [G-087](G-087-o-mais-curto-possivel-o-obvio-nao-se-escreve.md) · o mais curto possível
