# Fases — redesign

> Cada fase: **objetivo · ler · passos · pronto quando · anti-padrão típico**. A regra mora no arquivo citado; aqui fica só a ordem e o critério. Caminhos `../docs/` são os da cópia sincronizada.  
> Toda fase executada vira registro na demanda: fases 0 a 2 na ficha; fases 3 a 9 na **etapa da tela** ([`../docs/_moldes/etapa.md`](../docs/_moldes/etapa.md)).  
> "Regras do projeto" = o arquivo de regras do repositório (ex.: `.claude/CLAUDE.md`). Exceção registrada lá vence a Constituição naquele projeto.  
> "Consulta à memória" = a seção de mesmo nome no [`SKILL.md`](SKILL.md).

---

## Fase 0 — Escopo e nível

**Objetivo:** saber o que se redesenha, até onde vai e o que acontece com o back-end, antes de qualquer desenho.

**Ler:** pedido do dono · regras do projeto (canvas, DS do produto) · índice de demandas do projeto.

**Passos:**
1. Lista das telas, cada uma com o que existe hoje: rota, print da produção (ou do ambiente local), página do canvas se houver.
   - Conferir no app do canvas **qual arquivo e qual cópia** estão abertos (pasta principal × worktree) e anotar o caminho na ficha. O nome que veio no pedido pode ser de outro arquivo.
2. `ja_foi_dito` sobre o redesenho dessas telas (nível, back-end, o que o dono já reclamou). Usar o que voltar antes de perguntar.
3. Propor o nível, com o destino do back-end:

   | Nível | O que muda | Back-end |
   |-------|-----------|----------|
   | P | Visual; mesmos dados e ações | Igual |
   | M | Reorganiza e mostra dado que já existe | Só leitura nova |
   | G | Fluxo, métrica ou regra nova | Novo → `create-feature` |

4. O que passar do nível aprovado vira **"proposta fora do nível"**, numa lista à parte, nunca no desenho.

**Pronto quando:**
- Nível aprovado pelo dono, com a frase dele na tabela de decisões.
- Cada tela com rota e print do que existe hoje.
- Tela de nível G apontada para a `create-feature`, fora desta demanda.

**Anti-padrão típico:** começar a desenhar sem nível; "melhorar" a regra de negócio no meio do redesenho visual.

---

## Fase 1 — Demanda

**Objetivo:** o redesenho existe por escrito, com lugar para cada decisão.

**Ler:** [`../docs/metodo-demandas.md`](../docs/metodo-demandas.md) §3 e §4.1 · molde [`../docs/_moldes/demanda.md`](../docs/_moldes/demanda.md).

**Passos:**
1. Pasta da demanda no padrão, com o pedido literal.
2. Tabela de decisões na ficha: **toda** decisão, do dono e do agente, com a frase ou o motivo e quem decidiu.
3. Uma etapa por tela, do molde, **acrescentando** duas seções que o molde não traz: **Congelado** (vazia no começo) e **Consultas à memória**.
4. Linha no índice do projeto.

**Pronto quando:** pasta no padrão; pedido literal; uma etapa por tela; linha no índice.

**Anti-padrão típico:** decisão que fica só na conversa; pasta de falas copiando a conversa (as falas já estão na memória).

---

## Fase 2 — Base aprovada

**Objetivo:** o desenhista só usa o que já foi aprovado; o gosto do dono está escrito antes da primeira tela.

**Ler:** regras do projeto (frame e ids do DS no canvas) · catálogo de componentes do projeto, se houver · `G-` vigentes ([`../docs/gosto/README.md`](../docs/gosto/README.md)) · `D-` do projeto.

**Passos:**
1. **Checklist de componentes aprovados** que as telas vão usar: nome e id no frame do DS. Sem catálogo no projeto, montar a partir das telas já aprovadas.
2. Componente que falta → desenhar no frame do DS **antes** das telas e levar ao dono.
3. Conferir se há `G-` em `proposto` que toca essas telas; levar ao dono antes de começar.

**Pronto quando:** todo componente previsto está no checklist com id e aprovado; nenhum `G-` proposto pendente sobre as telas.

**Anti-padrão típico:** criar componente dentro da tela; procurar componente no arquivo inteiro do canvas em vez do frame do DS.

---

## Fase 3 — Levantamento do sistema (por tela)

**Objetivo:** desenhar só o que o sistema tem.

**Quem:** 1 subagente só leitura, **sem canvas** (modelo pela complexidade, §1 regra 6).

**Ler:** código da tela (rotas, controlador, consultas, permissões) · docs do sistema do projeto.

**Passos:**
1. Campos, filtros, colunas, estados (vazio, carregando, erro), ações, permissões, regras.
2. De onde vem cada dado (tabela, consulta, serviço), com `arquivo:linha`.
3. O que a tela **não** tem e o dono poderia esperar → lista à parte.
4. Gravar em `anexos/levantamento-<tela>.md` da demanda (o artefato em disco, §1 regra 1).

**Pronto quando:** arquivo gravado; cada item com `arquivo:linha` ou rota; nenhum campo inventado.

**Anti-padrão típico:** desenhar primeiro e descobrir na revisão que o dado não existe.

---

## Fase 4 — Pacote da tela

**Objetivo:** o desenhista recebe tudo o que precisa num texto curto, e nada mais.

**Quem:** o Controlador (nunca delegado).

**Passos:**
1. `buscar` pelo tema da tela (camadas L3 e L2) e anotar as consultas na etapa.
2. Montar o pacote, até ~150 linhas:
   - objetivo da tela e para quem;
   - o que o sistema tem (resumo da fase 3);
   - **preservar × mudar:** o que fica igual e por quê; o que muda e por quê;
   - componentes do checklist, por id;
   - `G-`, `D-` e leis que valem, **por id** (sem copiar o texto);
   - itens congelados (de telas e rodadas anteriores);
   - perguntas que a memória não respondeu.
3. Perguntas ao dono, depois do `ja_foi_dito` de cada uma.

**Pronto quando:** todas as partes preenchidas; perguntas respondidas e gravadas como decisões; consultas anotadas.

**Anti-padrão típico:** mandar ao subagente uma lista de arquivos para ler; perguntar ao dono o que ele já disse.

---

## Fase 5 — Desenho

**Objetivo:** a tela no canvas fazendo o que o pacote pede, e só isso.

**Quem:** 1 subagente desenhista (modelo pela complexidade, §1 regra 6). O **mesmo** até o OK do dono.

**Ler:** só o pacote. No canvas, só o frame do DS e a página da tela.

**Passos:** desenhar a tela e os estados do pacote; prints só do que mudou; devolver a lista do que fez × pacote, que o Controlador grava na etapa da tela.
- Mudança num componente usado por tela já aprovada: a parte nova entra **desligada por padrão** e é ligada só nas instâncias desta tela.

**Pronto quando:** cada item de "mudar" feito; nada de "preservar" mexido; só componentes do checklist.

**Anti-padrão típico:** abrir o arquivo inteiro do canvas; mexer no que não estava no pacote.

---

## Fase 6 — Lint

**Objetivo:** o que dá para checar por máquina é checado por máquina, antes do revisor.

**Quem:** script do projeto; correção pelo desenhista da fase 5.

**Ler:** regras do projeto (onde está o lint do canvas, se houver).

**Passos:** rodar o lint do canvas do projeto; erro → mensagem ao **mesmo** desenhista. Sem lint no projeto, o Controlador confere a lista do pacote (componentes por id, cores e espaços do DS) e anota que foi à mão.

**Pronto quando:** lint limpo (ou lista conferida e anotada).

**Anti-padrão típico:** cobrar no olho, por revisor caro, o que um script pega.

---

## Fase 7 — Uma revisão

**Objetivo:** achar o que o desenhista não viu sem desfazer o que o dono aprovou.

**Quem:** 1 subagente novo, sem conversa: crítico e gosto do dono juntos. O mesmo revisor nas duas rodadas.

**Ler / recebe:** segue [`../docs/metodo-agentes.md`](../docs/metodo-agentes.md) §3 (duas passagens, uma linha por critério, busca residual). Além do que o §3 passa, recebe os itens congelados e os `G-` vigentes inteiros. Nunca a conversa.

**Passos:**
1. Lista de achados, do mais grave ao menos grave, com id do nó e correção apontando componente ou token.
2. Achado sobre item **congelado** → não aplicar; vira pergunta ao dono.
3. Achados aplicados pelo **mesmo** desenhista.

**Pronto quando:** achados aplicados ou recusados com motivo. **Teto: 2 rodadas**; depois disso a tela vai ao dono como está, com os achados abertos.

**Anti-padrão típico:** revisor que não sabe o que foi aprovado e "corrige" o aprovado; rodada sem fim.

---

## Fase 8 — OK do dono

**Objetivo:** a tela aprovada, com o gosto do dono registrado em itens e o aprovado protegido.

**Ler:** etapa da tela (pacote, achados abertos, congelado).

**Passos:**
0. **Revisão em lote** (o dono fala de várias telas de uma vez): quebrar a fala em itens **por tela**, gravar na etapa, combinar a ordem com o dono e corrigir **uma tela por vez**, cada uma com o seu OK.
1. Mostrar a tela (prints) com o que mudou e os achados abertos.
2. A fala do dono vira **itens** na etapa: gostou · não gostou · por quê, com as palavras dele. Commit na branch da demanda na mesma resposta. O que passa no §7.2 sobe na hora (§7.9 de [`../docs/metodo-agentes.md`](../docs/metodo-agentes.md)).
3. Porquê não claro → `ja_foi_dito`; não achou → perguntar antes de mexer.
4. O que o dono **não comentou** nesta tela → entra em **Congelado**. Decisão proposta pelo agente precisa do sim explícito ([`../docs/metodo-agentes.md`](../docs/metodo-agentes.md) §7.5).
5. Correção → o mesmo desenhista; volta à fase 6. Antes, **cruzar os itens de outras telas** que tocam o mesmo componente ou padrão (ex.: um pedido sobre um componente, feito na lista de outra tela, vale também para esta) e aplicar junto.
6. Sem o dono (modo noturno): uma rodada do mesmo revisor da fase 7 (dentro do teto de 2), e a tela fica **"aguarda dono"**, nunca fechada.

**Pronto quando:** OK do dono com a frase; itens e congelado gravados na etapa.

**Anti-padrão típico:** resumir a fala do dono com as palavras do agente; mudar o que ele não pediu.

---

## Fase 9 — Fechar a tela

**Objetivo:** nada do que foi decidido na tela fica só na conversa.

**Ler:** [`../docs/metodo-agentes.md`](../docs/metodo-agentes.md) §7.3 e §7.5 · [`../docs/git-fluxo.md`](../docs/git-fluxo.md).

**Passos:**
1. Decisões na tabela da ficha, com quem decidiu. A que vale além da demanda é candidata a `D-`; gosto novo do dono é candidato a `G-`.
2. Etapa da tela fechada (5 a 8 do molde), ficha e índice em dia, com o resumo das consultas à memória.
3. Commit e PR de docs. Anotar na ficha: "gatilho 7 aguarda o merge".
4. Quando o PR for juntado: **gatilho 7** (§7.3), rede de segurança do que não subiu na hora, conforme o §7.5. Decisão que o agente propôs e o dono não respondeu nunca aparece como "aprovada" na ficha.

**Pronto quando:** etapa fechada; PR de docs aberto; pendência do gatilho 7 anotada. A próxima tela pode abrir antes do merge.

**Anti-padrão típico:** abrir a próxima tela com a anterior só "aprovada na conversa".

---

## Fase 10 — Entrega

**Objetivo:** cada tela aprovada tem destino: tarefa ou código.

**Ler:** [`../docs/ui-gosto.md`](../docs/ui-gosto.md) §0.1 · nível de cada tela (fase 0).

**Passos:**
1. Nível P → código do visual (`create-feature`, fases 8 a 12) ou tarefa de front (`po-techlead-scrum`), como o dono escolher.
2. Nível M → o mesmo, mais a leitura nova do back-end, que entra na mesma tarefa ou fatia, com o levantamento da fase 3 como especificação.
3. Resumo da demanda com o que a memória ajudou e o que não ajudou (para o `/skill-update`).

**Pronto quando:** "pode codar" do dono, com a frase ([`../docs/ui-gosto.md`](../docs/ui-gosto.md) §0.1); destino de cada tela registrado.

**Anti-padrão típico:** tomar o OK de uma tela como ordem para codar.
