---
name: limpar-sessao
description: >-
  Antes de limpar a conversa: revisa a sessão inteira, monta a fila de candidatos
  a registro na memória dos agentes (gosto G-, decisão D-), mostra ao dono numa
  lista numerada, grava só o aprovado, sobe a conversa como bruto e só então
  limpa. Use com /limpar-sessao, "limpa a sessão", "limpar a sessão" ou "pode
  limpar".
disable-model-invocation: true
---

# Limpar a sessão

> ⚠️ **COPIA:** destino = `SKILLS_DEST_PATH` / `CLAUDE_SKILLS_DEST_PATH` do `.env` **desta máquina**.
> **Altere em** `space-cursor-skills/skills/limpar-sessao/` → **obrigatório rodar** `npm run sync` na raiz.
> Ver `00-COPIA-LEIA-ME.md`. Hub do pack: **`/skill-update`**.

**Trigger:** `/limpar-sessao` · "limpa a sessão" · PR juntado na sessão (gatilho 7) · **Sempre responder em português.**

## Papel

É o fluxo dos gatilhos 6 (limpar a sessão) e 7 (PR juntado, em qualquer base) da memória dos agentes ([`../../docs/metodo-agentes.md`](../../docs/metodo-agentes.md) §7). No gatilho 7 roda igual, com o resumo do contexto do trabalho do PR antes da fila, e **não limpa** no fim (passo 7). Nada do que vale da conversa se perde quando ela é limpa, e nada entra na memória sem o ok do dono. Não muda código, não junta PR de código, não apaga arquivo.

**É a rede de segurança.** Correção, decisão e explicação útil do dono já sobem na hora, durante a conversa (§7.9). Aqui entra só o que escapou; o que já foi gravado conta como "igual" e não se repete.

Leia o §7 inteiro antes de começar: teste de utilidade (§7.2), modelo de contexto (§7.4), fluxo (§7.5) e o que é proibido (§7.7).

## Fluxo do agente

0. **No gatilho 7 (PR juntado):**
   - lê só a conversa **desde o PR anterior juntado nesta sessão até este** (sem PR anterior: desde o começo da sessão);
   - abre com um resumo do contexto em até 5 linhas (o que o PR resolve, por quê, decisões do caminho, o que ficou pendente);
   - **não mostra a fila para aprovação:** grava direto (passo 5) e avisa numa linha o que gravou (metodo-agentes §7.5, exceção do gatilho 7).
1. **Revisar a conversa inteira**, inclusive o resumo de compactação, se houver. Procurar falas do dono que passam nas 4 perguntas do §7.2: correção, decisão numa escolha, "anota isso", entrega aprovada com o porquê. Pular aprovação curta, pergunta, status, comando, dado pessoal e segredo.
2. **Comparar com o que já existe** antes de propor, inclusive o que a escrita na hora (§7.9) já gravou nesta conversa: os `G-` (`docs/gosto/` da constituição), os `D-` (`docs/decisoes/` do projeto), as regras do projeto e a busca da memória (`buscar`, camadas L3 e L2). Para cada candidato, decidir: igual (só liga a fala como evidência) · complementa · substitui · novo.
3. **Juntar os pendentes:** registros com `status: proposto` de sessões anteriores voltam para a fila.
4. **Mostrar a fila**, numerada, até 20 por vez, uma linha cada:
   ```text
   1. G- novo · "Card de KPI tem 3 submétricas" · "fala curta do dono" (data)
   2. D- substitui D-007 · "Deploy só da main" · "fala curta" (data)
   3. igual a G-012 · só liga a fala como evidência
   ```
   Pedir a resposta no formato "1 ok, 2 não, 3 edita: …". Fila vazia: dizer isso em uma linha e ir para o passo 6.
5. **Gravar** (gatilho 6: só o que o dono aprovou; gatilho 7: tudo o que passou no teste e na comparação, com `aprovado_por: regra do gatilho 7`), no molde [`../../docs/_moldes/registro.md`](../../docs/_moldes/registro.md): `status: vigente`, `aprovado_por` e `aprovado_em` com a palavra dele. Item que o dono não comentou fica `proposto` (silêncio não é aprovação). "não" descarta. Commit numa branch de docs e PR, pelas regras de git do projeto.
6. **Subir a conversa como bruto (L0)**, só no Claude Code e só se o coletor estiver instalado nesta máquina:
   ```bash
   bun <clone do space_memoria_backend>/collector/index.ts --sessao <id da sessão>
   ```
   O id é o nome do `.jsonl` desta conversa em `~/.claude/projects/<pasta do projeto>/` (o mais recente). Mostrar só o resumo (`found`/`saved`). Coletor ausente: dizer em uma linha e seguir.
7. **Limpar (só no gatilho 6):** com uma ferramenta de limpar sessão disponível, usá-la; senão, dizer ao dono "pronto, pode rodar `/clear`".
8. **Relatório em 3 linhas:** quantos gravados (com os ids), quantos ficaram propostos, se a conversa subiu.

## Leis

- Nunca gravar `vigente` sem o ok do dono para aquele item, fora do gatilho 7.
- Nunca limpar antes de mostrar a fila, e nunca limpar com a gravação ou o PR falhando sem avisar.
- A conversa inteira sobe só aqui (ou por ordem do dono): nada de hook ou agendamento. Os registros sobem na hora (§7.9).
- Credencial, token e dado pessoal nunca vão para um registro nem para o chat.

## Método de execução

Segue [`../../docs/metodo-agentes.md`](../../docs/metodo-agentes.md). Registro: [`CORRECOES.md`](CORRECOES.md). Sem âncora: a skill roda inteira numa resposta e encerra a conversa.

| Etapa | Subagente | Entrega | Pronto quando | Exemplo real | Quem aprova |
|-------|-----------|---------|---------------|--------------|-------------|
| Revisão e fila | Não: o Controlador tem a conversa | Fila numerada | Cada item tem tipo, título, fala e a comparação (igual, complementa, substitui, novo) | Falta exemplo real | Dono (ok, não, edita) |
| Gravação | Não | `.md` no molde + PR de docs | Só os itens com ok, com a palavra do dono em `aprovado_por` | Falta exemplo real | Controlador |
| Subir e limpar | Não | Resumo do coletor + `/clear` | `saved` mostrado ou coletor ausente avisado | Falta exemplo real | Dono (roda `/clear`) |
