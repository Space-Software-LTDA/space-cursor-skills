---
id: G-105
tipo: gosto
titulo: A tela usa o espaço disponível; a largura toda é repartida entre as colunas
escopo: global
para_quem: [quem desenha tela, quem faz front, quem mantém o DS, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 1 (fala do dono, escrita na hora, metodo-agentes §7.9)
aprovado_por: dono (fala na evidência)
aprovado_em: 2026-12-21
complementado_em: 2026-12-22 (caixa com sobra no fim, escrita na hora); 2026-12-22 (evidência, tabela de Apostas da ficha)
tags: [gosto, ui, tabela, espacamento, largura, revisao]
---

# G-105 · A tela usa o espaço disponível; a largura toda é repartida entre as colunas

## Regra
A tela usa o espaço disponível. Espaço vago é ruim. Numa tabela (e em qualquer bloco), a largura toda é repartida entre as colunas:
- nenhum vão grande entre colunas;
- nenhuma coluna apertada ou com texto cortado enquanto sobra espaço ao lado;
- a linha de total não fica quase vazia.

Quando uma coluna sai (por exemplo, Jogador sai da tabela na ficha do usuário), as que ficam crescem para ocupar a largura, em vez de deixar sobra. Vale também para cards e folhas.

Caixa ou card com sobra vazia no fim: ou o conteúdo é distribuído pela largura, ou a caixa fica mais estreita. Ela não precisa ocupar toda a largura disponível se o conteúdo não enche.

## Por quê
Sobra de um lado e aperto do outro é espaço mal repartido: a tela parece inacabada e o texto apertado cansa e é cortado sem precisar. O erro nasce quando a tabela é copiada de outra tela com colunas a mais ou a menos e as larguras ficam as da origem. G-020 proíbe o buraco no layout; esta regra leva o mesmo critério para dentro da tabela, coluna a coluna.

## Quando vale
Em toda tabela de qualquer tela (lista principal, tabelas dentro de folhas, cards e modais, tabelas de total) e em todo bloco que reparte largura: fileira de cards, folha lateral.

## Como aplicar
- Faz: repartir a largura pelo conteúdo de cada coluna; coluna de texto longo ganha o espaço, coluna de valor curto fica justa.
- Faz: ao tirar, esconder ou acrescentar uma coluna, refazer as larguras de todas as que ficam.
- Faz: o revisor confere no print cada tabela da tela, não só a que mudou, e aponta onde há sobra e onde há aperto.
- Faz: na linha de total, ocupar a largura (valores sob as colunas certas), sem uma linha quase vazia.
- Não faz: deixar vão grande entre colunas, coluna com texto cortado ou em reticências com espaço sobrando ao lado, ou largura copiada da tela de origem sem conferir.
- Não faz: julgar a repartição pela árvore de nós; só o print mostra (G-007).

## Evidência
- **Reclamação repetida:** "tanto espaço vago entre as primeiras colunas, e a ultima ficou espremida! [...] as ultimas duas colunas ficaram APERTAAADAS e as primeiras ficou sobando pra carai" (dono, 2026-12-22, redesenho do backoffice no projeto bet, tabela de Apostas da ficha do usuário)
- **Reclamação repetida:** "continua desalinhado! espaço grande no final! a distribuição desses cards nao ta certo aqui [...] imagino que em outrios lugares tambem! ou entao reduz a largura do card completo! ao invez de ele ocupar toooda a largura disponivel" (dono, 2026-12-22, redesenho do backoffice no projeto bet, caixa de antes → depois no Histórico da ficha do usuário). Procurar o mesmo defeito nas outras telas (G-001).
- "lembre-se de usar o espaço disponivel! isso é regra tambem" e "espaço vago é ruim" (dono, 2026-12-21, redesenho do backoffice; no projeto bet, tabela de Saques na ficha do usuário)
- "o texto parece ta apertado, a coluna ta apertada" (dono, 2026-07-23)
- "tá sobrando coluna [...] Saques também, tá sobrando espaço pra caramba" (dono, 2026-12-18, redesenho do backoffice no projeto bet)

## Relacionados
- [G-020](G-020-sem-espaco-vazio.md) · espaço vazio sem função é proibido
- [G-104](G-104-texto-da-tabela-nao-encosta-na-borda.md) · texto da tabela não encosta na borda
- [G-007](G-007-conferir-olhando.md) · conferir olhando o print
- [G-039](G-039-alinhado-e-no-ritmo.md) · alinhado e no ritmo
