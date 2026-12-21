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
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, estado, skeleton]
---

# G-091 · Skeleton na hora do clique, no formato do conteúdo

## Regra
No clique, a área que vai mudar mostra o skeleton na hora (sem atraso), no formato e na quantidade do conteúdo; um componente de skeleton por front.

## Por quê
Se espera a resposta, parece que o clique não pegou.

## Quando vale
Qualquer troca de conteúdo que espera dados (G-040).

## Como aplicar
- Faz: mostrar o skeleton no clique, com o formato e a quantidade do conteúdo; usar o componente único de skeleton do front.
- Não faz: esperar a resposta para mostrar algo ou usar spinner genérico.

## Evidência
- "Para mim seria quase um preview e ele vai dar um load no conteúdo" (2026-12-11)
- Extraído de ui-gosto.md (linhas 310, 313-317)
