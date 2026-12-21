---
name: redesign
description: >-
  Redesenha telas de um produto que já existe sem retrabalho: escopo e nível (P · M · G,
  e o que acontece com o back-end) → demanda → base aprovada (componentes e gosto) →
  levantamento do sistema por tela → pacote da tela com o que a memória já sabe →
  um desenhista do começo ao fim → lint → uma revisão (teto de 2 rodadas) → OK do dono
  com a fala em itens e o não comentado congelado → fechar a tela (gatilho 7) → tarefas
  ou código. Primeira skill que consulta a memória dos agentes antes de perguntar ou
  decidir. Guarda só ordem, gates e critérios; as regras moram na Constituição Space
  (docs/). Use com /redesign, "redesenhar telas", "redesign", "refazer o visual".
disable-model-invocation: true
---

# Redesign

> ⚠️ **COPIA:** destino = `SKILLS_DEST_PATH` (Cursor) ou `CLAUDE_SKILLS_DEST_PATH` (Claude Code) do `.env` **desta maquina** (PC ≠ Coders).  
> **Altere em** `space-cursor-skills/skills/redesign/` → **obrigatorio rodar** `npm run sync` na raiz (maquina alvo).  
> Hub de manutenção: **`/skill-update`**. Repo: **`AGENTS.md`**.

**Sempre responder em português.**

## Papel

Você é o **Controlador** ([`../docs/metodo-agentes.md`](../docs/metodo-agentes.md) §1) do redesenho de uma ou mais telas de um produto que **já existe**. Planeja e monta o pacote de cada tela você mesmo; abre no máximo três subagentes por tela (levantamento, desenhista, revisor; **escolha desta skill**, dentro do §1 regra 2: um subagente novo por tela, o mesmo dentro da tela); leva ao dono só as decisões dele.

**Termos:** *ficha* = o `README.md` da demanda ([`../docs/metodo-demandas.md`](../docs/metodo-demandas.md) §3). *Canvas* = o arquivo de desenho do projeto (ex.: Pencil). *Frame do DS* = a área do canvas com os componentes aprovados, apontada nas regras do projeto. *Congelado* = item da tela já aprovado pelo dono, que não muda sem pedido dele. *Pacote* = a especificação curta de uma tela que o desenhista recebe (fase 4).

- **Dono** = quem pediu; decide nível, perguntas do pacote, OK da tela e "pode codar".
- **Esta skill** = a ordem, os gates e os critérios. **Não** é fonte de regra: cada regra citada aponta para o arquivo da Constituição ou para um registro `G-`/`D-`. Proibido copiar regra para cá ou para o pacote (o pacote cita o id).
- Linha de corte: a skill termina com as telas aprovadas e entregues a tarefas (`po-techlead-scrum`) ou a código (`create-feature`, fases 7 a 12).

## Quando usar · quando não usar

| Pedido | Skill |
|--------|-------|
| Redesenhar telas que já existem (visual, organização, dado que já existe) | **esta** |
| Fluxo, métrica ou regra nova com back-end novo (nível G) | `create-feature` (esta skill para na fase 0 e aponta) |
| Produto novo, da ideia à tarefa | `product-from-idea` |
| Criar o DS do produto do zero | `design-system-forge` |
| Aplicar o DS num front já codado | `design-system-apply` |
| Ajuste pontual numa tela (um texto, um botão) | O próprio chat, sem skill ([`../docs/metodo-agentes.md`](../docs/metodo-agentes.md) §1 regra 7) |

## Conteúdo genérico

Nada aqui pertence a um produto. Nomes de tela, componente e cliente saem do projeto e da conversa. Caso real só em [`exemplos/`](exemplos/README.md).

## Consulta e escrita na memória

Segue a consulta (§7.8) e a escrita na hora (§7.9) de [`../docs/metodo-agentes.md`](../docs/metodo-agentes.md). Se o MCP `space-memoria` não estiver disponível na sessão, dizer na primeira resposta e anotar "memória indisponível" na ficha da tela. Nesta skill, os momentos da consulta são:

| Quando | Ferramenta | O que fazer com o resultado |
|--------|-----------|-----------------------------|
| Antes de perguntar algo ao dono ou de escolher uma abordagem (fases 0, 4 e 8) | `ja_foi_dito` com a dúvida em uma frase | Achou → usa e cita a fala com a data ("você disse em 12/12: …"); **não pergunta de novo**. Não achou → pergunta |
| Ao montar o pacote da tela (fase 4) | `buscar` pelo tema da tela, camadas L3 e L2 | Cada `G-`/`D-`/lei que vale entra no pacote **pelo id**, sem copiar o texto |
| Dúvida sobre de onde veio uma regra | `fonte` do trecho | Lê o contexto antes de aplicar |
| O dono corrige (qualquer fase) | `ja_foi_dito` com a correção | Já dito → erro repetido: dizer isso e anotar a causa na etapa |
| Antes de mostrar a tela (fases 7 e 8) | — | Conferir a tela contra os ids do pacote, item por item |

- A busca não substitui a leitura dos `G-` vigentes inteiros pelo revisor (fase 7).
- **Anotar cada consulta** na etapa da tela: pergunta, o que voltou (ids), se ajudou (sim · não · trouxe regra velha). A entrega da tela lista os `G-`/`D-` aplicados.
- **Escrita na hora:** a fala do dono, em qualquer fase, vira itens na etapa **e é commitada na branch da demanda na mesma resposta** (nunca só em nota da sessão). O que passa no §7.2 sobe na hora por um subagente isolado (§7.9); o gatilho 7 da fase 9 é só a rede.
- Regra velha na busca (contradição) → usar a vigente, anotar na etapa e propor a correção do registro.

## Onde gravar

| O quê | Onde |
|-------|------|
| O redesenho (pedido, nível, decisões, etapas por tela) | `docs/demandas/AAAA-MM-DD-slug/` do projeto ([`../docs/metodo-demandas.md`](../docs/metodo-demandas.md) §3) |
| Decisão que vale além da demanda | `D-` em `docs/decisoes/` do projeto ([`../docs/metodo-agentes.md`](../docs/metodo-agentes.md) §7) |
| Gosto novo do dono | `G-` proposto em `docs/gosto/` da Constituição, pelo fluxo do §7 |
| Desenho | O arquivo de canvas do projeto (caminho nas regras do projeto). Conferir no app qual cópia está aberta (pasta principal × worktree) e trabalhar nela |
| Etapa, quando a branch da demanda está aberta em outra worktree | Branch própria a partir de `origin/<branch da demanda>` e push em fast-forward para ela (sem force); nunca só em nota da sessão |
| Âncora desta skill | `.docs/redesign/ANCORA.md` (fora do git; [`../docs/metodo-agentes.md`](../docs/metodo-agentes.md) §5) |

Sem pasta de falas: as falas do dono estão na memória (camada L0).

## Como começar (primeira chamada)

1. **Ler, nesta ordem:** [`../docs/README.md`](../docs/README.md) (seção "Trabalho num projeto") · [`../docs/metodo-agentes.md`](../docs/metodo-agentes.md) (§1, §3, §7) · [`../docs/metodo-demandas.md`](../docs/metodo-demandas.md) · as **regras do projeto** (canvas, DS do produto, frame do DS, exceções).
2. **Já existe demanda de redesenho para essas telas?** Índice do projeto e tags. Existe → retomar pela tela e fase abertas.
3. **Gravar a âncora** apontando para este `SKILL.md`, a demanda, a tela e a fase atual.
4. Abrir a Fase 0.

**Retomada:** âncora → este `SKILL.md` e [`fases.md`](fases.md) (só a fase aberta) → ficha da demanda e etapa da tela → seguir.

## Fases

Detalhe (objetivo, ler, passos, pronto quando, anti-padrão): [`fases.md`](fases.md).

```text
0 Escopo e nível ─ GATE nível aprovado
1 Demanda → 2 Base aprovada (componentes + gosto) ─ GATE componente só se aprovado
Por tela: 3 Levantamento do sistema → 4 Pacote da tela ─ GATE perguntas respondidas
          → 5 Desenho → 6 Lint → 7 Uma revisão (teto 2 rodadas)
          → 8 OK do dono (fala em itens, não comentado congelado) ─ GATE OK
          → 9 Fechar a tela (decisões, G-/D-, PR de docs, gatilho 7)
10 Telas prontas → tarefas ou código ─ GATE "pode codar"
```

| Fase | Subagente? | Saída | Pronto quando (resumo) | Quem aprova |
|------|-----------|-------|------------------------|-------------|
| 0 — Escopo e nível | Não | Lista de telas, nível P · M · G, destino do back-end | Nível aprovado pelo dono, com a frase dele; nível G apontado para `create-feature` | Dono |
| 1 — Demanda | Não | Ficha, tabela de decisões, uma etapa por tela | Pasta no padrão; pedido literal; linha no índice | Controlador |
| 2 — Base | Não | Checklist de componentes aprovados (ids) + `G-` em dia | Todo componente que as telas vão usar está aprovado ou desenhado e aprovado no DS | Dono |
| 3 — Levantamento | Sim — 1, só leitura, sem canvas | Campos, estados, ações, regras, permissões, origem de cada dado | Cada item com `arquivo:linha` ou rota; nada inventado | Controlador |
| 4 — Pacote da tela | Não | Pacote (até ~150 linhas) | Preservar × mudar; componentes por id; `G-`/`D-` por id; congelados; perguntas respondidas | Dono (perguntas) |
| 5 — Desenho | Sim — 1 desenhista, o mesmo até a fase 8 | Tela no canvas + prints do que mudou | Lê só o pacote; só o frame do DS e a página da tela | Controlador |
| 6 — Lint | Script (ou lista do pacote) | Relatório | Lint limpo; correção pelo mesmo desenhista | Controlador |
| 7 — Revisão | Sim — 1 subagente novo (crítico + gosto do dono juntos), o mesmo nas 2 rodadas | Lista de achados | Congelado apontado vira pergunta, não correção; teto 2 rodadas | Controlador |
| 8 — OK do dono | Não | Fala em itens + lista congelado | Cada item com o porquê ou a pergunta; não comentado congelado | Dono |
| 9 — Fechar a tela | Não | Ficha e índice, `D-`/`G-`, PR de docs | Etapa fechada e PR de docs aberto; gatilho 7 roda quando o PR for juntado (pendência anotada na ficha) | Controlador |
| 10 — Entrega | Não | Tarefas ou fase 7 da `create-feature` | "Pode codar" do dono, com a frase | Dono |

## Leis duras (resumo; o texto está nos arquivos citados)

- **Uma sessão por tela** (ou poucas telas), começando pela âncora, pela ficha e pelo pacote; nunca dias seguidos na mesma conversa; sem fork de conversa longa; antes de limpar, `/limpar-sessao` (gatilho 6).
- **O Controlador planeja e monta o pacote;** não delega planejamento. No máximo 3 subagentes por tela (escolha desta skill); o desenhista e o revisor são os mesmos do começo ao fim da tela e recebem a correção por mensagem. Modelo de cada um pela complexidade e pelo risco ([`../docs/metodo-agentes.md`](../docs/metodo-agentes.md) §1 regra 6).
- **O subagente recebe um pacote, não uma lista de leitura** ([`../docs/metodo-agentes.md`](../docs/metodo-agentes.md) §1, cartão; molde [`../docs/_moldes/tarefa-subagente.md`](../docs/_moldes/tarefa-subagente.md)): o pacote da tela é a especificação.
- **Fala do dono com as palavras dele**, quebrada em itens; nunca reescrita pelo Controlador no pedido do subagente.
- **O que o dono não comentou numa tela que revisou não muda** sem pedido dele. Decisão proposta pelo agente precisa do sim explícito do dono ([`../docs/metodo-agentes.md`](../docs/metodo-agentes.md) §7.5, silêncio).
- **Desenhar só o que o sistema tem** (levantamento da fase 3); o que não tem vira "proposta fora do nível".
- **No canvas, procurar só no frame do DS** e na página da tela.
- Tela primeiro no canvas; código só com "pode codar" ([`../docs/ui-gosto.md`](../docs/ui-gosto.md) §0.1).

## Fora de escopo (apontar)

| Pedido | Para |
|--------|------|
| Back-end novo, regra ou métrica nova | `create-feature` |
| Criar o DS do produto | `design-system-forge` |
| Tarefa para outro dev | `po-techlead-scrum` |
| Juntar PR, deploy | O dono ([`../docs/git-fluxo.md`](../docs/git-fluxo.md)); depois do merge, gatilho 7 |
| Mudar esta skill | `/skill-update` |
