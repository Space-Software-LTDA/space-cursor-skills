# Gosto visual Space — constituição para Forge e Apply

> Guarda-corpo de **gosto** para as skills `design-system-forge` (confronto antes de entregar) e `design-system-apply` (confronto na Fase A + régua do Scan).  
> **Não** substitui [`design-system.md`](design-system.md) (metodologia/tokens Space B2B) nem o `.docs/DESIGN_SYSTEM.md` do produto.  
> Skills leem [README.md](README.md) primeiro.  
> **Escopo:** visual / UX. Código Front (AP-FE, FDD) **fora** — isso é `qa-space`.  
> **Também vale fora das skills:** todo trabalho de tela em qualquer projeto segue §0.1 (desenho antes do código), §3.5, §6.7–§6.9, §7.4–§7.5 e, em painel admin, §11.2.  
> **Estrutura:** §1–§10 = **parte geral** (vale para todo produto). §11 = **regras por tipo de produto** (cassino, admin…). §12 = anti-slop (geral).  
> **Registros do dono:** cada regra de gosto aprovada pelo dono, com o porquê e a fala, mora em [`gosto/`](gosto/README.md) como `G-###` ([metodo-agentes.md](metodo-agentes.md) §7). Este arquivo guarda os princípios e os checklists; revisor lê os dois.  
> **Marcas:** `[AS-IS]` = decisão travada pelo dono do gosto (reviews, glossário, Figma, decisões 2026-09-21/22). `[INFERIDO]` = consolidado de hubs/QA — alinhar com o humano se houver dúvida.  
> **Origem:** guia 33 (`uiux-miguel-pack`) + decisões 2026-09-21/22 + AI tells compatíveis ([Taste Skill](https://github.com/Leonxlnx/taste-skill) — método, não estética).

---

## 0. Como Forge e Apply usam isto

```text
1. Marca do produto (manual da marca / tokens)   ← sempre prevalece na cor e na fonte
2. DS do produto (.docs/DESIGN_SYSTEM.md)        ← P-…, Primary da MARCA
3. Este arquivo: parte geral (§1–§10, §12)       ← o que a Space gosta / odeia (preenche buracos)
4. Este arquivo: §11 do tipo do produto          ← só as seções do(s) tipo(s) do produto
5. design-system.md                              ← método, escalas, §18 (admin/tabelas)
6. Fonte visual (site, construtor, canvas)       ← hierarquia/campos — NÃO glow/ruído como lei
```

### Prioridade de verdade (travado 2026-09-21)

1. **Cor / tokens / fonte da MARCA do produto** (manual, repo, brief) — **sempre prevalece**.  
2. **Este gosto** — só o que a marca **ainda não** define.  
3. Space DS boilerplate — método nos buracos (radius, anti-glow, tabelas admin).  
4. Fonte visual (mock, construtor, telas antigas) — campos e fluxos; **nunca** Primary/glow do mock contra a marca.

### Tipo de produto

| Situação | O que aplicar |
|----------|---------------|
| Todo produto | Parte geral (§1–§10) + anti-slop (§12) |
| Tipo com seção em §11 (ex.: cassino, admin/B2B) | Geral + a seção do tipo |
| Produto com mais de um tipo (ex.: área do jogador + backoffice) | Geral + cada seção, por superfície |
| Tipo sem seção em §11 | Só a parte geral. As seções de outros tipos ficam **"não se aplica"**, com motivo, no relatório / EXTRACTION_NOTES |

Proibido puxar regra de um tipo para outro (ex.: energia de cassino em admin; tiles 3:4 em catálogo de loja).

### Job de cada skill

| Skill | Uso |
|-------|-----|
| **Forge** | Antes do STOP: confrontar o DS (documento + canvas) com geral + tipo. Fora do gosto → corrigir **ou** exceção nomeada com OK humano. |
| **Apply** | Fase A: confrontar de novo (o DS pode ter mudado) e alterar o DS. Fases B/C: régua do Scan e do Fix. |
| **Ambos** | **Review humano no workspace** (notas, prints, clip) = checklist ALTA — **não** ALIGNED / PASS enquanto bullet ALTA falhar. Conflito DS × review → mini-A, não PASS silencioso. |

### 0.1 Do desenho ao código `[AS-IS 2026-10-24]`

Vale para **todo** trabalho de tela (com ou sem skill), em qualquer projeto.

1. **Toda tela nova ou mudança de tela é desenhada primeiro no canvas** (Pencil por padrão). O dono aprova o desenho; só depois vai para o código.
2. **Enquanto a tela e as métricas estão sendo definidas, não se mexe em código**, nem no cálculo por trás: só docs (decisões, dicionário de métricas) e canvas. Iterar no canvas custa muito menos que no código.
3. **O código só começa quando o dono disser explicitamente que pode codar** ("aprovado, pode implementar"). Aprovar um desenho ou uma decisão de métrica **não** é ordem para codar.
4. **Antes de criar qualquer componente, consultar o DS do produto** (fundamentos e componentes no canvas) e usar instância do componente que já existe. Só criar o que não existe — e criar como componente do DS, com nome no padrão do DS, não como peça solta. Peças soltas achadas numa tela são trocadas pelas oficiais, e o dono recebe a lista do que foi trocado.
5. **Nunca apagar tela no canvas.** A versão antiga vai para um frame de **rascunho**, de topo, fora do frame das telas atuais. Nova versão = **cópia da anterior melhorada**, não refazer do zero.
6. **Não desenhar instância por instância** de um componente que já existe (confirmação, modal, menu ⋮, toast…): desenhar **um exemplo** e listar o conteúdo de cada caso (título, texto, botões, itens) numa **tabela no doc** da demanda. No código, cada padrão vira **um componente reutilizável** alimentado por essa tabela.
7. **Toda ação que abre popup tem o popup desenhado**, inclusive item de menu ⋮ (o destino de cada item).
8. **Pedido numa tela vale para o mesmo componente em todas as telas.** Aplicar sem esperar o dono repetir.
9. **Ponto de partida do código é o que o canvas exporta** (código e estilos do frame), não a aparência padrão do framework de UI. Os valores do DS vencem o padrão do framework nas telas novas.
10. **Tela só é entregue depois de conferida no navegador, lado a lado com o PNG do canvas** (mesma largura, mesma tela, logado com um usuário que vê todas as ações): posição de cada bloco, tamanho e peso da fonte, cantos, espaçamento, cor de botão, badge e switch. Revisão visual só pelo HTML ou pelo código não vale. Diferença aceita: só a cor da marca quando o canvas usa a de outro cliente. Larguras: §11.2 "Viewport de QA".
11. **Conferência visual é obrigatória e não se pula** (LEI, dono 2026-11-26: "quando você fizer um componente novo baseado no PENCIL você OBRIGATORIAMENTE [...] PRECISA comparar os dois VISUALMENTE SEMPRE!"). Vale para tela nova, **componente novo**, modal, menu, popup, e também para ajuste pequeno e para trabalho de subagente:
    - Para cada peça: exportar o PNG do node do canvas **e** tirar o print logado da mesma peça, aberta no estado real (modal aberto, menu aberto, lista do filtro aberta, hover quando houver), em 1440 e 1680 de largura.
    - **Abrir as duas imagens e comparar item a item:** fonte (família, tamanho, peso), cores de fundo e texto, cantos, espaçamento, ícones (posição e presença), botões (variante do DS), sobreposição (menu por cima de tudo, modal centralizado) e textos iguais aos do canvas.
    - Comparar também com uma **tela irmã que já está aprovada** (ex.: a tabela nova ao lado da tabela de Usuários): fonte e tamanhos não podem divergir.
    - Peça do framework que ficou com o visual padrão (botão cinza solto, lista de select com "comece a digitar", ícone solto no topo de modal) é FAIL, mesmo que funcione.
    - A entrega ao dono **leva os pares de imagem** (canvas × print) ou a lista do que ainda difere. Sem os pares, não está entregue; suíte verde não substitui.
    - Caso que originou: telas de saque entregues com suíte verde e sem comparar, com modais, filtros, botões e tabela fora do canvas ("Da uma olhada como tá a tela de níveis! VERGONHOSA!").

---

## 1. Propósito

Evitar que o agente improvise “deixe bonito”, “mais premium” ou “neon”. Anti-exemplo genérico: **tudo com cara de IA** (anti-padrões novos = review humano).

### Como DEVE usar

1. Ler **a parte geral inteira** + a(s) seção(ões) do tipo em §11 antes de normalizar DS ou refatorar UI.  
2. Respeitar a prioridade de verdade §0.  
3. Hex e fonte vêm do **produto** (manual da marca), não deste guia.  
4. Entregar checklist §10 (+ checklist do tipo) com **PASS/FAIL** explícito.  
5. Lacunas → registrar como aberto, não inventar.

### O que NÃO fazer

- Resumir em 3 bullets vagos.  
- Home light marketing tipo Stripe como shell de produto dark; glass/glow multi; pill em CTA de form.  
- Linear como template de layout (Linear = **polish**).  
- Trocar a família de ícones / fonte da marca por gosto pessoal (Taste Skill desencoraja Inter/Lucide — **Space aceita** Inter + Lucide como padrão quando a marca não define).  
- Forçar “borda comida 2px” em todo botão (ver G7).

---

## 2. Princípios gerais

Cada princípio: **regra / por quê / exemplo bom / anti-exemplo**.

### G1 — Tema principal com superfícies neutras; marca só em ação e acentos
- **Regra `[AS-IS]`:** Superfícies **neutras** (no dark: navy/charcoal/near-black; no claro: cinzas frios). Cor de marca **somente** em CTA primário, item ativo, anel de foco, acento pontual. **Nunca** carpete full-bleed da marca no background. Dark é o padrão da casa quando a marca não decide o tema principal.
- **Por quê:** Selective Attention — se tudo é marca, nada é ação. O olho não sabe onde clicar.
- **Bom:** Background escuro neutro · card um pouco mais claro · botão principal preenchido com a cor da marca.
- **Anti:** Página inteira na cor da marca como fundo; hero com wash da marca cobrindo 60% da dobra.

### G2 — Uma guia visual por viewport + Primary na ação real
- **Regra `[AS-IS]` (atualizado 2026-09-21):** Em cada viewport, **um** caminho visual dominante. Máximo **1** urgência e **1** Primary forte no chrome da dobra — e esse Primary está na **ação principal real** do estado atual (deslogado, logado, sem saldo…).
- **Por quê:** Von Restorff + Goal-Gradient — o olho deve achar a conversão.
- **Bom:** Deslogado: a ação principal (ex.: criar conta) é Primary sólido. Logado: a ação principal do produto é o Primary.
- **Anti:** Dois Primaries competindo no mesmo papel (header sólido + FAB sólido); ação principal só em outline “por conceito” quando é ela que converte; várias faixas globais gritando ao mesmo tempo.

### G3 — Hero estático > motion theater
- **Regra `[AS-IS]`:** Hero pode ter carrossel **discreto**, mas **não** overload de parallax, partículas, glow pulse, texto ilegível em degradê, chips HTML soltos sobre arte.
- **Por quê:** Peak-End: o pico deve ser **legível e confiante**, não um show de IA.
- **Bom:** Banner com arte forte, tipografia legível, CTA claro; troca de slide sem teatro.
- **Anti:** Hero quebrado; texto branco em degradê fraco; chip “Em alta” HTML por cima da foto; pulse.

### G4 — CTAs em par alinhados (idle + hover)
- **Regra `[AS-IS]`:** Pares como **Entrar / Criar conta** (outline + primary) têm **mesma altura, mesmo radius, alinhamento baseline**, e hover que **não desalinha**.
- **Por quê:** Similarity + polish Linear. Desalinhamento idle/hover é agonia citada explicitamente.
- **Bom:** Entrar `outline` h-10 radius-8 · Criar conta `primary` h-10 radius-8 · hover só troca cor/brilho, caixa estável.
- **Anti:** Um pill e outro retângulo; um h-9 e outro h-12; hover com scale diferente que “pula” o par.

### G5 — Radius médio ~8; encaixado; NÃO pill/IA
- **Regra `[AS-IS]`:** Padrão Space de cantos: **controle 8px, card 12px, modal 16px** (`design-system.md` §5; o DS do produto pode definir outra escala, registrada como exceção nas regras do projeto). Nested/encaixado (camadas de superfície + borda). **Proibido** look pill em CTA de form.
- **Por quê:** Similarity familiar sem “brinquedo/IA”. Pill = assinatura de genérico de IA.
- **Bom:** Button/input `8px`; card `12px`; modal desktop `16px`; sheet mobile top `16px`.
- **Anti:** `rounded-full` em CTA; `rounded-3xl` em tudo; cards com glow em vez de encaixe.

### G6 — Encaixe > glow
- **Regra `[AS-IS]`:** Hierarquia por **delta de superfície (~4–6%) + borda 1px**, não por sombra multi-layer, neon ou glow.
- **Por quê:** Aesthetic-Usability por clareza; Space §7/§18.
- **Bom:** Card um degrau mais claro que o fundo + borda branca ~8%.
- **Anti:** `box-shadow` colorido, pulse, glass blur decorativo no chrome.

### G7 — Seleção e bordas (contexto > dogma)
- **Regra `[AS-IS]` (atualizado 2026-09-21):** Seleção/ativo **consistente no produto**. “Borda comida” (§8.3) é válida quando o sistema quer essa linguagem — **não** é lei universal de 2px.
- **Botões:** em geral **borda fina elegante** **ou** **subtons**. Contexto e tom do produto mandam.
- **Por quê:** Similarity de seleção = produto sério; over-spec de borda vira dogma.
- **Bom:** Um padrão de seleção escolhido e repetido (chips, tabs, sidebar, cards selecionáveis).
- **Anti:** Misturar ring + fill marca + glow como “seleção”; carpete Primary no card; glow externo como seleção.

### G8 — Referências de qualidade ≠ referências de layout
- **Regra `[AS-IS]`:**
  - **Linear:** espelhar **nível de polish** (alinhamento, idle/hover, densidade limpa, tipografia).
  - **Stripe:** botões/controles como referência de craft; **home light marketing Stripe NÃO** é shell de produto dark.
  - Referência de **segmento** (concorrente do mesmo mercado): respeitar densidade e linguagem do segmento, **sem** copiar cor/fundo. Ver §11 do tipo.
- **Por quê:** separar “qualidade” de “layout de produto”.
- **Anti:** Landing branca Stripe como shell; dashboard frio onde o segmento pede energia; copiar fundo de concorrente.

---

## 3. Cor e superfície

### 3.1 Metodologia (sempre)
1. **Primary** vem da marca do produto (manual / repo). Não misturar com Primary de outro produto.
2. Família **Surface** neutra no tema principal.
3. Feedback (success/destructive/warning) **nunca** vira carpete de marca.

### 3.2 Escala obrigatória
```
Background → Surface → Card → Elevated/Surface-2 → Modal
```
Contraste adjacente perceptível (~4–6%). Preferir tom a sombra.

### 3.3 Aninhamento / encaixe `[INFERIDO]`
Dentro de card/modal: fills internos usam **surface-2 + border**, nunca `background` (some o delta) nem `card` sobre `card` sem outline.

### 3.4 Proibido
- Carpete de marca (cor da marca como fundo full-surface).
- 4+ acentos competindo.
- Branco puro `#FFFFFF` em quase todo texto no dark.
- Gradiente decorativo em chrome (ok só em **arte** promocional).

### 3.5 Produto multi-cliente (white-label): tudo deriva da Primary `[AS-IS 2026-10-24]`
- Quando cada cliente (casa, loja, marca) configura a **própria cor primária**, trocar a Primary muda **absolutamente tudo** o que é da marca. A cor do manual é só a de um cliente.
- Tudo o que é marca usa a Primary e as derivadas (`primary`, `primary-hover`, `primary-fg`, `primary-soft`, `focus`) — no canvas como variável, no código como token/variável CSS. Nunca hex digitado.
- **Cor fixa só para significado:** sucesso, aviso, erro/destrutivo e "ao vivo". Fundos e textos neutros vêm das variáveis de superfície e texto.
- Estado (recusa em andamento, alerta de painel) usa **superfície neutra** + borda; vermelho só no botão destrutivo e em ícone/badge pequeno de status — nunca fundo ou borda vermelha de painel inteiro.
- **Conferir no canvas trocando o tema de marca** (cliente A ↔ cliente B): nada que é da marca pode continuar na cor do primeiro.
- Antes de desenhar para um cliente, conferir a Primary configurada dele e a variável do arquivo.

---

## 4. Tipografia e hierarquia

### 4.1 Família
- UI: a fonte da **marca**; se a marca não define, **Inter** (Space DS). `[AS-IS Space DS]`
- Logo/wordmark: nunca como fonte de UI.
- Máx **3 pesos** por tela (ex.: 400 / 600 / 700). Proibido `font-black` / extrabold.

### 4.2 Hierarquia em cards de conteúdo `[AS-IS]` (dor = título fraco)
O nome do item principal (produto, anúncio, jogo…) é **mais pesado/maior** que a meta (quem vende, fornecedor, categoria). Meta em legenda muted.

### 4.3 Login social `[AS-IS]` (dor = tipo inconsistente)
Botão Google/Apple: tipografia alinhada ao sistema (mesma família e tamanhos do form), **não** misturar fonte solta com pesos estranhos. Ícone oficial ok; o **tipo** deve parecer do produto.

### 4.4 Anti
- Título do item com mesmo peso/cor da meta.
- Display 32px no chrome de lista.
- Tamanho ad-hoc fora da escala (ex.: 9px).
- Uppercase em labels de form.

---

## 5. Layout e viewport

### 5.1 Hero
- Estático prioritário; legibilidade do texto **sem** depender de degradê fraco.
- Sem chip HTML solto sobre foto promocional.

### 5.2 Navegação lateral `[AS-IS]`
- Desktop: sidebar (quando o produto tiver) com item ativo = acento da marca.
- Mobile: vira drawer/sheet — **mesmo modelo mental**, não inventar navegação nova.
- Evitar **duplicar** o mesmo conteúdo em sidebar + barra de categorias na mesma dobra.

### 5.3 Densidades
| Contexto | Densidade |
|----------|-----------|
| Listas / catálogo / grade de itens | Alta ou média, conforme o segmento (§11) |
| Auth | Média-baixa (foco no form) |
| Pagamento / compra | Média (valores rápidos, 1 destaque) |
| Marketing light tipo Stripe | **Proibido** como shell de produto dark |

---

## 6. Componentes (geral)

### 6.1 CTAs pares
- Mesma altura (~40px / h-10), mesmo radius.
- Idle e hover **alinhados** (sem jump de caixa).
- 1 Primary por seção; outline = secondary.
- Mobile: **não** oversize. Touch mínimo 44×44, mas visual **compacto** — Fitts ≠ botão monstro.

### 6.2 Auth overlay `[AS-IS]`
| Viewport | Spec |
|----------|------|
| Desktop | Dialog; split arte/form quando md+; **zero poço** (coluna vazia) |
| Mobile | **Sheet** (não dialog desktop encolhido); fluxo “padrão celular”; CTA sticky |
| Overlay | Escurecimento polido (ex.: preto ~65% + blur leve) — **não** fade pobre / flash |
| Alternância | Entrar \| Criar conta alinhados |
| Social | Consistente com o form (§4.3) |

### 6.3 Rodapé `[AS-IS]` (dor = sem estrutura)
- Colunas/links claros (ajuda, termos, privacidade, avisos legais do segmento).
- Não é um amontoado de texto solto nem só logo.

### 6.4 Logos de terceiros `[AS-IS]` (dor = sem logo)
- Parceiros, lojas, fornecedores, meios de pagamento: **com logo** (`object-contain`, altura consistente).
- Nunca só nome em texto quebrado / placeholder genérico.

### 6.5 Chrome / bordas `[AS-IS]` (dor = borda errada)
- Header/sidebar/footer: borda 1px token do produto.
- Não misturar borda “clara demais”, “sumida”, ou glow no lugar de borda.
- Nested: ver §3.3.

### 6.6 Ícone e selo na linha do título `[AS-IS 2026-09-28]` (dor = linha desperdiçada)
- Ícone de card, pilar, feature ou item: **na mesma linha do título**, à esquerda, centralizado na altura do texto (gap ~8–12).
- **Proibido** ícone sozinho numa linha acima do título — é uma linha inteira gasta com um ícone.
- Mesma regra para selo/badge/status (“Oficial”, “Novo”, “Pendente”): na linha do título (à direita, `space_between`) — nunca uma linha só dele acima ou abaixo do título.
- Vale para telas, componentes **e pranchas do canvas** (inclusive o manual da marca).
- Exceção só com nome no DS (ex.: estado vazio com ilustração grande centralizada — o ícone **é** o conteúdo).

### 6.7 Botão pelo significado `[AS-IS 2026-10-24]`
A variante do botão segue o propósito da ação (variantes do componente Botão do DS do produto). Nunca trocar todos os botões de uma tela para a mesma variante.

| Ação | Variante |
|------|----------|
| Ação principal da seção (criar na lista, salvar) | **Primário** — um por seção |
| Ação de seção (Adicionar…, Ligar…, Enviar…) e ação principal de linha que navega ou escolhe | **Contorno** (borda na Primary) |
| Ação positiva (Aceitar, Aprovar, Reativar) | **Sucesso suave** |
| Apagar / tirar / recusar | **Contorno destrutivo** (ou Destrutivo na confirmação) |
| Secundária (Cancelar, Reordenar) | **Contorno neutro** |
| Ação que não queremos destacar | **Fantasma** |

Contorno neutro em ação principal fica "morto".

### 6.8 Badge, chip, toast, alerta
- **Badge** = status fixo, sempre **ícone + texto** (nunca só cor).
- **Chip** = selecionável (filtro, opção).
- **Toast** = temporário; **alerta** = fica na tela; informação é neutra (sem cor de marca).

### 6.9 Datas em lista de transação `[AS-IS 2026-10-24]`
- Lista de transação (depósito, saque, pedido, pagamento) mostra **quando foi criada** e **quando fechou o status**, em colunas com o nome do evento: **Criado em**, **Pago em**, **Aprovado em**, **Rejeitado em**, **Cancelado em** (vazio enquanto não aconteceu).
- Nunca mostrar a "data de atualização" genérica do registro (`updatedAt`) como se fosse um desses eventos: ela muda a cada alteração e esconde quando o fato aconteceu.
- A data aparece no fuso de quem vê; no banco é UTC ([banco.md](banco.md) BD-02).

---

## 7. Motion e feedback

### 7.1 Permitido
| Motion | Spec |
|--------|------|
| Hover UI | 150–200ms ease |
| Overlay open/close | ≤ 220ms |
| Hover card | translate leve + scale de imagem ≤ 1.05 · ≤300ms |
| Faixa rolante (se o tipo permitir) | Lenta; `prefers-reduced-motion` → estática |

### 7.2 Proibido `[AS-IS]` + Space DS
- Motion-overload / teatro sem guia visual.
- Glow pulse, flash a cada clique, bounce exagerado, confetti.
- Animações >400ms em chrome de produtividade/conversão.
- Hero com efeitos que destroem legibilidade.

### 7.3 Feedback
- Success/destructive só semânticos.
- Toasts curtos; empty/loading/error tratados (skeleton no formato do conteúdo).
- Sucesso seco (check + valor) — sem confetti.

### 7.4 Skeleton na hora do clique `[AS-IS 2026-10-24]`
- Vale para todo front (site, painéis, app).
- **No momento do clique**, a área que vai mudar mostra o **skeleton**, sem esperar a resposta do servidor: navegação, troca de aba, filtro, busca, paginação, ordem e abertura de popup. Se esperar a resposta, parece atraso e a pessoa acha que o clique não pegou.
- **Sem atraso no indicador:** nada de "mostrar o carregando só depois de 200 ms" (nem o "loading com atraso" que o framework oferece). Popup abre na hora com o esqueleto do conteúdo e se completa quando os dados chegam.
- **Um componente de skeleton por front**, usado em todas as telas (não tela por tela).

### 7.5 Lista lembra o estado `[AS-IS 2026-10-24]`
- Vale para **todas** as listas, em todo front. Ao entrar num item e voltar, a lista volta **como estava**: ordenação, filtros, chips, aba e página.
- **Dois tipos de estado:**
  - **Preferência permanente, por pessoa, guardada no servidor:** ordem, colunas (visíveis e ordem delas) e linhas por página. Cada pessoa tem a sua ("eu sempre prefiro ver por data de cadastro; outras pessoas têm outras necessidades, até as colunas").
  - **Filtros, chips, aba e página valem só para o momento:** ficam na **URL** da lista (voltar pelo navegador restaura; uma aba nova ou outro dia abre a lista limpa). Nada de guardar filtro na sessão: a sessão fazia uma aba nova, em outro momento, abrir já filtrada.
- **A busca nunca é guardada:** a caixa de busca abre sempre vazia (nem sessão, nem URL, nem preferência). Motivo: buscar o e-mail de uma pessoa e, em outra aba e outro momento, a lista vir filtrada por esse e-mail.
- Um padrão só por front, aplicado em toda lista. A implementação (qual mecanismo do framework) fica nas regras do projeto.

---

## 8. Radius, borda, seleção

### 8.1 Escala padrão (quando a marca não define) `[AS-IS]` + DS
| Token | px | Uso |
|-------|-----|-----|
| sm | 4 | ribbon/chip |
| md controles | **8** | button, input, card, valor rápido |
| lg | 12 | modal desktop / card elevado |
| xl | 16 | sheet mobile top / mídia de hero |
| pill 9999 | **só** badge de status / switch — **nunca** CTA de form |

### 8.2 Borda
- Default: `1px solid` border token (~8–10% branco no dark).
- Focus: ring Primary suave + borda Primary.
- Chrome errado = FAIL.

### 8.3 Borda comida (seleção) — conceito `[AS-IS]` · implementação `[INFERIDO]`
**Definição operacional para agentes:**
1. Default: borda neutra 1px.
2. Selected/active: borda **Primary** mais presente (tipicamente 2px **ou** 1px Primary substituindo a neutra), “comendo” o contorno — peça **encaixada/selecionada**, não halo.
3. Mesmo padrão em: chip, valor rápido, aba segmentada, card selecionável, item ativo da sidebar (sidebar pode somar fill Primary ~10–14% + texto Primary — **sem** glow).
4. Proibido: glow externo colorido como seleção; fill da marca em 100% de card grande (vira carpete).

---

## 9. Referências gerais (o que copiar e o que NÃO)

| Referência | COPIAR | NÃO COPIAR |
|------------|--------|------------|
| **Linear** | Polish, alinhamento idle/hover, densidade limpa, tipografia | Layout de issue tracker como home de produto de consumo |
| **Stripe** | Craft de botões/controles, clareza de form | Home light/branca como shell de produto dark |

Monocromia útil: 1 acento + dark — válida para produtos monocromáticos. Referências de segmento ficam em §11.

---

## 10. Checklist geral (PASS / FAIL explícito)

Usar em toda entrega visual (canvas, construtor ou código). Marcar **PASS** ou **FAIL**. Qualquer FAIL bloqueia “ALIGNED”. Somar o checklist do tipo em §11.

### Cor e superfície
- [ ] **PASS/FAIL** — Superfícies neutras no tema principal; **sem** carpete de marca.
- [ ] **PASS/FAIL** — Primary/acento **só** em CTA/ativo/ring (hex do produto).
- [ ] **PASS/FAIL** — Escala Background→Card perceptível; nested com surface-2 + border.
- [ ] **PASS/FAIL** — Sem glow/neon/glass decorativo no chrome.

### Tipografia
- [ ] **PASS/FAIL** — Título do item com hierarquia forte vs meta.
- [ ] **PASS/FAIL** — ≤3 pesos; sem black/extrabold; fonte da marca (ou Inter).
- [ ] **PASS/FAIL** — Login social com tipo consistente com o form.

### Layout / viewport
- [ ] **PASS/FAIL** — **Uma** guia visual por viewport (1 Primary forte no chrome da dobra, na ação real).
- [ ] **PASS/FAIL** — Hero estático/legível; sem motion theater / layout quebrado.
- [ ] **PASS/FAIL** — Navegação desktop e mobile com o mesmo modelo mental.

### Componentes
- [ ] **PASS/FAIL** — Par de CTAs alinhado idle **e** hover (mesma altura/radius).
- [ ] **PASS/FAIL** — CTA mobile compacto (não oversize), touch ≥44.
- [ ] **PASS/FAIL** — Auth: overlay polido; desktop sem poço; mobile em sheet.
- [ ] **PASS/FAIL** — Logos de terceiros **com logo**.
- [ ] **PASS/FAIL** — Rodapé estruturado.
- [ ] **PASS/FAIL** — Chrome com borda token correta.
- [ ] **PASS/FAIL** — Ícone e selo na linha do título; nenhum ícone/selo sozinho numa linha (§6.6).

### Radius / seleção / motion
- [ ] **PASS/FAIL** — Controles ~8 (ou escala da marca); pill só status; sem look IA.
- [ ] **PASS/FAIL** — Seleção **consistente** em chips/tabs/cards/sidebar.
- [ ] **PASS/FAIL** — Encaixe > glow.
- [ ] **PASS/FAIL** — Motion ≤220ms em overlays; sem pulse glow; `prefers-reduced-motion` respeitado.

### Referências (sanity)
- [ ] **PASS/FAIL** — Não parece Stripe home light (se o produto é dark).
- [ ] **PASS/FAIL** — Polish no nível Linear (alinhamentos, estados).

---

## 11. Regras por tipo de produto

Cada seção soma à parte geral. Tipo que não se aplica ao produto = **“não se aplica”** com motivo (ex.: “produto de comparação de preços — sem jogos nem apostas”).

### 11.1 Cassino / apostas (área do jogador, home de apostas, marketing de bet)

#### 11.1.1 Princípios do tipo `[AS-IS]`
- **Cadastro deslogado = Primary sólido** da marca (header e/ou FAB). **Proibido** deixar Cadastro só outline “por conceito”. Logado: Primary tipicamente Depositar / jogar conforme o DS do produto. (Aplicação de G2.)
- **Densidade de cassino nos cards:** cards de jogo **compactos/densos**; o nome do jogo se lê pela **hierarquia tipográfica + arte**, não por moldura arejada tipo SaaS. Por quê: Jakob (cassino BR) + Common Region. Bom: tile ~3:4 `[INFERIDO]`, nome 11–14 semibold, provedor em legenda muted, gap 8–12. Anti: card com padding generoso, título fraco, muralha de jogos sem ritmo de linhas.
- **Auth mobile = ouro; cadastro “padrão celular”:** campos mentais de celular (celular, CPF, e-mail, senha), card de oferta **compacto**, sem banner 16:6 / poço vazio. Bom: sheet `h-auto` / máx. 92vh, CTA sticky. Anti: poço 92vh vazio; CTA oversize.
- **Referência de segmento:** Betão (`https://betao.bet.br/`) — seleção, densidade, linguagem cassino BR. **Não** copiar fundo verde full.

#### 11.1.2 Cor (marcas da casa) `[AS-IS]`
| Marca | Direção |
|-------|---------|
| SpaceBET / BetSpace | Surface navy / indigo / charcoal · acento **purple / magenta** em CTA, sidebar ativo, chevrons · texto off-white + lavanda-cinza muted · status verde ok, âmbar pendente |

Hub aesthetic (só referência de estrutura) `[INFERIDO]`:

| Token | Hex |
|-------|-----|
| background | `#0C1015` |
| surface / sidebar | `#111419` |
| card | `#15181F` |
| surface-2 (inputs / nested) | `#171B21` |
| surface-3 hover | `#20242C` |
| border | `#FFFFFF14` (~8%) |
| primary (hub gold) | `#F2BC00` — **não forçar em SpaceBET purple** |
| success | `#3FC168` |
| destructive/live | `#EE343B` |

Proibido: carpete verde Betão, lime SAGA, laranja B1 full-surface.

#### 11.1.3 Tipografia do tipo `[AS-IS]`
| Elemento | Direção |
|----------|---------|
| Nome do jogo | Mais pesado/maior que meta (ex. 11–14 / 600–700) — **deve carregar** |
| Provedor | Legenda 10–12 muted |
| Ribbon | 10px / 700 / uppercase — único uppercase sistemático `[INFERIDO]` |
| Dinheiro R$ | tabular-nums + success |

#### 11.1.4 Home de apostas — ordem mental `[INFERIDO]` + gosto
```
[Banner urgência opcional — máx 1]
[Header — Primary = Cadastrar]
[Prova social GLOBAL — UMA superfície (ticker OU painel) — ou ausente]
[Hero — estático / carrossel discreto]
[Barra de categorias + Sidebar conforme breakpoint]
[Jackpot — pode incluir strip CONTEXTUAL de últimos ganhadores (nested)]
[Linhas de jogos densas]
[Painel Maiores ganhos — se for a prova social GLOBAL escolhida]
[Provedores / confiança COM logos]
[Rodapé estruturado — jogo responsável + +18]
[Mobile: BottomNav; sem segundo Primary competindo]
```

> **Global** = faixa/painel full-bleed ou seção própria sob o chrome.  
> **Contextual** = lista dentro do card de um componente (jackpot etc.). Não contar contextual como “segunda prova social global”.

Densidades: home de jogos alta (tiles densos, gaps 8–12); depósito média (valores rápidos, 1 Popular).

#### 11.1.5 Prova social — global × contextual `[AS-IS]` (atualizado 2026-09-21)

**Prova social GLOBAL** (chrome / faixa sob header / seção própria):

- Máximo **1** superfície contínua por viewport: ticker **ou** painel “maiores ganhos” (ou equivalente).
- **Anti:** ticker no chrome **e** painel de ranking na mesma Home competindo como duas faixas globais.
- Se o Apply removeu o ticker global para sanar FAIL de duplicata → **não** remountar o mesmo ticker no chrome sem mini-A + OK.

**Prova social CONTEXTUAL** (dentro de um componente nomeado):

- Lista de “últimos ganhadores” **dentro** do card Jackpot (ou equivalente) = **encaixe do componente**, não segunda superfície global.
- Pode coexistir com painel “Maiores ganhos” **se** o DS do produto nomear um `P-…` contextual e **não** houver ticker full-bleed sob o Header.
- Relocar dados do antigo ticker **para dentro** do card pedido pelo humano = caminho certo; remountar o componente global = caminho errado.

**IDs sugeridos no DS do produto** (quando o domínio tiver esses papéis):

| Papel | ID sugerido |
|-------|-------------|
| Ranking / maiores ganhos (**global**) | `P-WINS` |
| Ticker full-bleed (**global**, só se for a única) | `P-TICKER` |
| Card jackpot | `P-JACKPOT` |
| Lista nested no jackpot (**contextual**) | `P-JACKPOT-WINNERS` |

**Jackpot / painel:** valor + (opcional) lista nested legível **sem** glow; polish > teatro; mobile sem muro ilegível. Maiores ganhos: thumbs 3:4, rank consistente.

**Apply — situações:**

| Situação | Ação |
|----------|------|
| Ticker **global** + painel “maiores ganhos” na mesma Home | P1 / FAIL gosto — sanar (escolher **uma** superfície global) |
| Remover ticker global no Fix para ALIGNED | OK |
| Remountar ticker full-bleed sob Header sem mini-A | **Proibido** |
| Humano pede lista de ganhadores **dentro** de card (ex. jackpot) | Mini-A: nomear contextual no DS (`P-JACKPOT-WINNERS`) → OK → Fix nested; **não** remountar ticker no chrome |
| Strip nested no jackpot + painel Maiores ganhos | **PASS** se não houver ticker global e o DS nomeou o nested |

#### 11.1.6 Componentes do tipo `[AS-IS]`
- **Game cards:** compactos; aspect **3:4** `[INFERIDO]`; radius do card (**12**, ou o do DS do produto); borda neutra; hover desktop = overlay escuro + CTA **Jogar** Primary radius 8 (**não pill**); mobile = tile **inteiro tocável**; badges máx. 2 (ribbon + Hot) top-left; contadores jogadores + R$ success.
- **Auth:** desktop com arte **full-bleed** + card overlay na base; mobile login form-first + confiança PIX / +18; overlay `black/65` + blur leve.
- **Rodapé:** **Jogo responsável** + **+18** visíveis.
- **Provedores:** rail com logo (`object-contain`, ex. h-5).
- **Depósito** `[INFERIDO hub]`: valores rápidos; **1** chip Popular (default justo, não o máximo); rollover legível antes do PIX; sucesso seco.
- **Motion:** marquee de ganhadores lento; `prefers-reduced-motion` → estático.
- **Radius:** glossário SpaceBET fala 8–12. Em dúvida no player: **8 em controles e tiles**; 12 em contêineres maiores.
- **Sidebar:** item ativo = purple SpaceBET (ou acento da marca do tenant).

#### 11.1.7 Referências do segmento
| Referência | COPIAR | NÃO COPIAR |
|------------|--------|------------|
| **Betão** | Densidade cassino BR, seleção “borda comida”, linguagem de segmento | Fundo verde-brand full |
| **aesthetic-play-hub** | Estrutura Home, GameCard, Auth sheet, Jackpot, Winners, anti-glow | Primary gold se o produto for purple; badge de host do construtor |
| **BetSpace Figma** | Navy + purple CTA, cards densos, radius médio | — |
| **B1 Bet** | — | Hero oversized, teatro, carpete laranja |
| **IA SAGA** | Densidade dark ok | Lime/neon carpet, pills de status em excesso |
| **Cardapius** | — | Light/orange workspace como baseline de bet |
| **Linear** (no bet) | Polish | Monocromia fria demais se matar energia de cassino |

Monocromia (SpaceBatch, dangpt, SHER AI): válida para produtos monocromáticos; SpaceBET player usa purple como acento core.

#### 11.1.8 Checklist do tipo (PASS / FAIL)
- [ ] **PASS/FAIL** — Nome do jogo com hierarquia forte vs provedor.
- [ ] **PASS/FAIL** — Deslogado: Cadastro = **Primary sólido** da marca.
- [ ] **PASS/FAIL** — Prova social **GLOBAL**: ticker **ou** painel (não os dois). Strip nested nomeado no DS não conta como duplicata.
- [ ] **PASS/FAIL** — Sidebar no desktop; mobile = drawer/sheet coerente.
- [ ] **PASS/FAIL** — Jackpot / maiores ganhos legíveis, sem muro ilegível; lista contextual sem glow/teatro.
- [ ] **PASS/FAIL** — Game cards densos; radius do card (12 ou o do DS do produto); CTA Jogar não-pill; mobile tocável.
- [ ] **PASS/FAIL** — Auth mobile padrão celular; cadastro sem banner 16:6.
- [ ] **PASS/FAIL** — Provedores **com logo**.
- [ ] **PASS/FAIL** — Rodapé com jogo responsável + +18.
- [ ] **PASS/FAIL** — Seleção “borda comida” consistente em chips/tabs/cards/sidebar.
- [ ] **PASS/FAIL** — Não parece Betão green carpet.

#### 11.1.9 Mapa rápido GOSTA / DÓI `[AS-IS]`
**GOSTA:** dark + 1 acento (quando bem feito) · cards de jogo compactos · sidebar desktop **e** mobile coerente · auth overlays bem resolvidos · cadastro mobile “padrão celular” · maiores ganhos · jackpot mobile claro.

**DÓI:** hero quebrado · motion-overload · título de jogo fraco · CTA Entrar/Cadastrar desalinhado · overlay fade pobre · Google com tipografia inconsistente · chrome com borda errada · CTA mobile oversize · provedores sem logo · rodapé sem estrutura · fundo de marca full; light Stripe home; texto de hero ilegível com degradê.

#### 11.1.10 Lacunas do tipo (não inventar resposta)
1. URL explícita de anti-exemplo canônico além de B1/SAGA/Stripe home.
2. Áudios de review → regras finas de home bet / jogos / auth não transcritas.
3. Figma BetSpace com tokens nomeados (historicamente 403).
4. Medida pixel-perfect da “borda comida” (1 vs 2px, inset vs replace) — **INFERIDA** até validação com print anotado.
5. Primary hex oficial SpaceBET player em produção vs purple Figma vs gold hub — por white-label / tenant.
6. Aprovação para promover aesthetic-play-hub DS 0.1.0-draft.
7. Figma SpaceBatch faltante no inventário B1.
8. Depósito mobile sheet — validar em white-label SpaceBET real.
9. ~~BottomNav vs header Primary~~ — **RESOLVIDO 2026-09-21:** deslogado → Cadastro = Primary.
10. Monocromia dangpt/SHER — quando aplicar vs purple BetSpace em produtos irmãos.

### 11.2 Admin / B2B / dashboard `[AS-IS 2026-09-22]`

> Genérico (ex.: gateway admin, backoffice, fintech). Hex de marca = **produto**. Esta seção nomeia **forma**.  
> IDs `GP-…` / `AP-…` são gosto transversal; o DS do produto mapeia para `P-…`.  
> **Proibido** puxar energia de cassino / tiles 3:4 / linguagem de jackpot para admin.

#### Viewport de QA

- Desktop admin default: **~1300×800** (notebook), **mais** mobile. 1440 sozinho **esconde** crush de KPI/tabela (`GP-QA-NOTEBOOK`).
- **Entrega de tela de admin (desde 2026-10-24): validar em 3 larguras — 1280, 1536 e 1920 px CSS** (`GP-QA-3-WIDTHS`). A de 1536 é um monitor de 1920 com o sistema em 125%, configuração comum do dono. Nenhuma tabela passa da largura do card em nenhuma delas. Validar só em 1440 deixou passar tabela vazando para fora do card (caso real 2026-10-21).

#### Padrões bons (`GP-…`)

| ID | Regra |
|----|--------|
| GP-AUTH-CARD | Auth: card denso, inputs h-10 radius ~8, nested surface, sem orbe/glow |
| GP-CTA-PAIR | Primary + outline mesma altura/radius; um Primary por seção |
| GP-FILTER-COLLAPSE | Filtros em card colapsável ok; header = título+chevron, **sem** faixa morta |
| GP-PAGE-PERIOD-IN-HEADER | Período/contexto no **header**, não em faixa que come 10–20% da dobra |
| GP-BADGE-ONE-SHAPE | **Um** radius/anatomia para status, delta e “conta ativa” |
| GP-TABLE-CANON | Texto L · número/R$ R · status L · ações R; ID **não** Primary; `⋯` se muitas colunas; **Total** em lista financeira; paginação **no** card |
| GP-FORM-LABEL-14 | Label ≥14/500, legível |
| GP-FORM-DENSE-ROW | Em grid form 2+ cols: **toda célula da row preenchida** ou o campo **span full**; CTAs Primary+outline **agrupados** (`gap` 8–12), nunca espalhados nas bordas; meta (ID, badge) **topo-alinhada** ou **empilhada** sob o valor — nunca `items-end` criando poço em cima |
| GP-SHEET-448 | Drawer create/edit ~448px |
| GP-PAGINATION-NESTED | Contador + per page + nav dentro do bloco da tabela |
| GP-GRAPH-OK | Chart com Primary + no máx. um acento de série (não no chrome) |

#### Estrutura de tela de admin (`GP-…`) `[AS-IS 2026-10-24]`

> Correções do dono num painel administrativo real (outubro de 2026), rodadas 1 a 10 de revisão no canvas. Valem para toda tela nova ou redesenhada de painel admin/B2B.

| ID | Regra |
|----|--------|
| GP-SAVE-TOP | **Salvar e Cancelar no topo**, à direita do título da página, **ou numa barra fixa (flutuante) no rodapé** que acompanha a rolagem. Nunca soltos no meio nem no fim da página (atualizado 2026-12-16) |
| GP-SWITCH-STATUS | **Switch é só liga/desliga; o status continua visível.** Na lista: switch rápido por linha **e** coluna Status com o estado e os erros (badge ícone + texto: revisar, sem imagem, fora do ar, OK…). Na edição: switch de ativo no cabeçalho do card principal. Aviso não vai ao lado do nome: vai na coluna Status |
| GP-REORDER-MODE | **Ordenar só em modo de ordem:** botão "Reordenar" → aparecem as alças → "Concluir" ou "Cancelar". Fora desse modo, sem alça. O **Cancelar é obrigatório e desfaz** (foto da ordem ao entrar, restaurada no Cancelar), mesmo que a biblioteca grave cada arrasto. Limitação da biblioteca não é motivo para tirar o Cancelar |
| GP-ROW-ACTIONS | Ações da linha: switch (quando houver liga/desliga) + menu ⋮ com o resto. Ações visíveis além do menu: **ícones** do DS com dica, no máximo 3, as do trabalho do dia (ex.: aprovar, confirmar pagamento); texto escrito na linha, só uma. (Revisado em 2026-12-17: o dono prefere ícones porque ocupam menos e cabem mais de uma ação, GO-ICON-ROW-ACTIONS) |
| GP-RELATED-BADGES | Lista de itens relacionados numa célula vira **badges**, com "…" no texto comprido e "+N" quando não cabe |
| GP-CREATE-INPLACE | **Criar no lugar:** ao lado de um seletor, botão **visível** (Contorno, não fantasma) "Adicionar…" que abre popup para escolher o que existe ou criar novo |
| GP-POPUP-FOOTER | **Rodapé do popup:** ação secundária (criar novo, mostrar mais, opção) à esquerda; Cancelar e a ação principal à direita |
| GP-CREATE-IN-SECTION | **Botão de criar fica no título da seção** (card ou tabela) a que pertence. Repetir no topo da página é opcional; faltar no título da seção não pode |
| GP-DERIVED-TAB | **Lista derivada de uma entidade vira aba na tela da entidade**, não tela nova no menu |
| GP-TABS-ONE-LEVEL | **Nunca duas fileiras de abas.** Abas só no primeiro nível; o segundo nível vira filtro (chips) ou botão |
| GP-KPI-TOP | **Toda tela de lista começa com uma linha de cards de KPI** com os contadores do que a tela mostra |
| GP-KPI-3SUB | **Card de KPI tem 3 submétricas** (o padrão). Rótulos e fórmulas vêm do dicionário de métricas do projeto; nada inventado. Card de tela nova começa pelos cards que já existem no painel principal, com as mesmas submétricas |
| GP-KPI-BIG-NUMBER | **O número grande do card é o mais importante para o negócio**, não uma regra de formato (ex.: em "primeiros depósitos", a **quantidade** vale mais que o valor; em "depósitos", o **total em dinheiro**). O valor secundário vai ao lado, na mesma linha ("1.412 · R$ 89.000,00") |
| GP-SECTION-CARD | **Seção = card** com, no topo, título (ícone + nome + nota), filtros e ações; embaixo, a tabela ou o conteúdo, **dentro do mesmo card**. Cabeçalho **em uma linha** sempre que couber (medir, não chutar); só quando não couber, filtros descem. Na linha com busca, **a busca ocupa toda a largura que sobra**. Cabeçalho alinhado ao centro. Assuntos diferentes = seções diferentes |
| GP-TABLE-PAGESIZE | Tabela começa com **10 linhas por página** e tem seletor **10, 25 e 50** — **nunca mais que 50** (para não derrubar o servidor). A escolha é preferência permanente da pessoa (§7.5) |
| GP-FILTER-ALL | **Todo filtro de seleção tem "Todas"/"Todos"** (ou botão de limpar visível). Filtrar e não conseguir voltar à lista inteira é erro |
| GP-COLUMN-PICKER | Tabela com colunas opcionais: botão **"Colunas · N de M"** (Contorno neutro, na linha de filtros do card) + popup seletor de colunas (checkbox por coluna, alça para reordenar, coluna principal fixa, "Restaurar padrão" à esquerda e "Aplicar" à direita). Coluna que sai do padrão continua disponível, desmarcada. Escolha salva por pessoa (§7.5) |
| GP-TABLE-FIT | **Nenhuma tabela passa da largura do card** nas 3 larguras de QA: texto comprido corta com reticências e o texto inteiro vai no `title`; motivo longo vai no tooltip |
| GP-ROW-CLICK | **A linha inteira da tabela é clicável** e abre a edição. Não pode depender de clicar na foto ou no nome |
| GP-ENTITY-LINK | Imagem ou logo de **outra entidade** é link para a tela dela no painel |
| GP-LESS-TEXT | **Menos texto de apoio:** a célula mostra o dado e um status; o detalhe fica na edição ou no tooltip |

#### Anti-padrões (`AP-…`) — FAIL em Apply

| ID | Crime |
|----|--------|
| AP-NEON-PRIMARY | Primary hipersaturado/neon no navy (marca deve escolher chroma sóbrio) |
| AP-DUAL-BRAND | Segunda cor de marca no wordmark competindo com Primary |
| AP-CHROME-WASTE | Faixa só com subtítulo/filtro/breadcrumb inchado |
| AP-KPI-VOID | Poço vazio em KPI/card (“equalizar” colunas) |
| AP-BADGE-DRIFT | Vários shapes de badge na mesma UI |
| AP-TABLE-RAINBOW | >2 tintas de marca/dados na grade além do badge de status |
| AP-TABLE-ALIGN-CHAOS | Align L/C/R sem regra por tipo de coluna |
| AP-TABLE-NO-OVERFLOW | Sem picker `⋯` com grade larga |
| AP-TABLE-NO-TOTAL | Lista financeira sem rodapé de soma quando somável |
| AP-LABEL-MICRO | Label de form &lt; 14px |
| AP-FILTER-STRIP | Linha-título vazia (“Filtros”) |
| AP-PAGINATION-ORPHAN | Paginação entre seções / fora do card |
| AP-METRIC-CRUSH | 5–7 KPIs numa row rígida quebrando texto em ~1300 |
| AP-ID-AS-PRIMARY | ID/TXN pintado de Primary |
| AP-FORM-VOID | Stretch vazio em meia página form\|side (vão entre colunas de layout) |
| AP-GRID-HOLE | **Buraco intra-card:** última row do form em grid 2-col com **só 1 campo** e célula vizinha vazia (parece campo faltando) |
| AP-CTA-SPREAD | Par de CTAs com `justify-between` / um em cada borda — **deserto horizontal** entre Primary e outline |
| AP-META-BASELINE | Valor alto + meta (ID) com `items-end` / baseline inferior — **poço acima** da meta |
| AP-TWO-FONTS | Display/duas famílias dentro de célula de tabela |
| AP-SAVE-FOOTER | Salvar/Cancelar no fim da página, que só aparece depois de rolar (GP-SAVE-TOP). A barra fixa no rodapé vale |
| AP-SWITCH-AS-STATUS | Switch como único sinal de estado; erro/aviso ao lado do nome em vez da coluna Status (GP-SWITCH-STATUS) |
| AP-HANDLE-ALWAYS | Alça de arrastar sempre visível; modo de ordem sem Cancelar que desfaz (GP-REORDER-MODE) |
| AP-TWO-TAB-ROWS | Duas fileiras de abas (GP-TABS-ONE-LEVEL) |
| AP-FILTER-NO-RESET | Filtro de seleção sem "Todas"/limpar (GP-FILTER-ALL) |
| AP-TABLE-OVERFLOW-CARD | Tabela vazando da largura do card em 1280/1536/1920 (GP-TABLE-FIT) |
| AP-PAGESIZE-UNBOUNDED | Seletor de linhas por página acima de 50 ou sem seletor (GP-TABLE-PAGESIZE) |

#### Mapa GOSTA / NÃO GOSTA do dono (admin) `[AS-IS 2026-12-16]`

> Avaliação do dono sobre um redesenho completo de painel administrativo, tela a tela (rodadas de 2026-12-16 e 2026-12-17). **Toda tela de admin, antes de ir ao cliente e no prompt do revisor sem contexto, é conferida contra este mapa: cada linha PASS/FAIL.** Um FAIL aqui é reprovação provável. O porquê de cada linha serve para julgar caso novo.
>
> **Antes de aplicar qualquer correção do cliente, achar a causa** (por que ele não gostou ou por que sugeriu): tamanho, falta de padrão, hierarquia, contraste, nome… e **corrigir a causa em todas as telas e componentes onde ela aparece**, não só no ponto apontado. Exemplo: um título reprovado por estar fora do padrão vira a conferência do padrão de títulos no sistema inteiro. Assim o cliente não revisa de novo o mesmo problema em outra tela.

**GOSTA**

| ID | O quê | Por quê |
|----|-------|---------|
| GO-SIDE-SHEET | Clicar na linha abre uma **folha lateral** com o detalhe e as ações | Não perde a lista nem a posição; vê, decide e passa para o próximo sem trocar de tela |
| GO-HOVER-CARD | **Cartão flutuante** ao passar o mouse no nome da pessoa: dados, totais e atalhos ("Abrir…", "Regras…") | Contexto para decidir sem abrir nada; vira padrão do sistema todo, com o mesmo conteúdo útil em toda tela |
| GO-STICKY-ACTIONS | Botões de ação **fixos no rodapé** da folha ou do modal | A ação está sempre à mão, mesmo com o conteúdo comprido |
| GO-TIMELINE | **Linha do tempo** no detalhe: cada evento, quem fez, quando e por quê | Explica o estado atual; sem ela, um item que voltou de estado parece novo e ninguém sabe o que aconteceu |
| GO-ONE-PLACE-HISTORY | **Histórico geral** de uma entidade numa tela só, e "Histórico" no menu ⋮ de cada item | Ver tudo "numa paulada só"; auditar sem caçar em várias telas |
| GO-KPI-CARD | Card de KPI **bem desenhado**: número principal grande + submétricas | Lê o estado da tela num olhar; hierarquia clara |
| GO-QUICK-ACTIONS | Ações rápidas e KPIs no topo das telas de operação | Operação é volume: menos cliques por item |
| GO-FILTER-PANEL | "Mais filtros" num painel lateral | Filtro avançado sem empurrar a tabela para baixo |
| GO-EXPORT-COLUMNS | Exportar com escolha das colunas visíveis e uma tela "Minhas exportações" | A pessoa sabe o que vai sair e acompanha o arquivo |
| GO-EMPTY-ERROR | Estado vazio, skeleton e erro com "Tentar novamente" desenhados | A tela nunca fica em branco nem sem saída |
| GO-RULES-VISIBLE | Regras que afetam a entidade (limites, permissões) **visíveis** na tela dela | Entende o porquê de um bloqueio sem ir à configuração |
| GO-HEALTH-METRIC | Métrica que denuncia problema de fornecedor (ex.: conversão de pagamento) | Acha a falha antes da reclamação |
| GO-TOPBAR-NUMBERS | Os números do negócio que o dono olha toda hora (saldo dos jogadores, lucro do dia) na **barra de cima**, como no sistema atual | Consulta a todo momento sem trocar de tela. Corrigido em 2026-12-16: o dono não gostou do **desenho** da barra, não da informação |
| GO-DOTTED-HINT | Campo com dica marcado por **sublinhado tracejado** | Sem a marca ninguém descobre que a dica existe |
| GO-BULK | Selecionar várias linhas e agir em todas de uma vez | Operação é volume; pedido do time |
| GO-ICON-ROW-ACTIONS | Ações da linha como **ícones** com dica (aprovar, confirmar pagamento…) | Ocupa menos e cabe mais de uma ação por linha |
| GO-SWITCH-PROVIDER | Trocar o fornecedor de um item (ex.: o gateway de um pagamento) por uma ação fácil + modal de escolha | O item vem atribuído e às vezes precisa sair por outro |
| GO-STATE-FIRST-ACTION | O botão principal da folha muda com o estado (Aprovar quando é para aprovar) | Decide em um clique |
| GO-TIMELINE-COLLAPSE | Linha do tempo com 3–4 eventos e "Ver tudo" | Mostra o essencial sem ocupar |
| GO-CARD-GRID-ITEMS | Itens visuais (jogos) em cards lado a lado, como o usuário final vê | Reconhece na hora |
| GO-HINT-TYPES | Um tipo de dica por dado (usuário, saldo, alerta, status), igual em todas as telas | Mesmo dado, mesma dica |
| GO-SIDEBAR-CLEAR | Barra lateral com grupos claros, item ativo óbvio e **botão de fixar/recolher visível** | Navegação rápida; o dono pediu o botão de fixar |

**NÃO GOSTA**

| ID | O quê | Por quê | Fazer assim |
|----|-------|---------|-------------|
| NG-INVENTED-INFO | Tela redesenhada que **inventa campos, colunas ou KPIs** e perde informação da tela que o cliente já aprovou | A tela aprovada tem o que é útil na operação (ex.: de qual fornecedor saiu o pagamento); perder isso piora o produto | Começar pela tela aprovada: os campos, as colunas, os KPIs e as ações ficam; muda o visual e o que tiver motivo escrito |
| NG-THIN-KPI | KPI como faixa de texto fino, sem card | Sem hierarquia; parece rodapé | GO-KPI-CARD |
| NG-KPI-UNEVEN | Cards da mesma fileira com número diferente de submétricas | Deixa poço vazio (AP-KPI-VOID) | Mesma quantidade em todos os cards da fileira |
| NG-HEADER-TALL | Cabeçalho da página em várias linhas (migalha, título, ícone, subtítulo) com espaço vazio ao lado | Come a dobra e não informa nada (AP-CHROME-WASTE) | Uma linha: título à esquerda, ações à direita |
| NG-FLAT | Fundo e superfícies "chapados", linhas da tabela sem separação | Cansa a vista e a leitura da tabela erra de linha | Superfícies em degraus; divisória e hover visível na linha |
| NG-BAD-LABEL | Rótulo estranho ou coloquial ("na vida", "sacada") | Soa amador e confunde | Rótulo do dicionário de métricas; ícone ou dica quando o termo precisar |
| NG-SMALL-TEXT | Letra abaixo da escala do DS | Ilegível na operação diária | Mínimo da escala; corpo de tabela no tamanho de corpo |
| NG-NO-TOOLTIP | Rótulo, ícone ou motivo sem dica | O usuário não aprende o sistema | Dica em tudo que pede explicação, inclusive no motivo que abre um modal |
| NG-BUREAUCRACY | Etapa de processo que o cliente não pediu (ex.: segunda aprovação) | Atrapalha a operação sem ganho que ele veja | Só o fluxo pedido; controle extra vira pergunta, não tela |
| NG-LOG-AS-SCREEN | Tela própria para o que é registro (log) | Menu inchado | Registro vai numa tela de Auditoria, com filtro por tipo |
| NG-SPLIT-COLUMNS | Colunas que parecem duas tabelas na mesma linha | Leitura confusa | Agrupar o que é do mesmo assunto numa célula ou coluna |
| NG-USELESS-COPY | Dado técnico para copiar na tabela sem uso na operação | Ocupa espaço | Só na folha de detalhe |
| NG-MISSING-VISUAL | Lista de itens que têm imagem (ex.: jogos) sem a miniatura | Reconhecer pela imagem é mais rápido que pelo nome | Miniatura na tabela |
| NG-MISSING-TYPE | Tipo do lançamento escondido (ex.: dinheiro real × bônus) | Leva a conclusão errada sobre o número | Selo na linha + filtro |
| NG-HEAVY-TABS | Filtros rápidos/abas "quadradões", com o ativo pesado | Pesa mais que o conteúdo | Abas ou chips finos |
| NG-TABS-CHANGE-COLUMNS | Filtro rápido que troca as colunas da tabela | Filtro rápido só filtra; colunas diferentes confundem | Mesmas colunas em todas as visões |
| NG-UNPAIRED-QUALIFIER | Qualificador sem par ("Total", "agora") quando não há outro valor para comparar | Fica ambíguo | Qualificar só quando houver dois valores |
| NG-INVISIBLE-SURFACE | Diferença de tom entre superfícies que some numa tela comum (notebook IPS) | Parece tudo uma coisa só | Borda + degrau de cor visível |
| NG-ACTION-NO-INPUT | Ação que depende de um parâmetro sem campo para ele (ex.: "aplicar rollover" sem dizer qual) | A pessoa não sabe o que vai acontecer | Campo do parâmetro no modal da ação |
| NG-VAGUE-ACTION | Botão com nome que não diz o que faz ("Abrir o próximo") | Ninguém usa o que não entende | Nome pelo resultado, ou tirar |
| NG-BIG-SECTION-TITLE | Título da seção grande demais para o conteúdo | Hierarquia desproporcional | Título da seção menor que o da página |
| NG-NOISE-CAPTION | Aviso que explica o óbvio ("dados ocultos em partes") | Ruído | Tirar |
| NG-NO-STANDARD | A mesma coisa desenhada de jeitos diferentes em telas diferentes (folha lateral, bloco do usuário, tabela, estado vazio) | "O que deixa as pessoas sem entender são padrões" | Um componente por coisa, usado em todo lugar |
| NG-SHEET-HOLE | Blocos lado a lado com alturas diferentes deixando buraco | "Aquele buraco não existe" | Lado a lado com a **mesma altura** (o dono prefere lado a lado: quem e quanto vistos juntos, 2026-12-17); empilhar só se não couber |
| NG-MIXED-ALIGN | Na mesma lista, parte alinhada à esquerda e parte à direita | Quebra a leitura | Rótulo à esquerda, valor à direita, mesma regra em toda a lista |
| NG-ACTIONS-MESS | Botões do rodapé com espaçamentos diferentes e ⋮ entre eles | Parece quebrado | Principal pelo estado, secundárias agrupadas, ⋮ no fim, espaçamento do DS |
| NG-HINT-ON-HEADER | Marca de dica no cabeçalho da coluna para dizer que a linha tem dica | A dica é do valor | Tracejado só no valor que tem dica |
| NG-OVERLAP | Barra que aparece por cima de outra (seleção sobre filtros) | Esconde controle | Substitui na mesma faixa ou faixa própria |
| NG-BURIED-INFO | Alerta de risco, regras ativas ou movimentos lá embaixo da página | Ninguém rola para descobrir | O que decide fica no topo |
| NG-CARD-FOR-ONE-FIELD | Card grande para um dado só (cadastro, último acesso) ou dado repetido em dois cards | Ocupa e repete | Dado curto no cabeçalho |
| NG-INTERNAL-CONCEPT | Mostrar ao operador um conceito interno que ele não usa (ex.: fornecedor técnico por trás) | Irrelevante para ele | Mostrar o conceito que ele conhece |
| NG-COLOR-NO-MEANING | Cor que não diz nada (roxo no saldo que subiu ou desceu) | Não se lê | Cor e seta pelo significado (subiu/desceu) |
| NG-INVENTED-SURFACE | Cor de tabela, card ou modal inventada fora dos degraus do DS | Fica cada parte de uma cor | Só os degraus do DS |
| NG-ODD-ROW-ACTION | Botão rápido da linha com forma estranha ou solta | Parece erro e tira a confiança | GP-ROW-ACTIONS com componente do DS |

#### Checklist admin (PASS/FAIL)

- [ ] **Mapa GOSTA / NÃO GOSTA conferido linha a linha** (PASS/FAIL), e a tela nova comparada lado a lado com a aprovada: nada útil dela some  

- [ ] Primary sóbrio (não neon) · um hue de ação  
- [ ] Wordmark sem segunda marca competindo  
- [ ] Sem faixa chrome morta; período no header  
- [ ] KPI/cards sem poço; métricas wrap em 1300  
- [ ] Um shape de badge  
- [ ] Tabela: align, sem rainbow, `⋯`, total se financeiro, paginação nested  
- [ ] Labels ≥14  
- [ ] Forms: sem AP-GRID-HOLE / AP-CTA-SPREAD / AP-META-BASELINE (caçar **dentro** do card, não só entre seções)  
- [ ] Scan feito em **1300** + mobile; entrega de tela conferida × PNG do canvas em **1280, 1536 e 1920** (GP-QA-3-WIDTHS)  
- [ ] Estrutura: Salvar no topo · switch + coluna Status · Reordenar com Cancelar · ⋮ + no máx. 1 ação · criar no título da seção · abas de um nível · KPIs no topo com 3 submétricas · seção em card com cabeçalho em uma linha  
- [ ] Tabela: 10/25/50 · filtro com "Todas" · "Colunas · N de M" · linha inteira clicável · nada vaza do card  
- [ ] Skeleton na hora do clique (§7.4) · lista volta como estava (§7.5)  
- [ ] Prints/círculos do humano no chat → cada um PASS/FAIL com evidência (proibido “mitigado” sem reabrir a rota)  

### 11.3 Novo tipo

Ao aparecer um tipo recorrente (ex.: e-commerce, comparador, SaaS de produtividade), criar `11.N` com: princípios do tipo, cor/tipografia se houver padrão da casa, ordem mental das telas, componentes do tipo, referências do segmento, checklist, lacunas. Até existir a seção, o tipo usa só a parte geral.

---

## 12. Anti-slop (AI tells) — Space-compatible

Adaptado de [Taste Skill](https://github.com/Leonxlnx/taste-skill) (método). **Não** importar bans Inter/Lucide/glass-as-upgrade.

| Tell (matar) | Preferir |
|--------------|----------|
| Gradient purple / mesh “AI default” | Neutros + 1 acento da **marca** |
| Multi-accent / carnaval | Color consistency lock — 1 Primary |
| Glow / neon / pulse / glass no chrome | Encaixe + border + delta de surface |
| 3 feature cards idênticos (marketing) | Ritmo assimétrico ou rows do produto |
| Ícone empilhado numa linha só em cima do título | Ícone na linha do título (§6.6) |
| Cards dentro de cards / fill igual empilhado | surface-2 + border |
| Fake UI de divs como “screenshot” | Arte real ou omitir |
| Pill em CTA de form | Radius ~8 |
| Motion theater / scroll cue / hero ilegível | Hero estático, legível |
| Chip HTML sobre foto hero | Arte comunica |

**Output completo (edições):** proibido `// ...`, “resto igual”, skeleton no lugar de implementação — ver `design-system-apply/reference-anti-slop.md`.

---

## Apêndice — Frase de ordem para colar no construtor / canvas / Cursor

> Siga `docs/ui-gosto.md` (pack space-cursor-skills): parte geral + seção do tipo do produto (§11). Marca do produto manda no Primary e na fonte (**sem neon**). Superfície neutra; marca só em CTA/ativo. Wordmark sem segunda cor competindo. Radius ~8, sem pill/glow. Primary na ação real do estado. Checklist PASS/FAIL. Admin: §11.2. Cassino: §11.1.

---

## Versionamento

| Versão | Data | Notas |
|--------|------|-------|
| 2.0.0 | 2026-09-21 | Guia 33 canônico + decisões (marca>gosto, admin≠cassino, borda contextual, Cadastro deslogado=Primary) + AI tells Taste |
| 2.1.0 | 2026-09-22 | Admin GP/AP (tabela, badge, chrome waste, KPI void, QA 1300); anti-neon Primary; wordmark sem dual-brand |
| 2.1.1 | 2026-09-22 | Admin separado da prova social; mapa README |
| 2.2.0 | 2026-09-23 | Admin: GP-FORM-DENSE-ROW; AP-GRID-HOLE / AP-CTA-SPREAD / AP-META-BASELINE; caça **intra-card** + prints humanos |
| 3.0.0 | 2026-09-28 | **Generalizado:** parte geral (G1–G8, §3–§10, §12) vale para todo produto; regras de cassino → §11.1 (prova social = §11.1.5); admin/B2B → §11.2; §11.3 para novos tipos. Usado por **Forge** (confronto antes do STOP) e **Apply** (Fase A + Scan). |
| 3.1.0 | 2026-09-28 | §6.6 ícone e selo na linha do título (proibido ícone/selo sozinho numa linha); vale também para pranchas do canvas e manual da marca. Checklist §10 + anti-slop §12. |
| 3.2.0 | 2026-10-24 | Regras gerais vindas de um projeto real: §0.1 do desenho ao código ("pode codar", nunca apagar tela, conferência × PNG); §3.5 multi-cliente deriva da Primary; §6.7 botão pelo significado; §6.8 badge/chip/toast; §6.9 datas em lista de transação; §7.4 skeleton no clique; §7.5 lista lembra o estado; §11.2 estrutura de tela de admin (GP-SAVE-TOP … GP-LESS-TEXT, AP novos) e QA em 1280/1536/1920. |
