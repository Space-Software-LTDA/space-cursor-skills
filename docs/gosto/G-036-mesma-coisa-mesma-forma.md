---
id: G-036
tipo: gosto
titulo: A mesma coisa tem a mesma forma em todo lugar
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 3 (ordem explícita, lote de extração do ui-gosto e do agente miguel)
aprovado_por: dono, 2026-12-21, "Todos ok" (lote 1 da extração)
aprovado_em: 2026-12-21
complementado_em: 2026-12-22 (evidência, lista de acessos vira tabela); 2026-12-22 (tabela de acessos aprovada); 2026-12-22 (nem toda lista vira tabela)
tags: [gosto, ui, padrao, componente]
---

# G-036 · A mesma coisa tem a mesma forma em todo lugar

## Regra
Um componente por coisa (folha lateral, tabela, bloco do usuário, estado vazio, badge, dica), usado em todas as telas. Nada de dois desenhos para a mesma peça.

## Por quê
Padrão é o que faz o usuário entender.

## Quando vale
Toda peça que aparece em mais de uma tela.

## Como aplicar
- Faz: usar o componente padrão em todas as telas (G-001, G-002, G-022).
- Não faz: desenhar a mesma peça de dois jeitos.

## Evidência
- "ficou ruim viu! podia ser uma tabelinha mais bonita, tabela mesmo! essa "lista" ficou uma merda!" (dono, 2026-12-22, redesenho do backoffice no projeto bet, lateral Acessos da ficha do usuário). **Repetido:** em 2026-12-18 ele já tinha cobrado a tabela padrão que não foi usada (fala abaixo).
- **Exemplo aprovado:** a lateral Acessos refeita em tabela. "gostei muito da tabela de aceso!" (dono, 2026-12-22, redesenho do backoffice no projeto bet)
- **Nem toda lista vira tabela:** "Concordo com ele" (dono, 2026-12-22, redesenho do backoffice no projeto bet), sobre a escolha do revisor em oito cartões: três viram tabela e cinco ficam como lista (no projeto bet, D-023). A proposta de passar todas para tabela caiu.
- **Interpretação, critério do revisor sem medida fixada pelo dono:** cartão largo vira tabela; cartão de meia coluna da lateral fica como lista.
- "O que deixa as pessoas sem entender são padrões" (log 2026-12-17)
- "não dá pra dizer que quem fez essas telas de usuário aqui foi a mesma pessoa que fez as telas de saque" (log 2026-12-18)
- "a gente tem tabela padrão, não foi usada" (log 2026-12-18)
- Extraído de agente miguel (linhas 16, 46) / ui-gosto.md (linhas 574, 618, 671, 700)
