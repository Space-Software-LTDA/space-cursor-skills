---
id: G-002
tipo: gosto
titulo: Procurar o que já existe antes de criar
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-20
substitui:
substituido_por:
gatilho: seed (lote 1, base do revisor do dono)
aprovado_por: dono ("Todos ok")
aprovado_em: 2026-12-20
complementado_em: 2026-12-21 (lote 1 da extração, "Todos ok")
tags: [gosto, ui]
---

# G-002 · Procurar o que já existe antes de criar

## Regra
Antes de criar componente, tela, regra ou código, procurar algo compatível que já existe e reaproveitar.
Usar a instância do componente do DS, na variante e no tamanho dele. O que se repete vira componente padrão do DS; componente novo só depois do layout aprovado. Peça solta achada numa tela é trocada pela oficial e o dono recebe a lista.

## Por quê
Duplicar cria duas verdades e retrabalho.

## Quando vale
Componente, token, tela, função, documento.

## Como aplicar
- Faz: consultar o DS, o catálogo e o código antes.
- Não faz: criar variante paralela.
- Faz: trocar a peça solta pela oficial e entregar a lista das trocas ao dono.
- Não faz: criar variante sem pedido; criar componente novo antes do layout aprovado.

## Evidência
- "ANTES DE FAZER PROCURA SE NÃO TEM ALGO COMPATÍVEL! isso sempre! pra não gerar retrabalho" (2026-12-19)
- "temos que definir um COMPONENTE PADRÃO pra isso!" (log 2026-11-27)
- "Os componentes novos só vão entrar LÁ depois que eu aprovar o layout!" (sem data achada)
- Por quê do acréscimo: peça solta e variante criada sem pedido viram duas verdades.
- Extraído de ui-gosto.md (linha 59)
