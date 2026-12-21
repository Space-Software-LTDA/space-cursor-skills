---
id: G-076
tipo: gosto
titulo: Hierarquia por degrau e borda, não por sombra
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, cor, superficie]
---

# G-076 · Hierarquia por degrau e borda, não por sombra

## Regra
Separar camadas por degrau de superfície (~4–6%) + borda de 1 px do DS; sombra só em camada flutuante; nada de sombra colorida.

## Por quê
Encaixe é claro; sombra e brilho são ruído.

## Quando vale
Cards, folhas, modais e fundos de qualquer tela.

## Como aplicar
- Faz: separar camadas com degrau de superfície e borda de 1 px; reservar sombra à camada flutuante.
- Não faz: usar sombra colorida ou sombra para separar camadas fixas (G-038).

## Evidência
- Sem fala do dono achada; regra vinda de ui-gosto.md (linhas 132-136, 162-166, 341)
- Extraído de ui-gosto.md (linhas 132-136, 162-166, 341)
