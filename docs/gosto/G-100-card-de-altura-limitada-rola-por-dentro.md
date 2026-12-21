---
id: G-100
tipo: gosto
titulo: Card de altura limitada rola por dentro, sem "Ver tudo"
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 1
aprovado_por: regra da escrita na hora
aprovado_em: 2026-12-21
tags: [gosto, ui, painel, detalhe, rolagem]
---

# G-100 · Card de altura limitada rola por dentro, sem "Ver tudo"

## Regra
Card de altura limitada com lista (histórico, linha do tempo) rola dentro do próprio card, com a barra de rolagem visível. Não usar botão "Ver tudo" para expandir a lista.

## Por quê
O "Ver tudo" tem pouca utilidade: é um clique a mais e muda a altura da folha. A rolagem no card mantém o layout estável.

## Quando vale
Painéis (admin): cards com lista curta dentro de folha ou página.

## Como aplicar
- Faz: dar altura fixa ao card e rolar a lista por dentro.
- Faz: mostrar a barra de rolagem no card; a última linha cortada, sozinha, não basta.
- Não faz: botão "Ver tudo · N" que expande o card.
- Não faz: esconder a barra de rolagem.

## Evidência
- "Aqui, nao vejo tanta 'utilidade' desse ver todos! se o card é limitado, é só colocar um scroll no proprio card!" (2026-12-21; folha de um depósito do backoffice, cards "Histórico de depósito" e "Linha do tempo")
- "Mas precisa ter a Barra de rolagem!" (2026-12-21; complemento da mesma fala)
- A rolagem foi feita no depósito e não na linha do tempo do saque: "Tem que ajustar lá também" (2026-12-21; vale nas telas irmãs, G-001)
