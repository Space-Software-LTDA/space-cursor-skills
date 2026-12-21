---
id: G-024
tipo: gosto
titulo: A informação mora no bloco do assunto dela
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 1 (correção do dono)
aprovado_por: regra da escrita na hora (metodo-agentes §7.9)
aprovado_em: 2026-12-21
complementado_em: 2026-12-21 (extração, "Pode mandar todos!")
tags: [gosto, ui, organizacao, bloco]
---

# G-024 · A informação mora no bloco do assunto dela

## Regra
Cada informação fica no bloco do assunto a que pertence: o que é de bônus no card de bônus, o que é de pagamento no bloco de pagamento, o que é do jogador no bloco do jogador.
Dados do mesmo assunto ficam agrupados numa célula ou coluna; nada de colunas que parecem duas tabelas na mesma linha.

## Por quê
Quem procura o bônus olha o card de bônus. Informação no bloco errado não é achada ou aparece repetida.

## Quando vale
Folhas, fichas e modais divididos em blocos por assunto.

## Como aplicar
- Faz: "Saldo de bônus · R$ 0,00 → R$ 100,00" dentro do card "Bônus e rollover"; agrupar numa célula ou coluna os dados do mesmo assunto.
- Não faz: saldo de bônus no bloco do jogador, longe do card de bônus; a mesma informação em dois blocos; espalhar o mesmo assunto em colunas que parecem duas tabelas na mesma linha.

## Evidência
- "o valor do bonus pode entrar dentro do card de bonus!" (2026-12-21, redesenho do backoffice, Depósitos)
- Sem fala do dono achada; regra vinda de ui-gosto.md (linha 688)
- Por quê do acréscimo: Leitura confusa.
- Extraído também de ui-gosto.md (linha 688)
