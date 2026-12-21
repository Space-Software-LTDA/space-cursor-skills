---
id: G-040
tipo: gosto
titulo: Nada se mexe sozinho: sem scroll indevido, pisca ou salto
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, lote de extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Todos ok" (lote 1 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, movimento, estabilidade]
---

# G-040 · Nada se mexe sozinho: sem scroll indevido, pisca ou salto

## Regra
Nenhuma rolagem a mais, nenhum elemento que pisca, dá "degraus" ou muda de tamanho ao carregar ou no hover. O par de botões não desalinha no hover.

## Por quê
Parece bug.

## Quando vale
Carregamento, hover e qualquer troca de estado.

## Como aplicar
- Faz: reservar o espaço do conteúdo; conferir hover e carregamento.
- Não faz: deixar scroll sobrando, piscar, saltar ou mudar de tamanho no hover.

## Evidência
- "tem um scrollzinho vagabundo aqui no desktop que não tem necessidade nenhuma de existir" (log 2026-12-11)
- "Ele ainda dá 2 degraus" (log 2026-10-28)
- Extraído de agente miguel (linhas 22, 57) / ui-gosto.md (linhas 120-124)
