# Exemplos — redesign

> Casos reais. Os nomes de tela são do projeto de origem; o padrão vale para qualquer produto.

## Anti-exemplo: uma tela em nove rodadas

Redesenho de uma fila de operação num painel admin (dez/2026).

| O que aconteceu | Fase que evita |
|-----------------|----------------|
| Desenho começou antes de saber o que o sistema tem; por 8 rodadas a tela mostrou campos e ações que não existiam, desfeitos na 9ª | 3 — Levantamento |
| Sete agentes frios por tela (plano, validação do plano, desenho, crítico, correção, revisor de gosto, acabamento); cada um releu a mesma base | 4 — Pacote; leis (no máximo 3 por tela) |
| O revisor sem contexto não sabia o que já estava aprovado, apontou o aprovado como problema e o corretor aplicou ("tirou a moldura") | 7 — congelado vira pergunta |
| A fala do dono passou pelas palavras do Controlador no pedido de cada agente; a conversa foi compactada 24 vezes e reclamações voltaram | 8 — fala em itens, com as palavras dele |
| Sem teto de rodadas | 7 — teto de 2 |
| Uma conversa de dias, com forks que levavam o histórico inteiro | Leis — uma sessão por tela |

## Exemplo: a esteira enxuta

Nas telas seguintes do mesmo redesenho, o que funcionou: pacote curto escrito pelo Controlador, um desenhista, uma revisão, OK do dono por tela. É a ordem das fases 4 a 8.

## Bons e maus usos de DS

Não copiar regra para cá. Os casos de uso bom e ruim de DS estão nos exemplos de:
- `product-from-idea` — módulo 07 (design system), `examples/`;
- `create-feature` — `exemplos/README.md`, fases 5 e 9;
- os `G-` vigentes ([`../../docs/gosto/README.md`](../../docs/gosto/README.md)), cada um com a evidência.

Na fase 4, o pacote cita o `G-` pelo id; o caso concreto fica aqui só quando um redesenho real gerar um.
