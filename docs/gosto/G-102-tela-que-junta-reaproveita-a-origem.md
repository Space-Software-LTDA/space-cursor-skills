---
id: G-102
tipo: gosto
titulo: Tela que junta dados de outras reaproveita a página de origem
escopo: global
para_quem: [quem planeja a ordem das telas, quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 2 (decisão do dono)
aprovado_por: regra da escrita na hora (metodo-agentes §7.9)
aprovado_em: 2026-12-21
complementado_em:
tags: [gosto, ui, tela, componente, reaproveitamento, ordem-de-trabalho]
---

# G-102 · Tela que junta dados de outras reaproveita a página de origem

## Regra
A tela que junta dados de outras (por exemplo, a ficha do usuário, que mostra apostas, depósitos e saques) usa as mesmas tabelas e componentes definidos nas páginas de origem. Desenha-se e aprova-se primeiro a página de origem; a tela que junta vem depois e reaproveita, sem desenho próprio dessas partes.

## Por quê
Definir uma vez e não divergir: se a ficha desenhar a própria tabela de apostas, passam a existir duas formas da mesma coisa, e toda mudança tem de ser feita duas vezes. Complementa G-036 (um componente por coisa) com a ordem do trabalho: a origem primeiro.

## Quando vale
Ao planejar a ordem de um redesenho e ao desenhar telas de detalhe ou agregadoras (ficha de cliente, painel de conta, resumo) que mostram listas de outras áreas.

## Como aplicar
- Faz: fechar antes as páginas de origem (Apostas, Depósitos, Saques) e, na ficha, usar a mesma tabela, as mesmas colunas e os mesmos componentes, só filtrados pela entidade (G-050).
- Faz: se a ficha precisar de algo diferente, mudar na origem (variante do componente) e reaproveitar.
- Não faz: desenhar a ficha antes das origens; criar na ficha uma tabela própria para dados que têm página.

## Evidência
- "Vamos pular KYC e usuarios e vamos para a tela de apostas! [...] usuarios por que boa parte das colunas e tabelas que ele recebe sao colunas de outras paginas, como apostas, depositos e saques! entao definimos em outros lugares e depois usamos praticamente o mesmo componente no usuario!" (2026-12-21, redesenho do backoffice; no projeto bet, decisão D-009)
