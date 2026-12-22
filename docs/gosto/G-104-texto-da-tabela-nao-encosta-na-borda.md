---
id: G-104
tipo: gosto
titulo: Em toda tabela, o texto nunca encosta na borda
escopo: global
para_quem: [quem desenha tela, quem faz front, quem mantém o DS, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 1 (fala do dono, escrita na hora, metodo-agentes §7.9)
aprovado_por: dono (fala na evidência)
aprovado_em: 2026-12-21
tags: [gosto, ui, tabela, espacamento, revisao]
---

# G-104 · Em toda tabela, o texto nunca encosta na borda

## Regra
Em toda tabela, o texto nunca encosta na borda:
- a primeira coluna tem pelo menos 8 px de respiro à esquerda;
- a última coluna tem pelo menos 12 px de respiro à direita.

Vale no cabeçalho, nas linhas e no total. Quando uma coluna some (por exemplo, uma coluna vazia escondida), a nova última coluna herda o respiro.

## Por quê
Texto colado na borda parece cortado e torto, e é a "agonia visual" que faz o usuário desconfiar da tela (G-039, G-040). O erro nasce quando a coluna muda (some, troca de ordem) e o respiro ficou na coluna antiga, por isso passa despercebido por quem só olha a coluna que mexeu.

## Quando vale
Em toda tabela de qualquer tela: lista principal, tabelas dentro de folhas laterais, de cards e de modais, e tabelas de total.

## Como aplicar
- Faz: antes de entregar e na revisão, olhar no print a borda esquerda e a direita de cada tabela, inclusive as que estão dentro de folhas e de cards.
- Faz: o revisor confere a borda em toda tabela da tela, não só na que mudou.
- Faz: ao esconder ou tirar uma coluna, passar o respiro para a nova primeira ou última coluna.
- Não faz: julgar o respiro pela árvore de nós ou pelo componente; só o print mostra (G-007).

## Evidência
- "Comeu a borda aqui, ele nao reclamou disso?" (dono, 2026-12-21, redesenho do backoffice; no projeto bet, tabelas de transações da página Apostas)
- "NOVAMENTE o espaçaento/margin por que isso aconteceu? ele nao identificou o problema? já é a segunda vez" (dono, 2026-12-21, redesenho do backoffice; no projeto bet, tabela Contas ligadas da página Risco)
- O revisor sem contexto não apontou nenhuma das duas.

## Relacionados
- [G-039](G-039-alinhado-e-no-ritmo.md) · alinhado e no ritmo
- [G-007](G-007-conferir-olhando.md) · conferir olhando o print
- [G-010](G-010-revisor-antes-do-dono.md) · revisor antes do dono
