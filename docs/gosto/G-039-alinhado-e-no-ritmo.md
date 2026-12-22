---
id: G-039
tipo: gosto
titulo: Alinhado e no ritmo: nada torto, colado, esticado ou sobrando
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, lote de extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Todos ok" (lote 1 da extração)
aprovado_em: 2026-12-21
complementado_em: 2026-12-22 (par de botões do cartão flutuante, escrita na hora)
tags: [gosto, ui, alinhamento, espacamento]
---

# G-039 · Alinhado e no ritmo: nada torto, colado, esticado ou sobrando

## Regra
Tudo na coluna e no centro certo; espaçamento na escala do DS, sem peça colada nem margem sobrando; nada esticado.
Exceção: no rodapé do cartão flutuante, os dois botões têm a mesma largura e a dividem por igual, em todos os cartões.

## Por quê
"Tudo que não tem padrão dá uma agonia visual"; torto lê como "ninguém conferiu".

## Quando vale
Toda tela; conferir com imagem (G-007).
A exceção vale só para o par de botões do rodapé do cartão flutuante (limite lido pelo agente; a pergunta era só sobre os cartões). Os botões seguem com o canto do DS, nunca redondos (G-015).

## Como aplicar
- Faz: alinhar por coluna e centro; usar a escala de espaçamento do DS.
- Não faz: deixar peça torta, colada, esticada ou com margem sobrando.
- Não faz: no cartão flutuante, um botão maior que o outro ou o par na largura do texto, à direita.

## Evidência
- "Mesma largura" (dono, 2026-12-22, redesenho do backoffice no projeto bet), em resposta a "Deixo os dois botões de todos os cartões com a mesma largura?"; a outra opção era a largura do texto, à direita. O dono não disse o porquê. Contexto: o par aparecia de três formas, conforme o cartão.
- **Substituída nesse ponto:** a solução que o agente deu em 2026-12-18 ao item S7 de Saques (botões na largura do texto, à direita, porque "botão esticado lê como pílula"). A fala do dono naquele item, "Nunca foi autorizado botões redondos!", continua valendo.
- "Tudo que não tem padrão dá uma agonia visual" (log 2026-12-11)
- "Tá torta. Nossa senhora, tá péssimo isso aqui. Isso aqui não foi conferido" (log 2026-12-12)
- "tá me dando uma agonia esse negócio muito esticado" (log 2026-12-18)
- "Ficou tudo muito junto!" (log 2026-11-25)
- Extraído de agente miguel (linhas 22, 39, 48-49)
