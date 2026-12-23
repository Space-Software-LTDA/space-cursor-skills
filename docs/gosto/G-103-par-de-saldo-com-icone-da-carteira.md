---
id: G-103
tipo: gosto
titulo: O par de saldo antes → depois mostra a carteira por um ícone, com dica
escopo: global
para_quem: [quem desenha tela, quem faz front, quem mantém o DS, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-21
substitui:
substituido_por:
gatilho: 1 (fala do dono, escrita na hora, metodo-agentes §7.9)
aprovado_por: dono (fala na evidência)
aprovado_em: 2026-12-21
complementado_em: 2026-12-21 (dica completa dos valores, "Aprovado"); 2026-12-22 (bônus colorido também no selo e par da carteira de bônus, escrita na hora); 2026-12-22 (selo de cupom conta como bônus); 2026-12-22 (linha do bônus só quando houver); 2026-12-22 (selo com fundo suave e bônus parado fora do par); 2026-12-22 (nome das carteiras, linha entre os pares e selo do cupom com o nome); 2026-12-22 (evidência, linha do bônus na lista de Depósitos); 2026-12-23 ("Saldo" aceito para o saldo real quando falta espaço, escrita na hora)
tags: [gosto, ui, saldo, carteira, bonus]
---

# G-103 · O par de saldo antes → depois mostra a carteira por um ícone, com dica

## Regra
Todo par de saldo antes → depois do jogador (tabelas, folhas, linha do tempo, modais) começa com um ícone da carteira daquele saldo:
- carteira (`wallet`, cor muted) = saldo real;
- presente (`gift`, na cor de bônus do DS) = saldo bônus;
- brilho (`sparkles`, muted) = rodada grátis.

O ícone tem dica (tooltip) com o nome da carteira ("Saldo real", "Saldo bônus", "Rodada grátis"); a conta do caminho do dinheiro fica na dica dos valores. O ícone é parte do componente do par (`DS / Célula / Antes e depois`), desligado por padrão e ligado onde o par é saldo de jogador.

Fora do par também: todo selo e todo ícone de bônus usa a cor de bônus do DS (no bet, `$ds-bonus`), em todas as telas, inclusive o selo de cupom que deu bônus; o de saldo real fica neutro. Os selos de bônus e de cupom têm fundo suave na cor de bônus (no bet, `$ds-bonus-soft`), iguais em todas as telas.

Quando o movimento mexe no saldo bônus, o par da carteira de bônus aparece junto do par do saldo real, um embaixo do outro, cada um com o seu ícone. Sem bônus, ou com bônus que o movimento não mexeu, a linha do bônus não aparece. Entre os dois pares há uma linha divisória.

Nome das carteiras, em toda tela: "Saldo real", abreviado "Real" sempre com o ícone; "Saldo bônus", abreviado "Bônus" sempre com o ícone. Onde o espaço é curto, basta o ícone.

Rótulo de valor que é só da carteira real: "Saldo real"; se não couber, "Saldo". Isto muda o que valia desde 2026-12-22 ("Saldo" sozinho nunca era o saldo real). **Interpretação do agente:** quando o campo mostra real e bônus juntos, o rótulo é "Saldo".

## Por quê
Diz de qual carteira é o saldo sem gastar coluna nem texto, e deixa bônus e real diferentes de relance. Complementa G-021 (o par com a seta do meio) e segue G-008 (cor só do DS e com propósito: a cor de bônus só no presente).

## Quando vale
Em toda tela que mostra o saldo do jogador antes e depois de um movimento: apostas, depósitos, saques, ajustes, bônus, ficha do jogador.

## Como aplicar
- Faz: no depósito que deu bônus e no saque que zerou o bônus, mostrar também o antes → depois do bônus.
- Faz: ligar o ícone no componente do par onde ele é saldo de jogador; um ícone por par, com a dica do nome da carteira.
- Faz: deixar a conta (aposta, prêmio, ajuste) na dica dos valores, não na do ícone.
- Faz: os valores do par abrem a dica completa (`DS / Tooltip / Completo`): título com o ícone da carteira e o nome do jogador; uma linha por passo (saldo antes; cada movimento com hora, com sinal e cor: saída em vermelho, entrada em verde); divisor; "Depois" em negrito; e a outra carteira com "não mudou" quando ela não mexeu.
- Faz: manter a dica curta do ícone (só o nome da carteira) junto da dica completa dos valores.
- Faz: mostrar o cupom como selo com ícone e o nome do cupom, também na lista de bônus do jogador.
- Não faz: chamar o saldo real de "Saldo" onde "Saldo real" cabe; coluna ou texto "Real"/"Bônus" ao lado do par; ícone sem dica; ícone num par que não é saldo de jogador; cor fora do DS.

## Evidência
- "Trocaria por Saldo real ou SALDO depende do tamanho do espaço disponnivel" (dono, 2026-12-23, redesenho do backoffice no projeto bet), em resposta ao achado: "Saldo" aparece onde o valor é só o saldo real. Muda, só para a falta de espaço, a fala de 2026-12-22 abaixo. "Saldo" para real e bônus juntos é leitura do agente.
- "sim" (dono, 2026-12-22, redesenho do backoffice no projeto bet), em resposta a: pôr a linha de bônus nos depósitos que deram bônus, na lista da página Depósitos?
- "Nada haver esse nome "Saldo" e nem precisa, se tiver o icone ali que ja definimos, é p suficiente! E ja definimos, e tem que ter no DICIONARIO: Saldo real ABREVIADO é Real com icone, SALDO nao tem relação com "Real"" (dono, 2026-12-22, redesenho do backoffice no projeto bet, coluna Rollover da ficha do usuário). **Erro repetido:** o ícone e o nome "Saldo real" já estavam definidos desde 2026-12-21. O nome do bônus segue o mesmo molde por leitura do agente.
- "Confesso que senti falta de uma linha dividindo ficou estranho os dois juntos um ebaixo do outro" (dono, 2026-12-22, redesenho do backoffice no projeto bet, par de saldo com duas linhas)
- "[...] querendo colocar o selo de cupom aqui sabe? o badgezinho com icone e o nome do cupom!" (dono, 2026-12-22, redesenho do backoffice no projeto bet, aba Bônus da ficha do usuário)
- "sim" (dono, 2026-12-22, redesenho do backoffice no projeto bet), em resposta a: selo do cupom com valor (R$ 100,00) em roxo com presente? Interpretação do agente: o cupom "Recusado" fica neutro, porque não houve bônus.
- "o bonus nao tinhamos concordado em ser COLORIDO? tanto no icone [...]" (dono, 2026-12-22, redesenho do backoffice no projeto bet, ficha do usuário). **Erro repetido:** a cor já tinha sido pedida em Apostas, "Uma corzinha aqui? nada haver? pra ficar VISUAL a diferença entre bonus e real?", e não foi levada à ficha (G-001).
- "nao faz sentido termos um desse duplo? exemplo, em um deposito que ele ganhou saldo bonus, é interessante mostrar a movimentaçao do saldo bonus" e, no saque, "se o saldo bonus zerpi, faz sentido mostrar aqui" (dono, 2026-12-22, redesenho do backoffice no projeto bet, ficha do usuário)
- **Interpretação do agente, sem fala do dono:** o saldo real neutro.
- "OK" (dono, 2026-12-22, redesenho do backoffice no projeto bet), em resposta a: quando o jogador tem bônus mas o movimento não mexeu nele, manter a linha de bônus fora do par de saldo?
- "Sobre o bonus: SIM" (dono, 2026-12-22, redesenho do backoffice no projeto bet), em resposta a: deixar todos os selos de bônus e cupom com fundo roxo suave? O cupom "Recusado" segue neutro, por interpretação do agente.
- "Aparece a linha bonus só quando tiver! tem pra que exibir em todos nao!" (dono, 2026-12-22, redesenho do backoffice no projeto bet). A pergunta falava da coluna Rollover e do par de saldo; o agente leu a resposta como válida para os dois.
- "Gostei do icone que voce tinha colocado no CHIP de saldo viu! por mim isso vira padrao no sistema todo!" e "E ele precisa ter um tollTIp!" (dono, 2026-12-21, redesenho do backoffice; no projeto bet, página Apostas)
- "naaao, faz um negocio mais elaborado quando bota em cima do saldo!" e, ao ver o resultado, "Aprovado" (dono, 2026-12-21, redesenho do backoffice; no projeto bet, página Apostas)

## Relacionados
- [G-021](G-021-saldo-antes-depois-com-seta.md) · saldo antes → depois com a seta do meio
- [G-008](G-008-cor-com-proposito.md) · cor só do DS e com propósito
