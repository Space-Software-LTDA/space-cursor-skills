---
id: G-011
tipo: gosto
titulo: Investigar o sistema, não supor
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-20
substitui:
substituido_por:
gatilho: seed (lote 1, base do revisor do dono)
aprovado_por: dono ("Todos ok")
aprovado_em: 2026-12-20
complementado_em: 2026-12-21 (lote 1 da extração, "Todos ok"); 2026-12-21 (extração, "Pode mandar todos!")
tags: [gosto, ui]
---

# G-011 · Investigar o sistema, não supor

## Regra
Antes de desenhar ou codar algo que já existe, investigar como o sistema funciona de fato.
O que o sistema não tem é proposta nova, marcada: lacuna se registra como aberta. Campo, status ou ação que não existe no sistema aparece marcado como proposta, nunca como se existisse.

## Por quê
Status e fluxos desenhados por suposição viraram retrabalho.

## Quando vale
Tela ou regra sobre algo que já existe no sistema.

## Como aplicar
- Faz: ler o código, o banco e os docs antes; marcar como proposta o que não existe no sistema e registrar a lacuna como aberta.
- Não faz: inventar status ou regra; mostrar dado inventado como se existisse.

## Evidência
- "ao invés dele SUPOR como funciona o saque, é mais fácil ele investigar antes!" (data exata não localizada; registrada na base do revisor do dono em 2026-12-19)
- "Endereço a gente não pega" (sem data achada)
- Por quê do acréscimo: dado inventado engana quem coda.
- Extraído de ui-gosto.md (linha 86) / agente miguel (linhas 18, 37)
- "Não tem pra que adivinhar algo que já existe" (agente miguel, linha 18)
