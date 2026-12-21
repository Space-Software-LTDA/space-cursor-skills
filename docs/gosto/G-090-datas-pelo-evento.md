---
id: G-090
tipo: gosto
titulo: Datas pelo evento, nunca a data de atualização
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Pode mandar todos!" (lotes 2 a 5 da extração)
aprovado_em: 2026-12-21
tags: [gosto, ui, tabela, data]
---

# G-090 · Datas pelo evento, nunca a data de atualização

## Regra
Lista de transação mostra quando foi criada e quando fechou o status, em colunas com o nome do evento ("Criado", "Pago"), sem "em" no rótulo; nunca o `updatedAt` genérico.

## Por quê
A data de atualização muda a cada alteração e esconde quando o fato aconteceu.

## Quando vale
Listas de transações (depósitos, saques, apostas).

## Como aplicar
- Faz: mostrar a data de criação e a do fechamento do status, com o nome do evento como rótulo ("Criado", "Pago").
- Não faz: mostrar o `updatedAt` genérico; rotular "Criado em" ou "Pago em".

## Evidência
- "ele não tá mostrando a data da criação do depósito nem a data do pagamento. Ele mostra uma data lá que quando o usuário paga é atualizada" (2026-10-24)
- "Pode tirar o Em... nomenclaturas padrões!" (log 2026-10-24)
- Extraído de ui-gosto.md (linhas 285-288)
