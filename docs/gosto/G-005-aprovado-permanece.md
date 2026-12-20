---
id: G-005
tipo: gosto
titulo: O aprovado permanece e a reclamação não volta
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-20
substitui:
substituido_por:
gatilho: seed (lote 1, base do revisor do dono)
aprovado_por: dono ("Todos ok")
aprovado_em: 2026-12-20
tags: [gosto, ui]
---

# G-005 · O aprovado permanece e a reclamação não volta

## Regra
O que o dono aprovou não muda sem pedido e vira referência para as próximas telas; o que ele não reclamou numa tela revisada está aprovado; problema que ele já apontou não pode voltar.

## Por quê
Cada mudança não pedida custa uma revisão; sem isso o trabalho fica num loop.

## Quando vale
Toda nova rodada de tela ou fluxo.

## Como aplicar
- Faz: ler aprovados e reprovados antes de mexer.
- Não faz: "melhorar" o aprovado por conta própria.
- Atenção: vale para tela revisada; decisão proposta pelo agente só vale com o sim do dono (metodo-agentes §7.5).

## Evidência
- "oque eu aprovei PERMANECE! e precisa ser inspiração para as próximas telas" (2026-12-18)
