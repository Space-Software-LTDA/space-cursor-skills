---
id: G-044
tipo: gosto
titulo: Seção = card com cabeçalho e conteúdo juntos
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
complementado_em: 2026-12-22 (paginação embaixo da tabela, escrita na hora)
tags: [gosto, ui, layout]
---

# G-044 · Seção = card com cabeçalho e conteúdo juntos

## Regra
Cada seção é um card: título (ícone + nome), filtros e ações no topo, em uma linha quando couber; tabela e paginação dentro do mesmo card, com a paginação embaixo da tabela. Na linha com busca, a busca ocupa a largura que sobra.

## Por quê
Assunto, controle e conteúdo lidos juntos; paginação solta parece de outra seção (do contexto).

## Quando vale
Toda seção de página com lista ou tabela.

## Como aplicar
- Faz: pôr título, filtros, tabela e paginação no mesmo card; deixar a busca ocupar a largura que sobra.
- Não faz: deixar a paginação ou os filtros soltos fora do card da seção; busca com largura fixa e espaço sobrando.

## Evidência
- "joga pra baixo!" (dono, 2026-12-22, redesenho do backoffice no projeto bet), sobre o rodapé "Exibindo 1 a 10", que estava acima da tabela de Depósitos da ficha do usuário
- "a barra de pesquisa tem que ocupar a largura total disponível" (sem data achada)
- Extraído de ui-gosto.md (linhas 579, 601, 625)
