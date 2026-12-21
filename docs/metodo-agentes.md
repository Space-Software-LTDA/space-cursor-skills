# Método de execução das skills Space

> Vale para **todas** as skills do pack. Cada skill aplica este método às próprias etapas (seção **“Método de execução”** do `SKILL.md`) — sem copiar este texto.  
> Origem: piloto de criação de produto (setembro de 2026), em que estas quatro práticas foram as que mais seguraram a qualidade; ampliado em 2026-10-24 com as regras de execução de um projeto real (modelo pela tarefa, checkpoints, processos, roteamento de correção).  
> Fora das skills, o mesmo método vale para o trabalho do dia a dia num projeto: cada solicitação vira demanda ([metodo-demandas.md](metodo-demandas.md)) e cada etapa é executada por subagente com o cartão [`_moldes/tarefa-subagente.md`](_moldes/tarefa-subagente.md).

## Dicionário

| Termo | O que é |
|-------|---------|
| **Controlador** | O chat principal. Conduz as etapas, abre os subagentes, valida o que eles entregam e pede o OK do humano. Não faz o trabalho pesado da etapa |
| **Subagente** | Um agente novo, com contexto limpo, aberto para **uma** etapa (ou um item de uma etapa longa). Entrega o artefato e encerra |
| **Cartão** | O texto curto que o Controlador passa ao subagente ao abrir (e que o subagente devolve ao terminar). Substitui o histórico do chat |
| **Artefato** | O arquivo que a etapa produz (`.docs/…`, `.task/…`, canvas). É a verdade; o chat não é |
| **Pronto quando (DoD)** | O critério verificável de que a etapa terminou — com evidência (arquivo, print, linha), não opinião |
| **Revisor sem contexto** | Subagente novo que confere o artefato **sem** ter visto a conversa: recebe só o artefato, os critérios e as leis |
| **Lista de correções** | Tabela do que foi corrigido na sessão, com a causa e o que muda na skill |
| **Checkpoint** | Linha "feito até aqui: …" que o subagente grava no artefato (ou na etapa) ao terminar cada parte. Permite retomar se ele for interrompido |
| **Regras do projeto** | Arquivo de regras sempre ativo do repositório (ex.: `.claude/CLAUDE.md`, `AGENTS.md`), escrito pelo dono do repositório |

---

## 1. Controlador + um subagente por etapa

**Por quê:** conversa longa degrada o agente (contexto sujo, decisões esquecidas, gravação interrompida). Contexto limpo a cada etapa + verdade em arquivo resolve.

| Papel | Faz | Não faz |
|-------|-----|---------|
| **Controlador** | Declara a etapa; abre o subagente com o cartão; valida o artefato contra o “Pronto quando”; leva ao humano só as decisões dele; encerra o subagente; abre o próximo | Trabalho denso da etapa; misturar duas etapas no próprio contexto |
| **Subagente** | Lê o cartão e os arquivos indicados; executa só aquela etapa; grava o artefato; devolve o cartão de retorno | Continuar para a etapa seguinte; decidir pelo humano |

**Regras:**

1. **Ônibus = artefato em disco.** O próximo subagente lê o arquivo, nunca o histórico do anterior.  
2. **Etapa longa** (muitas telas, fatias, rotas, módulos): subagente novo **por item**, ou quando a conversa do subagente ficar longa. Não reaproveitar o mesmo por dias.  
3. **Paralelo** quando os itens são independentes (ex.: varrer várias telas, revisar vários arquivos). Decisões do humano continuam **uma por vez**.  
4. **Quando não precisa:** pedido de uma etapa só e curto (ex.: um sync, uma pergunta). O chat resolve direto.  
5. **Sem ferramenta de subagente:** um chat novo por etapa, colando o mesmo cartão.
6. **Modelo pela tarefa, sem tabela fixa:** quando a ferramenta deixar escolher o modelo, o Controlador escolhe **pela complexidade e pelo risco da tarefa**. Referência: varredura, leitura e troca mecânica → o mais leve; implementação e desenho seguindo regra escrita → intermediário; revisão de dinheiro, de regra de negócio ou caso ambíguo → o mais forte. Nomes de modelo mudam por ferramenta e por época: não fixar uma tabela de modelos em skill nem em regra de projeto.  
7. **Correção pequena** (1 ou 2 passos: um texto, um botão) o Controlador faz direto, sem abrir subagente — cada subagente relê tudo do zero e custaria mais.  
8. **O contexto do subagente são os documentos:** o artefato da etapa (objetivo, como, resultado esperado, pronto quando) + as seções exatas das regras e da constituição. Nunca a conversa.  
9. **Subagente não pergunta ao humano.** Dúvida volta como "Aberto" no cartão de retorno; o Controlador decide ou pergunta.  
10. **Checkpoints e retomada:** o subagente grava um checkpoint ao terminar cada parte. Subagente interrompido (limite de uso, erro) é retomado pela ferramenta, quando ela permitir, ou um novo continua a partir do último checkpoint.  
11. **Paralelo só com fronteira clara:** dois subagentes nunca editam o mesmo arquivo; no canvas (Pencil, Figma), um editor por vez.  
12. **Processos:** o subagente só encerra processo que **ele mesmo** abriu, filtrando pela linha de comando (ex.: o diretório de perfil próprio do navegador automatizado). Proibido encerrar em massa (`taskkill`, `Stop-Process`, `pkill` geral de navegador, `node`, `php`): isso fecha o navegador do humano e os servidores locais. Caso real: 2026-10-21.

Em projeto com [método de demandas](metodo-demandas.md), o cartão é o molde [`_moldes/tarefa-subagente.md`](_moldes/tarefa-subagente.md): a etapa da demanda vira a especificação e o subagente preenche nela o resultado. Os dois cartões abaixo são a forma curta, usada pelas skills.

**Cartão de abertura (Controlador → subagente):**

```text
Você é o subagente da etapa {N — nome} da skill {skill}.
Objetivo: {1 linha}.
Artefato: {caminho} (criar do template se não existir)
Ler antes: {SKILL.md da skill} · {arquivos da etapa} · {exemplos reais da etapa} · ../docs/metodo-agentes.md
Já decidido: {3 bullets} | Aberto: {ou “nada”}
Pronto quando: {DoD da etapa, copiado da tabela da skill}
Ao terminar: devolver o cartão de retorno. Não seguir para a próxima etapa.
```

**Cartão de retorno (subagente → Controlador):**

```text
Etapa {N} — situação: pronto | bloqueado | precisa de decisão
Artefato: {caminho}
Evidência do “Pronto quando”: {onde está cada item}
Decisões para o humano: {opções + recomendação} | nenhuma
Correções feitas nesta etapa: {lista} | nenhuma
```

---

## 2. Etapas com “Pronto quando” e exemplos reais

**Por quê:** etapa sem critério de fim vira “parece bom”; exemplo inventado vira padrão inventado.

Toda skill tem, no `SKILL.md`, uma tabela de etapas:

| Coluna | O que vai |
|--------|-----------|
| Etapa | Nome humano da etapa |
| Subagente | Sim (qual) · Não (o próprio Controlador) |
| Entrega | O artefato e onde fica |
| Pronto quando | Critério verificável, com evidência |
| Exemplo real | Arquivo em `exemplos/` (caso real) ou “falta exemplo real” |
| Quem aprova | Humano · Controlador · Revisor |

**Regras:**

1. **Pronto quando verificável:** “arquivo X com seções A, B, C”, “print desta sessão de cada tela”, “PO respondeu ‘pode publicar’”. Proibido: “bem feito”, “completo”, “revisado”.  
2. **Exemplo real, nunca ilustrativo:** caso real de um produto (em `exemplos/`, com dado de cliente só lá) ou referência pública baixada. Sem exemplo real → escrever “falta exemplo real” na tabela; é pendência da skill, não licença para inventar.  
3. **Exemplo é de forma, não de conteúdo:** copiar a estrutura e a densidade, nunca o domínio do caso.  
4. **Anti-padrões da etapa** ficam ao lado (o erro típico que já aconteceu).

---

## 3. Revisor sem contexto

**Por quê:** quem fez o trabalho “aprova o próprio conserto” e entende o que um leitor de fora não entenderia. Um agente que nunca viu a conversa enxerga o que falta no artefato.

**Quando:** ao fim da skill (antes da entrega ao humano) e em etapas críticas que a skill marcar.

**Como:**

1. O Controlador abre um **subagente novo** e passa só: o artefato, os critérios (“Pronto quando” + critérios de aceite da skill), as leis da constituição que se aplicam e as evidências (prints, relatórios). **Nunca** o histórico do chat.  
2. **Duas passagens:** A — conteúdo (cada critério numa linha própria, com evidência de onde está); B — clareza (“um leitor de fora entenderia sem a conversa?”).  
3. **Proibido colapsar critérios** (`1–7 OK`). Uma linha por critério.  
4. **Busca residual com evidência:** procurar no artefato os erros típicos (recado de processo, abreviação, termo sem explicação, placeholder) e anotar o que achou ou “zero ocorrências”.  
5. **Visual se confere abrindo o print** (ou o canvas), não lendo a descrição.  
6. O revisor **lista** as correções; o Controlador decide com o humano o que aplicar. Revisão rasa (sem evidência por critério) → o Controlador devolve.

A re-conferência cega do `design-system-apply` (conferir de novo sem olhar a lista do que foi corrigido) é a mesma ideia aplicada a cada rodada.

---

## 4. Toda correção vira atualização da skill

**Por quê:** erro corrigido só na conversa volta na próxima vez. A skill aprende quando a correção é registrada nela.

**Gatilhos:** o humano corrigiu o agente · o revisor achou uma falha · o agente percebeu um erro próprio · o humano deu uma diretriz que vale além desta tarefa.

**Fluxo:**

1. **Na hora:** corrigir o artefato (troca limpa, sem nota de “corrigido”).  
2. **Ao fim da etapa ou da sessão:** montar a **lista de correções** no chat:

   | # | O que estava errado | Por que aconteceu (causa) | Correção no artefato | O que muda na skill |
   |---|--------------------|---------------------------|----------------------|---------------------|

3. **Chamar `/skill-update`** (fluxo “Registrar correção”): editar a skill no repo de forma **genérica**, registrar no `CORRECOES.md` da skill e rodar o sync.  
4. **Não vai para a skill:** dado do produto (preço, nome, ID) e preferência pontual do humano que não vale para outros produtos — fica no artefato.

**Para onde vai cada correção (roteador):**

| A correção é… | Vai para | Como |
|---------------|----------|------|
| Regra geral de trabalho (vale para qualquer projeto Space) | Esta constituição (`docs/`) ou a skill | `/skill-update`, de forma genérica; o caso do projeto pode entrar como exemplo curto |
| Regra que só vale num projeto, ou exceção do projeto à constituição | Regras do projeto (ex.: `.claude/CLAUDE.md`), na seção do assunto, como regra afirmativa | Edição direta pelo Controlador, com o motivo e a data |
| Fato de como o sistema funciona hoje | `docs/sistema/` do projeto | No fechamento da demanda |
| Decisão de uma demanda | Tabela de decisões da demanda | Na hora |
| Gosto ou decisão do dono que vale além da tarefa (passa no teste do §7.2) | Registro `G-` (gosto) ou `D-` (decisão), um arquivo por regra | Fluxo do §7.5: proposta numa linha, ok do dono, grava e indexa |

Na dúvida, geral, com a parte particular como exemplo. Correção geral presa nas regras de um projeto não chega aos outros (caso real, outubro de 2026: regras de banco e de tela de um projeto ficaram semanas só nele).  
5. Skill ainda em rascunho local (não promovida): o registro vai para o arquivo de lições do rascunho; ao promover, as lições viram regra.

---

## 5. Âncora no projeto (o agente não perde o papel)

**Por quê:** o conteúdo de uma skill entra na conversa uma vez, quando ela é chamada. Em conversa longa o histórico é resumido e as regras da skill podem sair do que o agente vê — ele esquece o papel, pula etapa, pergunta de novo o que já foi decidido. Regra sempre ativa e `AGENTS.md` são reinjetados a cada mensagem; o texto da skill, não.

**Regra:** ao ser chamada, a skill cria (ou atualiza) uma **âncora curta** no projeto. A âncora **aponta** para a skill — nunca copia as regras dela (cópia envelhece e vira segunda fonte da verdade).

```markdown
# Âncora — {skill}
Skill: {caminho do SKILL.md lido nesta máquina} (sync de {data})
Papel: {1 linha: o que faz e o que não faz}
Etapa atual: {etapa · item}
Verdade: {artefatos onde está o trabalho}
Leis duras: {3 a 5, em uma linha cada}
Próximo passo: {1 linha}
```

| Onde a skill roda | Onde fica a âncora |
|-------------------|--------------------|
| **Workspace dedicado** ao trabalho da skill (ex.: workspace de criação de produto) | Regra `.cursor/rules/{skill}.mdc` sempre ativa e curta + `AGENTS.md` curto, gerados do modelo da skill. A pasta inteira existe para aquilo |
| **Repositório de código** (PO, QA, contexto, Apply num produto existente) | Só o arquivo `ANCORA.md` dentro da pasta de artefatos (`.task/{projeto}/` ou `.docs/{skill}/`), já fora do git. **Proibido** a skill escrever no `AGENTS.md` do repositório ou criar regra sempre ativa nele |

A proibição é para a **âncora da skill**. As **regras do projeto**, escritas pelo dono do repositório (ex.: `.claude/CLAUDE.md`), podem e devem existir: guardam o que é do projeto e as exceções a esta constituição, e começam mandando ler a constituição. A skill não escreve nelas; correção de regra do projeto segue o roteador do §4.

**Uso:**

1. O Controlador lê a âncora no começo de cada etapa e, por ela, **relê o `SKILL.md` original** antes de agir.  
2. Ao fechar uma etapa, atualiza “Etapa atual” e “Próximo passo”.  
3. Ao terminar a skill, marca a âncora como concluída (não apaga — vira registro).  
4. Âncora com “sync de {data}” mais antiga que a skill instalada → reler a skill e regravar a âncora.

## 6. Leis comuns (curtas)

| Lei | Em uma frase |
|-----|--------------|
| Artefato é a verdade | O que não está gravado não está decidido |
| Eco → confirma → grava | Repetir em português claro o que entendeu e confirmar antes de gravar algo novo |
| Perguntar só o necessário | Decisão de produto ou de gosto sem regra → humano; o que uma regra escrita já responde → o agente resolve e informa |
| Propagação | Decisão nova que mexe num artefato anterior → atualizar o artefato dono na mesma rodada |
| Sem pressa | Ler o arquivo inteiro antes de editar; inspecionar **tudo** (todas as telas, todos os quadros), não uma amostra |
| Clareza para leigo | Termo técnico explicado na primeira vez; nada de recado de processo ou de conversa dentro do artefato |
| Nada apagado sem OK | Versão antiga vai para uma área de rascunho |
| Limpar ao terminar | Tarefa concluída (PR juntado ou entrega aceita pelo humano) → o agente remove o que **ele mesmo criou** para ela e não serve mais: worktree e branch local já juntadas, container, imagem e rede de teste, processo ou servidor deixado rodando, arquivo temporário, entrada de stash. Não toca no que é de outra sessão em andamento nem no ambiente principal; volume ou arquivo com dado só com OK (e "Bases de usuários nunca apagadas" vale). Ao fechar, diz em uma linha o que removeu e o que ficou, e por quê. A lista do que conta como ambiente principal é do projeto |
| Arquivo de trabalho protegido | Canvas e arquivos grandes: cópia com data antes e depois de cada rodada; um só editor aberto; conferir que o arquivo mudou no disco |
| Responder em português | Toda resposta, explicação, documento e comentário de script em português (pt-BR), desde a primeira mensagem |
| Ideia não é ordem | Quando o humano diz "mas passa", "já é opinião minha" ou comenta uma alternativa, é conversa: responder e perguntar se quer mudar. Não sair alterando |
| Impactos antes de mexer | Antes de propor ou executar, listar o que mais muda (cada front, dinheiro, métricas, banco, integrações, multi-tenant, operação). A lista de áreas é do projeto; o passo está em [metodo-demandas.md](metodo-demandas.md) §4.6 |
| Métrica num dicionário só | Antes de pôr métrica em tela ou relatório, procurar no dicionário de métricas do projeto: existe → mesmo nome e mesma fórmula; não existe → criar a entrada (nome, definição, fórmula, fonte, data) e só depois usar. Nada de dois nomes para a mesma coisa. Toda informação de uma página segue o filtro de período de cima, salvo valor "agora", sempre marcado |
| Plano aprovado mora no repositório | Dentro da demanda (`docs/demandas/…`), nunca só na pasta de planos da ferramenta |
| Bases de usuários nunca apagadas | Em qualquer limpeza (PC, servidor, pasta): arquivo com dado de usuário (dump, banco, planilha, CSV, JSON de base, ZIP de base, texto com e-mail ou telefone) é salvo e agrupado num lugar só, com a origem anotada, mesmo dentro de pasta marcada para apagar. Não copiar o conteúdo para o chat nem para docs: só nome, tamanho e tipo de dado |
| Marca do humano é dele | Em lista que o humano marcou, só preencher item em branco; conferir as marcas antes e depois de editar |
| Memória só com o ok do dono | Registro na memória dos agentes segue o §7: teste de utilidade, modelo de contexto, ok do dono; silêncio não é aprovação |
| Credencial fora do texto | Credencial nunca vai para o git, para `docs/` nem para o chat: só o nome do serviço e onde está guardada ([padrao-ouro.md](padrao-ouro.md) GO-09) |

---

## 7. Memória dos agentes: o que entra e como (LEI, desde 2026-12-20)

**Por quê:** a memória (banco com busca por significado) só ajuda se devolver a regra que vale. Fala solta, sem contexto, enche o banco de ruído; histórico e fala velha devolvidos como regra fazem o agente errar com confiança. Regra do dono: "nem toda coisa que eu falo é informação útil para salvar"; "uma frase, uma informação minha sem contexto vira inútil".

Métodos que embasam: registro de decisão (ADR/MADR), registrar durante o trabalho (KCS), comparar com o que já existe antes de gravar (Mem0), frase de contexto antes do vetor (Contextual Retrieval) e uma ideia por registro (nota atômica).

### 7.1 A fonte é o arquivo no git
O banco é um índice que se reconstrói do zero. Nenhum registro curado existe só no banco. Onde mora:
- **`G-` (gosto do dono, vale para qualquer produto):** `docs/gosto/G-###-slug.md` desta constituição. O [ui-gosto.md](ui-gosto.md) guarda os princípios e aponta para eles.
- **`D-` (decisão de um projeto):** `docs/decisoes/D-###-slug.md` do repositório do projeto.
- Molde: [`_moldes/registro.md`](_moldes/registro.md).

### 7.2 Teste de utilidade
Uma fala do dono só vira registro se passar nas quatro perguntas:
1. Vale além desta tarefa?
2. Muda o que um agente faz no futuro (regra, gosto, decisão, fato do sistema, lição de erro)?
3. Tem um porquê, dito ou que dá para tirar do contexto?
4. É nova ou muda algo que já existe? Se já existe, não duplica: atualiza, substitui ou só liga a fala como evidência.

**Nunca vira registro:** aprovação curta ("pode", "ok", "sobe"), pergunta, status do momento, comando operacional, desabafo sem regra, dado pessoal, segredo.

### 7.3 Gatilhos

| # | Gatilho | Como o agente percebe | Gera |
|---|---|---|---|
| 1 | Correção do dono | "já falei", "de novo", "sempre", "nunca", "não é assim"; é o roteador do §4 | `G-` ou regra |
| 2 | Decisão numa escolha | O dono responde uma pergunta de abordagem e a resposta vale para o futuro | `D-` |
| 3 | Ordem explícita | "anota isso", "isso é regra", "guarda isso" | O tipo indicado |
| 4 | Entrega aprovada | "aprovei", "ficou ótimo" numa tela ou fluxo | Exemplo positivo num `G-` |
| 5 | Demanda concluída | A ficha muda para concluída | Candidatos `D-` da tabela de decisões |
| 6 | **Limpar a sessão** | O dono manda limpar ("limpa a sessão", `/limpar-sessao`) | Antes de limpar: revisa a conversa, mostra a fila de candidatos, grava só o aprovado, sobe a conversa como bruto e só então limpa |
| 7 | **PR juntado, em qualquer base** (`HML` ou `main`) | O agente junta o PR na sessão, ou fica sabendo que ele foi juntado (conferência de status no começo da sessão) | Lê só a conversa **desde o PR anterior até este**; monta o resumo do contexto e a fila; **grava e sobe sem perguntar** (exceção do §7.5) e avisa numa linha o que gravou. Sobe a conversa como bruto e reindexa os docs e a descrição do PR. Assim nada depende só de o dono mandar limpar |
| 8 | Explicação útil | O dono explica um problema e uma solução que serve para outros casos, mesmo sem ser correção | `G-` ou `D-` (lição) |

**Os gatilhos 1 a 4 e 8 sobem na hora**, pela escrita na hora (§7.9), sem esperar PR nem limpeza. **Os gatilhos 6 e 7 são a rede de segurança:** rodam o fluxo da skill `limpar-sessao` (no gatilho 7, sem limpar no fim) e pegam o que escapou; o que já subiu na hora conta como "igual" e não se repete. Dono, 2026-12-21: "Em qualquer momento você manda uma mensagem corrigindo, tem que subir [...] também tem que subir na hora, não esperar PR".

### 7.4 Modelo de contexto (todo registro curado tem)

| Campo | Pergunta |
|---|---|
| `id`, `tipo`, `titulo` | `G-###` gosto · `D-###` decisão; título numa frase |
| `regra` | O quê? 1 a 3 frases, no imperativo |
| `porque` | Por quê? O que acontece se não seguir |
| `escopo` | Onde? global · projeto · repo · tela · componente |
| `para_quem` | Quem obedece? (quem desenha tela, revisor, deploy, banco…) |
| `quando` | Em que situação vale; `vigente_desde` |
| `como_aplicar` | Faz / não faz, com exemplos |
| `evidencia` | Fala literal do dono + data; PR, tela ou nó citados |
| `gatilho` | Qual dos 7 gerou |
| `status` | proposto · vigente · superado; `substitui` / `substituido_por` |
| `aprovado_por`, `aprovado_em` | Sempre o dono, com a palavra dele |

Ao indexar, a frase de contexto (tipo, escopo, título) vai na frente do texto. Um registro = um trecho, sem cortar.

### 7.5 Fluxo
1. Gatilho.
2. O agente busca na memória e nos registros algo parecido e decide: **igual** (só liga a fala como evidência) · **complementa** (propõe atualizar) · **contradiz** (propõe substituir; o antigo vira superado) · **novo** (escreve o registro inteiro).
3. Propõe numa linha: "Registro G-041 'Card de KPI tem 3 submétricas' (substitui G-012)? ok".
4. **ok** → grava o `.md`, commit na branch de docs, indexa como vigente. **não** → descarta. **edita: …** → ajusta e grava.
   - **Exceção, escrita na hora (§7.9):** o agente não pergunta. Grava como vigente o que passou no teste do §7.2 e na comparação do passo 2, com `aprovado_por: regra da escrita na hora`, e avisa numa linha. Decisão tomada pelo agente, sem o sim do dono, sobe só como `proposto`.
   - **Exceção, gatilho 7 (PR juntado):** o agente não pergunta. Grava como vigente o que passou no teste do §7.2 e na comparação do passo 2, com `aprovado_por: regra do gatilho 7`, e avisa numa linha ("Gravei D-012, D-013"). O dono corrige depois, se quiser ("tira o D-013" vira `superado`). Dono, 2026-12-20: "Do último PR até esse PR, o histórico de conversa, extrair as coisas e fazer a fila para subir [...] nem me pergunta, ele só faz e sobe".
5. Sem resposta → fica `proposto` e volta na próxima revisão (gatilho 6 ou 7). **Silêncio não é aprovação:** item que o dono não comentou nunca vira vigente, nem "aprovado pelo dono" numa ficha.

O dono só diz ok, não ou edita; o agente escreve o registro com o contexto que tem em mãos. Em lote (seed, demanda concluída): até 20 por vez, numerados.

### 7.6 Camadas de autoridade
A busca devolve por camada, a de mais autoridade primeiro. A camada de cima sempre vence; a data só desempata dentro da camada.

| Camada | O que é | Exemplos |
|---|---|---|
| L3 Norma | O que deve ser feito | regras do projeto (`CLAUDE.md`), esta constituição, skills, agentes, `G-`, `D-` |
| L2 Estado | Como o sistema é hoje | `docs/sistema/`, dicionário de métricas, DS do produto, casos de teste |
| L1 Histórico | O que aconteceu | demandas, PRs, planos, docs de branch que não é a principal |
| L0 Bruto | Evidência crua | falas do dono; respostas de agente só quando pedidas |
| Arquivo | Fora da busca padrão | referências, moldes, cópias |

Conteúdo sensível (dado pessoal, token, senha) que chegar ao banco junto de uma conversa é guardado como veio e sai **mascarado** em toda resposta; sem máscara, só para quem o dono marcou como ADM.

### 7.7 Proibido
- Gravar `vigente` sem o ok do dono, fora da escrita na hora (§7.9) e do gatilho 7. Decisão do agente sem o sim do dono nunca é vigente.
- Deixar fala do dono que passa no §7.2 só na conversa, em nota solta ou esperando PR ou limpeza.
- Perguntar ao dono, decidir gosto ou regra, ou entregar sem a consulta do §7.8.
- Registro só no banco.
- Resumir com IA e jogar fora a fala original.
- Um registro com várias regras.
- Subir a conversa inteira a cada mensagem, por hook ou agendamento, sem o dono ter definido. O que sobe na hora (§7.9) é o registro e a fala de origem dele, não a conversa.

### 7.8 Consulta: quando e como ler a memória

**Por quê:** memória que ninguém lê não evita erro repetido. Dono, 2026-12-21: "não sei se ele andou consultando, parece que não, porque ele repetiu muito erro. Então a regra de consulta deixar muito clara quando e como consulta".

Ferramentas do MCP `space-memoria`: `buscar` (regras e estado por assunto), `ja_foi_dito` (se o dono já falou isso), `fonte` (de onde veio um trecho), `buscar_historico` (o que aconteceu).

**Quando, sempre:**

| # | Momento | Ferramenta | O que fazer com o resultado |
|---|---|---|---|
| 1 | Começo de cada tarefa, tela ou etapa | `buscar` pelo assunto, camadas L3 e L2 | Ler os `G-`, `D-` e leis que voltarem **antes** de começar; os que valem entram na lista da tarefa pelo id |
| 2 | Antes de perguntar ao dono ou decidir gosto, regra ou abordagem | `ja_foi_dito` com a dúvida em uma frase | Achou → aplica e cita a fala com a data, **sem perguntar de novo**. Não achou → pergunta |
| 3 | Quando o dono corrige | `ja_foi_dito` com a correção | Já tinha sido dito → é **erro repetido**: dizer isso na resposta, ligar a fala como nova evidência do registro e anotar a causa (§4) |
| 4 | Antes de entregar | — | Conferir a entrega contra a lista do momento 1, item por item |
| 5 | Dúvida de onde veio uma regra | `fonte` do trecho | Ler o contexto antes de aplicar |

**Como:**
- A pergunta é o assunto em uma frase curta, nunca a mensagem inteira do dono.
- A camada de cima vence (§7.6). L1 e L0 são evidência, não regra. Regra velha que contradiz a vigente → usar a vigente, anotar e propor a correção do registro.
- **Provar que consultou:** cada consulta fica anotada na etapa ou na ficha (pergunta, ids que voltaram, se aplicou). A entrega lista os `G-` e `D-` aplicados. O revisor confere a entrega contra essa lista.
- MCP indisponível → dizer na primeira resposta, anotar "memória indisponível" e ler `docs/gosto/` e `docs/decisoes/` pelo arquivo.

### 7.9 Escrita na hora

**Por quê:** o que fica só na conversa se perde quando ela compacta, cai ou dura dias sem PR. Dono, 2026-12-21: "se eu corrigir porque uma cor tá feia, analisa o contexto, vê a validade, trata os dados e sobe. Na hora [...] numa conversa isolada" e "sempre se perguntar em toda mensagem que eu mando, será que é válido mandar?".

**Em toda mensagem do dono**, antes de responder, o agente passa a fala pelo teste do §7.2. Vale para correção (até "essa cor tá feia"), decisão, ordem, entrega aprovada com o porquê e explicação de um problema com uma solução que serve para outros casos (gatilhos 1 a 4 e 8).

**Passou → sobe na hora, sem perguntar**, por um subagente isolado em segundo plano, que não trava a conversa (modelo pela complexidade, §1 regra 6):
1. Recebe a fala literal com a data, o contexto mínimo (tarefa, tela, o que o agente tinha feito) e onde gravar.
2. Busca na memória e nos registros e decide: igual (só liga a fala como evidência) · complementa · contradiz (o antigo vira `superado`) · novo.
3. Trata: tira dado pessoal e segredo; uma regra por registro; escreve com o modelo do §7.4, com o porquê tirado do contexto.
4. Grava o `G-` (gosto, nesta constituição) ou o `D-` (decisão, no projeto) com `status: vigente`, `aprovado_por: regra da escrita na hora` e o gatilho.
5. Abre o PR de docs, junta (PR só de docs) e reindexa a memória.
6. Devolve uma linha, que o agente repete ao dono: "Gravei G-031 'Cor só com propósito' (complementa G-008)".

- A correção também corrige o artefato na hora, e a skill pelo §4.
- Decisão do agente sem o sim do dono → sobe como `proposto`. Dúvida se passa no teste → `proposto`, e volta na fila do gatilho 6 ou 7.
- Várias falas na mesma mensagem → um subagente, um PR.
- O dono corrige depois, se quiser: "tira o G-031" vira `superado`.

