---
id: G-091
tipo: gosto
titulo: Skeleton na hora do clique, no formato do conteúdo
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração); complemento dos cabeçalhos reais: regra da escrita na hora (gatilho 1)
aprovado_em: 2026-12-21
tags: [gosto, ui, estado, skeleton, tabela]
---

# G-091 · Skeleton na hora do clique, no formato do conteúdo

## Regra
No clique, a área que vai mudar mostra o skeleton na hora (sem atraso), no formato e na quantidade do conteúdo; um componente de skeleton por front. Skeleton de tabela mostra os cabeçalhos reais da tabela que vai carregar, nunca um rótulo genérico ("Coluna"); só as linhas ficam em skeleton.

## Por quê
Se espera a resposta, parece que o clique não pegou. Cabeçalho genérico que troca pelo nome real ao carregar faz a tela piscar (G-040), e os títulos já são conhecidos antes dos dados.

## Quando vale
Qualquer troca de conteúdo que espera dados (G-040).

## Como aplicar
- Faz: mostrar o skeleton no clique, com o formato e a quantidade do conteúdo; usar o componente único de skeleton do front.
- Faz: na tabela, o skeleton já traz os títulos reais das colunas, na mesma ordem e largura da tabela carregada.
- Não faz: esperar a resposta para mostrar algo ou usar spinner genérico.
- Não faz: cabeçalho de mentira ("Coluna", barra cinza) no lugar do título da coluna.

## Evidência
- "Para mim seria quase um preview e ele vai dar um load no conteúdo" (2026-12-11)
- "Por mim bota os titulos reais!" (2026-12-21, skeleton da tabela de Depósitos do backoffice, que mostrava "Coluna" em todos os cabeçalhos e piscava ao trocar pelos nomes reais)
- Extraído de ui-gosto.md (linhas 310, 313-317)
