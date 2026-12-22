---
id: G-016
tipo: gosto
titulo: Hierarquia de botões: um Primário, Contorno para a segunda
escopo: global
para_quem: [quem desenha tela, quem faz front, revisores de UI e QA]
status: vigente
vigente_desde: 2026-12-20
substitui:
substituido_por:
gatilho: seed (lote 1, base do revisor do dono)
aprovado_por: dono ("Todos ok")
aprovado_em: 2026-12-20
complementado_em: 2026-12-21 (extração, "Pode mandar todos!"); 2026-12-21 (decisão Contorno, "Aprovo"); 2026-12-21 (evidência, cartão do jogador em Saques); 2026-12-22 (grupo sem Primário e mesma cor em todas as telas, escrita na hora)
tags: [gosto, ui]
---

# G-016 · Hierarquia de botões: um Primário, Contorno para a segunda

## Regra
Um Primário por grupo; a segunda ação importante em Contorno (no máximo um por grupo); as outras ações de seção (Adicionar…, Ligar…, Enviar…) em Contorno neutro; saída em Fantasma. Grupo sem Primário: a ação mais importante vai em Contorno, na cor da casa. Ação da linha não é botão em Contorno: vai em ícone com dica (G-017).
A variante do botão vem do significado: ação positiva em Sucesso suave; apagar/recusar em Contorno destrutivo; secundária em Contorno neutro; nunca todos os botões da tela na mesma variante.
O Primário fica na ação principal do estado atual e muda com ele (deslogado = cadastro; folha pendente = Aprovar).
A mesma ação tem a mesma cor em todas as telas.

## Por quê
Mostra o caminho ao operador.

## Quando vale
Grupos de ações, rodapés, cabeçalhos.

## Como aplicar
- Faz: num cartão sem Primário, pôr a ação mais importante ("Abrir usuário", "Abrir jogo") em Contorno, com a variável da cor da casa. "Verde", na fala do dono, é a cor da casa de exemplo, não uma cor fixa.
- Faz: aplicar a matriz de estados do DS; escolher a variante pelo significado da ação; pôr o Primário na ação real do estado atual e trocá-lo quando o estado muda.
- Não faz: pôr toda ação de seção em Contorno colorido (vários Contornos competem com o Primário); deixar o Contorno sem uso quando há segunda ação importante; pôr todos os botões da tela na mesma variante; Contorno neutro na ação principal; deixar o Primário numa ação que não é a principal do estado.

## Evidência
- "1: VERDE SIM" (2026-12-22, redesenho do backoffice no projeto bet). Respondia se os botões "Abrir…" dos cartões de expert, jogo e provedora, que estavam em Contorno neutro, deviam ficar verdes como o do usuário. Na mesma mensagem estava aberta a pergunta se "Ajustar saldo…" ficava verde também nas laterais de Depósitos, como em Apostas; a fala não diz se o sim vale também para ela. "A mesma ação tem a mesma cor em todas as telas" foi tirada desse contexto, não é frase do dono.
- **Interpretação do agente, sem fala do dono:** estender o Contorno na cor da casa aos cartões de agregador, gateway, saque, administrador e campanha.
- "mantem como ta! a regra manda ter 1 botao PRIMARIO e 1 botao secundario! o mais importante fica com o contorno!" (2026-12-21, redesenho do backoffice, cartão flutuante do jogador em Saques: o dono manteve as duas ações em Contorno e confirmou a regra)
- Contradição com a tabela da §6.7 do ui-gosto.md (toda ação de seção e a ação principal de linha em Contorno) decidida pelo dono em 2026-12-21: "Aprovo" à proposta "no máximo um Contorno colorido por grupo, as outras ações de seção em Contorno neutro e as ações da linha em ícone".
- "Não usamos o botão secundário EM NADA" (2026-12-19)
- Sem fala do dono achada; regra vinda de ui-gosto.md (linhas 266-278)
- Por quê do acréscimo: Contorno neutro em ação principal fica "morto".
- Extraído também de ui-gosto.md (linhas 266-278)
- "Ainda tem coisas com o status AGUARDANDO com os botões de ação errados!" (sem data achada)
- Por quê do acréscimo: Decide em um clique.
- Extraído também de ui-gosto.md (linhas 108-112, 668)
- Matriz de botões: "Sempre lembre disso" (agente miguel, linha 62)
- "1 Primary por seção; outline = secondary" (ui-gosto.md, linhas 234, 571)
