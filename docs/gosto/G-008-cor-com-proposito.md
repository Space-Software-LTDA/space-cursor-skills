---
id: G-008
tipo: gosto
titulo: Cor só do DS e com propósito
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-20
substitui:
substituido_por:
gatilho: seed (lote 1, base do revisor do dono)
aprovado_por: dono ("Todos ok")
aprovado_em: 2026-12-20
complementado_em: 2026-12-21 (extração, "Pode mandar todos!"; exceção do mesmo status com duas cores, escrita na hora); 2026-12-22 (exceção do violeta parecido com o bônus)
tags: [gosto, ui]
---

# G-008 · Cor só do DS e com propósito

## Regra
Cada cor vem do DS e significa algo; cada status tem uma cor que diz quem age e o que acontece. Se o mesmo status pode esperar por pessoas diferentes, ele pode ter uma cor para cada uma, porque a cor diz quem age.
Badge de status é sempre ícone + texto, nunca só cor, num formato só em toda a interface.
Gráfico usa a primária e no máximo um acento; a grade não tem mais de 2 tintas além do selo de status.

## Por quê
Cor demais ou sem lógica anula o sinal.

## Quando vale
Status, selos, alertas, gráficos. As duas cores para o mesmo status valem só quando cada cor corresponde a um responsável diferente pela próxima ação, com a mesma regra em todas as telas irmãs (G-022, G-036).

## Como aplicar
- Faz: uma cor por status, com o ícone reforçando; o mesmo status com duas cores quando a cor diz quem age (ex.: depósito "Aguardando" em violeta quando quem age é o jogador, PIX esperando pagamento, e em laranja quando quem age é o operador, depósito lançado à mão sem crédito); usar badge com ícone + texto, num formato único; limitar o gráfico à primária e a um acento, e a grade a 2 tintas além do selo de status.
- Não faz: cor digitada à mão ou dois status com o mesmo tom; variar a cor de um status por enfeite, sem mudar quem age; usar badge só com cor ou vários formatos de badge; pintar gráfico e grade com várias cores.

## Evidência
- **Exceção decidida, não perguntar de novo:** o "Aguardando" do depósito continua violeta, mesmo quase no tom da cor de bônus. "Deixa como ta!" (dono, 2026-12-22, redesenho do backoffice no projeto bet), em resposta a "trocar a cor?".
- "Cada status tem que ter uma cor! e a cor tem que ter PROPÓSITO" (2026-12-19)
- Sem fala do dono achada; regra vinda de ui-gosto.md (linhas 281, 574, 618) / agente miguel (linha 63)
- Por quê do acréscimo: Cor sozinha não se lê; vários formatos parecem sistemas diferentes.
- Extraído também de ui-gosto.md (linhas 281, 574, 618) / agente miguel (linha 63)
- Sem fala do dono achada; regra vinda de ui-gosto.md (linhas 580, 619)
- Por quê do acréscimo: Cor demais anula o sinal.
- Extraído também de ui-gosto.md (linhas 580, 619)
- "Uma cor por status, com propósito [...] sempre com ícone + texto" (agente miguel, linha 63)
- NG-COLOR-NO-MEANING: roxo no saldo que subiu ou desceu (ui-gosto.md, linha 709)
- Sobre o "Aguardando" em duas cores (violeta = jogador age, laranja = operador age), sugerido por um revisor: "O aguardando é porque o aguardando nesse caso... Tá, beleza, eu concordo com ele." (2026-12-21, tela de Depósitos do backoffice)
