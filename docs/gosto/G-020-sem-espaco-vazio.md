---
id: G-020
tipo: gosto
titulo: Espaço vazio sem função é proibido
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-20
substitui:
substituido_por:
gatilho: seed (lote 1, base do revisor do dono)
aprovado_por: dono ("Todos ok")
aprovado_em: 2026-12-20
complementado_em: 2026-12-21 (extração, "Pode mandar todos!")
tags: [gosto, ui]
---

# G-020 · Espaço vazio sem função é proibido

## Regra
Todo espaço tem função; tirar uma peça exige reorganizar o resto.
Dado curto (cadastro, último acesso) vai no cabeçalho; nunca um card grande para um dado só nem o mesmo dado em dois cards. Grade de formulário sem célula vazia.

## Por quê
Buraco parece tela quebrada e dá agonia.

## Quando vale
Todo layout.

## Como aplicar
- Faz: reorganizar ao remover algo; pôr o dado curto no cabeçalho; completar a grade do formulário sem célula vazia.
- Não faz: deixar buraco, card sem conteúdo ou coluna sobrando; fazer card grande para um dado só ou repetir o mesmo dado em dois cards.

## Evidência
- "Deixar esse espaço vazio não é uma opção" (2026-12-12)
- "Esse login aí só pra ocupar espaço" (sem data achada)
- Por quê do acréscimo: Ocupa e repete.
- Extraído também de ui-gosto.md (linhas 577, 628-631, 707)
- "aquele buraco [...] Inaceitável"; "Cada pixel trabalha" (agente miguel, linhas 21, 44)
- AP-KPI-VOID, AP-FORM-VOID, AP-GRID-HOLE, AP-META-BASELINE, GP-FORM-DENSE-ROW (ui-gosto.md, linhas 577, 617, 628-631)
