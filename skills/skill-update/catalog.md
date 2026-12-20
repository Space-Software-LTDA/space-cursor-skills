# Catálogo das skills Space

Fonte: repo `space-cursor-skills` → pasta `skills/`.  
Destino no Cursor: `SKILLS_DEST_PATH` (por máquina). Hub: **`/skill-update`**.

Atualizar **este arquivo** sempre que criar, renomear ou remover uma skill.

| Skill (pasta) | Trigger | Função | Artefatos locais | ClickUp env |
|---------------|---------|--------|------------------|-------------|
| `skill-update` | `/skill-update` | Hub: sync, manutenção, catálogo, regras transversais | N/A (só docs da skill) | Não |
| `create-feature` | `/create-feature` | Feature nova num projeto existente, do pedido ao PR: demanda → snapshot/dores → impactos → regras e métricas → canvas (DS geral + DS do produto) → "pode codar" → banco (`banco.md`) → código com componente reutilizável → lado a lado em 3 larguras → revisor sem contexto → validação do dono → PR para `HML`. Só ordem, gates e critérios; aponta para a constituição | `docs/demandas/` do projeto (versionado) + canvas + âncora em `.docs/create-feature/` | Não |
| `redesign` | `/redesign` | Redesenho de telas de produto existente: escopo e nível (P · M · G) → demanda → base aprovada → por tela: levantamento → pacote (memória: `ja_foi_dito`/`buscar`, `G-`/`D-` por id) → um desenhista → lint → uma revisão (teto 2) → OK do dono (fala em itens, não comentado congelado) → fechar (gatilho 7) → tarefas ou código | `docs/demandas/` do projeto; `.docs/redesign/ANCORA.md` | Não |
| `po-techlead-scrum` | anexar / PO-task | Tasks ClickUp + contrato Apidog (Objetivo → regra → DB → rotas → task) | `.task/` | Sim (`clickup.env` + `apidog.env`) |
| `project-context-doc` | anexar / contexto produto | Doc de contexto + Docs ClickUp | `.docs/` (+ multipágina se aplicável) | Sim |
| `qa-space` | `/qa-space` | QA front + Space DS + DS produto/`P-…` se houver + ui-gosto (geral + tipo §11) + REPORT | `.task/` | Não |
| `design-system-forge` | `/design-system-forge` | Cria: diagnóstico · manual da marca (prancha) · DS doc + tokens · Fundamentos + componentes no canvas (Pencil padrão; fonte aprovada → importar peças reais; um exemplar por componente, nada duplicado; Essenciais × Draft × Rascunho; proporções de mídia por amostras). Modos Extrair/Criar · Q1–Q19 · GATE ACCEPT · confronto com gosto · essencial → pergunta ouro | `.docs/` + canvas | Não |
| `design-system-apply` | `/design-system-apply` | Aplica: diagnóstico das telas · A DS×gosto→OK · B varredura + espelho no canvas→OK · C correção/redesenho no canvas em loop até ALIGNED + `DIFERENCAS_PARA_DEVS.md`. Construtor = secundário; código nunca | `.docs/` + canvas | Não |
| `product-from-idea` | `/product-from-idea` | Cria produto da ideia à tarefa: 12 fases (discovery → mercado → protótipo → MVP → contrato → setup → DS → telas → protótipo navegável (8.5) → revisão → manual comercial → tarefas), Controlador + subagente por fase, verdade em `.docs/`, não coda. Chama Forge (7), Apply (8) e PO (11) | `.docs/` + canvas + âncora no workspace (`AGENTS.md` + `.cursor/rules/`) | Não (o PO usa) |
| `limpar-sessao` | `/limpar-sessao` | Antes de limpar a conversa: revisa a sessão, fila numerada de candidatos `G-`/`D-` (teste de utilidade e comparação com o que existe), grava só o aprovado pelo dono, sobe a conversa como bruto (`collector --sessao`) e limpa. Gatilho 6 de `metodo-agentes.md` §7 | Registros `G-` (constituição) e `D-` (projeto), versionados | Não |
| `replicar-mysql` | `/replicar-mysql` | Monta e confere réplica MySQL (origem → destino, Docker/EasyPanel, GTID): `ssh` (instala a chave sozinho; cola só se nada entrar) → `listar` (confirmar a casa) → `criar-destino --confirmo` se o MySQL de destino não existir (API do EasyPanel, token em arquivo 600) → `verificar` → OK do usuário → `montar --confirmo` (cria a ponte se a origem não tem porta) → `status`; `ponte`; `bloquear-porta`. Senha nunca na tela; dump guardado no destino | Nenhum (script em `scripts/`) | Não |
| `subir-app-easypanel` | `/subir-app-easypanel` | Sobe app/casa/projeto novo num servidor com EasyPanel: entradas → reconhecer → DNS → modelo → build no servidor (registry local) → serviços nativos pela API (`createFromSchema`, sem Compose) → inicialização → Tailscale → destino e réplica via `replicar-mysql`. Passos de produto em `exemplos/<produto>.md` (bet). Token só em arquivo 600; nunca imprime corpo de resposta | Nenhum (usa scripts do repo do produto; `.task/` só a âncora) | Não |

**Todas** as skills seguem [`docs/metodo-agentes.md`](../../docs/metodo-agentes.md) (Controlador + subagente por etapa · Pronto quando + exemplo real · revisor sem contexto · correções → `/skill-update`) e têm `CORRECOES.md` na pasta.

Skills de produto **leem `docs/README.md` primeiro**. Conteúdo das skills = **genérico** (qualquer produto); dado de cliente só na conversa ou em `exemplos/`.

## Quem chama quem

```text
/skill-update          → mantém o pack (sync, nova skill, path, .env)
create-feature         → Controlador: fases 1–12 de uma feature num projeto existente; gates (regras aprovadas · "pode codar" · validação do dono); grava em docs/demandas/; termina no PR para HML
redesign               → Controlador: redesenho tela por tela (fases 0–10), consulta a memória antes de perguntar; nível G → create-feature; entrega a po-techlead-scrum ou create-feature (fases 7–12)
po-techlead-scrum      → Objetivo → regra → DB → Apidog → task ClickUp
qa-space               → grava .task/; NÃO publica ClickUp (passa pro PO)
project-context-doc    → grava .docs/; publica Doc ClickUp após aprovação
design-system-forge    → diagnóstico → manual → DS + canvas (essencial) → confronto gosto → STOP; pergunta ouro
product-from-idea      → Controlador: fases 0–11 (+ 8.5 protótipo navegável, molde em modules/08b-prototipo-navegavel/molde/); subagente por fase; chama forge (7) → apply (8) → po-techlead (11)
design-system-apply    → diagnóstico → A (DS×gosto)+OK → B (varredura + espelho canvas)+OK → C (loop no canvas) → ALIGNED + DIFERENCAS_PARA_DEVS
```

## Docs do repo (não são skills)

| Arquivo / pasta | Papel |
|-----------------|--------|
| `docs/` | **Constituição** (entry-point, ouro, anti-padrões, DS, git, stack, **método de execução** `metodo-agentes.md`). Mapa: `docs/README.md` — cada skill lê esse README primeiro |
| `skills/*/CORRECOES.md` | Registro dos erros corrigidos de cada skill (fluxo F do `/skill-update`) |
| `AGENTS.md` | Direcionamento do agente ao abrir o repo |
| `.cursor/rules/space-cursor-skills.mdc` | Rule always-on no repo |
| `README.md` | Setup humano + tabela `.env` |
| `src/sync.ts` | Implementação do `npm run sync` (copia `skills/` **e** `docs/`) |
| `skills/po-techlead-scrum/estruturador-clickup.md` (+ espelho `skill.md` na raiz) | **Prompt ClickUp** (AI Skill Estruturador) — não é skill Cursor; colar no ClickUp após editar |
