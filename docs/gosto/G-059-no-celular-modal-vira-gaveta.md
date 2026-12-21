---
id: G-059
tipo: gosto
titulo: No celular, modal vira gaveta
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, mobile, modal]
---

# G-059 · No celular, modal vira gaveta

## Regra
Overlay no celular é gaveta (sheet) de altura automática, sem poço vazio; no desktop, modal centralizado.

## Por quê
Modal de desktop encolhido não funciona no celular (do contexto).

## Quando vale
Modais e overlays em telas de celular.

## Como aplicar
- Faz: usar gaveta de altura automática no celular e modal centralizado no desktop.
- Não faz: encolher o modal do desktop para o celular; deixar poço vazio na gaveta (G-020).

## Evidência
- Sem fala do dono achada; regra vinda de ui-gosto.md (linhas 237-244)
- Extraído de ui-gosto.md (linhas 237-244)
