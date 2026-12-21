# Gosto visual Space — constituição para Forge e Apply

> **As regras de gosto moram nos registros `G-` (`gosto/`); aqui ficam os princípios, os checklists e o que é de produto. Leia os G- citados.**  
> Guarda-corpo de **gosto** para as skills `design-system-forge` (confronto antes de entregar) e `design-system-apply` (confronto na Fase A + régua do Scan).  
> **Não** substitui [`design-system.md`](design-system.md) (metodologia/tokens Space B2B) nem o `.docs/DESIGN_SYSTEM.md` do produto.  
> Skills leem [README.md](README.md) primeiro.  
> **Escopo:** visual / UX. Código Front (AP-FE, FDD) **fora** — isso é `qa-space`.  
> **Também vale fora das skills:** todo trabalho de tela em qualquer projeto segue §0.1 (desenho antes do código), §3.5, §6.7–§6.9, §7.4–§7.5 e, em painel admin, §11.2.  
> **Estrutura:** §1–§10 = **parte geral** (vale para todo produto). §11 = **regras por tipo de produto** (cassino, admin…). §12 = anti-slop (geral).  
> **Registros do dono:** cada regra de gosto aprovada pelo dono, com o porquê e a fala, mora em [`gosto/`](gosto/README.md) como `G-###` ([metodo-agentes.md](metodo-agentes.md) §7). Aqui cada regra aparece só com o título e o id (`→ G-0xx`); o código antigo (GP-, AP-, GO-, NG-) fica para não quebrar referências. Revisor lê os G- citados.  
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

A marca do produto manda na cor, nos tokens e na fonte; este gosto só preenche o que a marca não define; mock e tela antiga nunca vencem a marca → G-035. Nos buracos que sobram, o método do Space DS (`design-system.md`); a fonte visual (mock, construtor, telas antigas) vale só para campos e fluxos.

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

1. Desenho aprovado antes do código; codar só com "pode codar" → G-029.
2. Procurar no DS antes de criar; componente do DS como está; peça solta vira a oficial → G-002.
3. Nunca apagar tela; versão nova é cópia da anterior melhorada → G-030.
4. Um exemplo do padrão + tabela de conteúdos, não instância por instância → G-031.
5. Toda ação tem o destino desenhado → G-032.
6. O que vale numa tela vale em todas → G-001.
7. O framework é o motor, não o visual → G-033.
8. Conferir olhando: canvas × print em pares, em todos os estados, antes de entregar (obrigatório, inclusive em ajuste pequeno e trabalho de subagente) → G-007. Print logado com um usuário que vê todas as ações; diferença aceita: só a cor da marca quando o canvas usa a de outro cliente. Larguras: §11.2 "Viewport de QA".

---

## 1. Propósito

Evitar que o agente improvise “deixe bonito”, “mais premium” ou “neon”. Anti-exemplo genérico: **tudo com cara de IA** → G-038 (anti-padrões novos = review humano).

### Como DEVE usar

1. Ler **a parte geral inteira** + a(s) seção(ões) do tipo em §11 antes de normalizar DS ou refatorar UI.  
2. Respeitar a prioridade de verdade §0.  
3. Hex e fonte vêm do **produto** (manual da marca), não deste guia.  
4. Entregar checklist §10 (+ checklist do tipo) com **PASS/FAIL** explícito.  
5. Lacunas → registrar como aberto, não inventar (G-011).  

### O que NÃO fazer

- Resumir em 3 bullets vagos.  
- Home light marketing tipo Stripe como shell de produto dark; glass/glow multi; pill em CTA de form.  
- Linear como template de layout (Linear = **polish**).  
- Trocar a família de ícones / fonte da marca por gosto pessoal (Taste Skill desencoraja Inter/Lucide — **Space aceita** Inter + Lucide como padrão quando a marca não define).  
- Forçar “borda comida 2px” em todo botão (ver G7).

---

## 2. Princípios gerais

Cada princípio tem a regra, o porquê e os exemplos no `G-` citado.

- **G1 — Superfícies neutras; marca só em ação e acentos** → G-014. Dark é o padrão da casa quando a marca não decide o tema principal.
- **G2 — Uma guia visual por tela; o Primário na ação real do estado** (no máximo uma urgência e um Primário forte na dobra) → G-016, G-013.
- **G3 — Hero estático, sem teatro de movimento** (carrossel discreto ok; nada de parallax, pulse, texto ilegível em degradê, chip HTML sobre a arte) → G-093, G-038.
- **G4 — Par de botões alinhado, parado e no hover** → G-082, G-040.
- **G5 — Canto médio, encaixado, sem pílula** → G-015, G-038. Escala de cantos do Space: controle 8, card 12, modal 16 (`design-system.md` §5; o DS do produto pode ter outra, registrada como exceção nas regras do projeto).
- **G6 — Encaixe, não brilho: degrau de superfície + borda 1px** → G-076.
- **G7 — Seleção com um sinal só, a mesma no produto todo; fundo + borda só em card de escolha única** → G-098. A “borda comida” (§8.3) é uma linguagem possível, não lei universal de 2px.
- **G8 — Referência é molde de qualidade, não layout nem cor** → G-034.

---

## 3. Cor e superfície

### 3.1 Metodologia (sempre)
1. Primary vem da marca do produto, nunca de outro produto → G-035.
2. Superfícies neutras no tema principal → G-014.
3. Cor de feedback (sucesso, erro, aviso) nunca vira fundo de marca → G-013.

### 3.2 Escala obrigatória
```
Background → Surface → Card → Elevated/Surface-2 → Modal
```
Degrau perceptível (~4–6%), tom em vez de sombra → G-076, G-077.

### 3.3 Aninhamento / encaixe
Bloco dentro de card, folha ou modal = surface-2 + borda → G-078.

### 3.4 Proibido
- Fundo inteiro na cor da marca → G-014.
- 4+ acentos competindo → G-008.
- Branco puro `#FFFFFF` em quase todo texto no dark.
- Gradiente decorativo em chrome (ok só em **arte** promocional) → G-038.

### 3.5 Produto multi-cliente (white-label): tudo deriva da Primary `[AS-IS 2026-10-24]`
- Tudo o que é marca usa a Primary e as derivadas (`primary`, `primary-hover`, `primary-fg`, `primary-soft`, `focus`), como variável, nunca hex digitado; trocar a Primary muda tudo o que é da marca; conferir no canvas trocando o tema de marca → G-014.
- Cor fixa só para significado (sucesso, aviso, erro/destrutivo, "ao vivo") → G-008. Estado e alerta em superfície neutra + borda; vermelho só no botão destrutivo e em ícone/selo pequeno → G-013.
- Antes de desenhar para um cliente, conferir a Primary configurada dele e a variável do arquivo.

---

## 4. Tipografia e hierarquia

### 4.1 Família
- Fonte da marca (ou Inter), no máximo 3 pesos, sem black → G-080, G-035.
- Logo/wordmark: nunca como fonte de UI.

### 4.2 Hierarquia em cards de conteúdo
O nome do item pesa mais que a meta → G-081.

### 4.3 Login social
Botão Google/Apple veste o DS, com o tipo do form → G-033.

### 4.4 Anti
- Título do item com o mesmo peso/cor da meta → G-081.
- Display 32px no chrome de lista.
- Tamanho fora da escala (ex.: 9px) ou caixa alta em rótulo de formulário → G-080.

---

## 5. Layout e viewport

### 5.1 Hero
Estático e legível, sem chip HTML sobre a foto → G-093, G-038.

### 5.2 Navegação lateral
Mesmo modelo no desktop e no celular; item ativo no acento da marca; sem duplicar barra lateral e barra de categorias → G-058.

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
- Par de botões alinhado e agrupado, parado e no hover → G-082, G-040.
- Um Primário por seção → G-016.
- No celular, botão compacto (toque 44, visual pequeno) → G-042.

### 6.2 Auth overlay
- Desktop: modal (split arte/form quando md+), sem poço; celular: gaveta de altura automática, CTA fixo → G-059.
- Overlay: escurecimento polido (ex.: preto ~65% + blur leve), não fade pobre nem flash.
- Entrar | Criar conta alinhados → G-082. Login social com o tipo do form → G-033.

### 6.3 Rodapé `[AS-IS]` (dor = sem estrutura)
- Colunas/links claros (ajuda, termos, privacidade, avisos legais do segmento).
- Não é um amontoado de texto solto nem só logo.

### 6.4 Logos de terceiros
Parceiros, lojas, fornecedores e meios de pagamento com logo (`object-contain`, altura consistente) → G-068.

### 6.5 Chrome / bordas
Cabeçalho, barra lateral e rodapé com borda 1px do token; nada de borda clara demais, sumida ou brilho no lugar dela → G-076, G-038. Aninhado: §3.3.

### 6.6 Ícone e selo na linha do título
Ícone à esquerda e selo à direita, na linha do título; nunca numa linha só deles (vale também para pranchas do canvas e manual da marca) → G-018.

### 6.7 Botão pelo significado `[AS-IS 2026-10-24, revisto 2026-12-21]`
A variante segue o propósito da ação; nunca todos os botões da tela na mesma variante → G-016.

| Ação | Variante |
|------|----------|
| Ação principal da seção (criar na lista, salvar) | **Primário** — um por grupo |
| Segunda ação importante do grupo | **Contorno** (borda na Primary) — no máximo um por grupo |
| Outras ações de seção (Adicionar…, Ligar…, Enviar…) | **Contorno neutro** |
| Ação da linha | **Ícone com dica**, não botão (G-017) |
| Ação positiva (Aceitar, Aprovar, Reativar) | **Sucesso suave** |
| Apagar / tirar / recusar | **Contorno destrutivo** (ou Destrutivo na confirmação) |
| Secundária | **Contorno neutro** |
| Saída e ação que não queremos destacar | **Fantasma** |

### 6.8 Badge, chip, toast, alerta
- **Badge** = status fixo, sempre ícone + texto, um formato só → G-008.
- **Chip** = selecionável (filtro, opção).
- **Toast** = temporário; **alerta** = fica na tela; em superfície neutra, sem cor de marca → G-013.

### 6.9 Datas em lista de transação `[AS-IS 2026-10-24, rótulo 2026-12-21]`
- Datas pelo evento, em colunas com o nome dele e sem "em": **Criado**, **Pago**, **Aprovado**, **Rejeitado**, **Cancelado** (vazio enquanto não aconteceu); nunca o `updatedAt` genérico → G-090.
- A data aparece no fuso de quem vê; no banco é UTC ([banco.md](banco.md) BD-02).

---

## 7. Motion e feedback

### 7.1 Permitido → G-093
| Motion | Spec |
|--------|------|
| Hover UI | 150–200ms ease |
| Overlay open/close | ≤ 220ms |
| Hover card | translate leve + scale de imagem ≤ 1.05 · ≤300ms |
| Faixa rolante (se o tipo permitir) | Lenta; `prefers-reduced-motion` → estática |

### 7.2 Proibido
- Teatro de movimento: pulse, flash, bounce, confete → G-093, G-038.
- Animações >400ms em chrome de produtividade/conversão.

### 7.3 Feedback
- Sucesso e erro só com cor de significado → G-008; sucesso seco (check + valor) → G-093.
- Toasts curtos; vazio, carregando e erro desenhados → G-092.

### 7.4 Skeleton na hora do clique `[AS-IS 2026-10-24]`
No clique, a área que vai mudar mostra o skeleton na hora, sem atraso (nem o "loading com atraso" do framework), no formato do conteúdo; um componente de skeleton por front → G-091.

### 7.5 Lista lembra o estado `[AS-IS 2026-10-24]`
- A lista volta como estava; ordem, colunas e linhas por página são preferência da pessoa, no servidor; filtros, aba e página só na URL → G-064.
- A busca abre sempre vazia → G-065.
- A implementação (qual mecanismo do framework) fica nas regras do projeto.

---

## 8. Radius, borda, seleção

### 8.1 Escala padrão (quando a marca não define) `[AS-IS]` + DS
| Token | px | Uso |
|-------|-----|-----|
| sm | 4 | ribbon/chip |
| md controles | **8** | button, input, card, valor rápido |
| lg | 12 | modal desktop / card elevado |
| xl | 16 | sheet mobile top / mídia de hero |
| pill 9999 | **só** badge de status / switch — **nunca** CTA de form (G-015) |

### 8.2 Borda
- Default: `1px solid` border token (~8–10% branco no dark) (G-076).
- Focus: ring Primary suave + borda Primary.
- Chrome errado = FAIL.

### 8.3 Seleção e “borda comida” `[AS-IS 2026-12-21]`
Um sinal só em lista, aba, chip e barra lateral (borda primária de 1 px **ou** fundo suave); fundo + borda só em card de escolha única; brilho e anel nunca → G-098. “Borda comida” = a borda primária substitui a neutra, peça encaixada, não halo.

---

## 9. Referências gerais (o que copiar e o que NÃO)

Copiar o acabamento (Linear: polish, alinhamento, densidade, tipografia; Stripe: craft de botões e formulários), nunca o layout, a cor ou o fundo (a home clara do Stripe não é shell de produto dark) → G-034.

Monocromia útil: 1 acento + dark — válida para produtos monocromáticos. Referências de segmento ficam em §11.

---

## 10. Checklist geral (PASS / FAIL explícito)

Usar em toda entrega visual (canvas, construtor ou código). Marcar **PASS** ou **FAIL**. Qualquer FAIL bloqueia “ALIGNED”. Somar o checklist do tipo em §11.

### Cor e superfície
- [ ] **PASS/FAIL** — Superfícies neutras no tema principal; **sem** fundo de marca → G-014.
- [ ] **PASS/FAIL** — Primary/acento **só** em ação/ativo/foco (hex do produto) → G-014.
- [ ] **PASS/FAIL** — Escala Background→Card perceptível; aninhado com surface-2 + borda → G-076, G-078.
- [ ] **PASS/FAIL** — Sem glow/neon/glass decorativo no chrome → G-038.

### Tipografia
- [ ] **PASS/FAIL** — Título do item com hierarquia forte vs meta → G-081.
- [ ] **PASS/FAIL** — ≤3 pesos; sem black/extrabold; fonte da marca (ou Inter) → G-080.
- [ ] **PASS/FAIL** — Login social com tipo consistente com o form → G-033.

### Layout / viewport
- [ ] **PASS/FAIL** — **Uma** guia visual por viewport (1 Primary forte no chrome da dobra, na ação real) → G-016.
- [ ] **PASS/FAIL** — Hero estático/legível; sem motion theater / layout quebrado → G-093, G-038.
- [ ] **PASS/FAIL** — Navegação desktop e mobile com o mesmo modelo mental → G-058.

### Componentes
- [ ] **PASS/FAIL** — Par de CTAs alinhado idle **e** hover (mesma altura/radius) → G-082, G-040.
- [ ] **PASS/FAIL** — CTA mobile compacto (não oversize), touch ≥44 → G-042.
- [ ] **PASS/FAIL** — Auth: overlay polido; desktop sem poço; mobile em sheet → G-059.
- [ ] **PASS/FAIL** — Logos de terceiros **com logo** → G-068.
- [ ] **PASS/FAIL** — Rodapé estruturado.
- [ ] **PASS/FAIL** — Chrome com borda token correta → G-076.
- [ ] **PASS/FAIL** — Ícone e selo na linha do título; nenhum ícone/selo sozinho numa linha → G-018.

### Radius / seleção / motion
- [ ] **PASS/FAIL** — Controles ~8 (ou escala da marca); pill só status; sem look IA → G-015, G-038.
- [ ] **PASS/FAIL** — Seleção com um sinal só, a mesma em chips/abas/barra lateral; fundo + borda só em card de escolha única → G-098.
- [ ] **PASS/FAIL** — Encaixe > glow → G-076.
- [ ] **PASS/FAIL** — Motion ≤220ms em overlays; sem pulse glow; `prefers-reduced-motion` respeitado → G-093.

### Referências (sanity)
- [ ] **PASS/FAIL** — Não parece Stripe home light (se o produto é dark) → G-034.
- [ ] **PASS/FAIL** — Polish no nível Linear (alinhamentos, estados) → G-034, G-039.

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
- **Entrega de tela de admin (desde 2026-10-24): conferir em 3 larguras — 1280, 1536 e 1920 px CSS** (`GP-QA-3-WIDTHS`; 1536 = monitor do dono a 125%); nenhuma tabela vaza do card em nenhuma → G-007, G-066.

#### Padrões bons (`GP-…`)

| ID | Regra |
|----|--------|
| GP-AUTH-CARD | Auth: card denso, inputs h-10 radius ~8, nested surface, sem orbe/glow |
| GP-CTA-PAIR | Par de botões alinhado; um Primário por seção → G-082, G-016 |
| GP-FILTER-COLLAPSE | Filtros em card colapsável ok; header = título+chevron, **sem** faixa morta (G-043) |
| GP-PAGE-PERIOD-IN-HEADER | Período no cabeçalho da página → G-043 |
| GP-BADGE-ONE-SHAPE | Um formato de badge → G-008, G-036 |
| GP-TABLE-CANON | Alinhamento pelo tipo da coluna → G-060; ID não Primary → G-014; Total em lista financeira → G-061; paginação no card → G-044; `⋯` se muitas colunas |
| GP-FORM-LABEL-14 | Rótulo de formulário ≥14 → G-080 |
| GP-FORM-DENSE-ROW | Grade de formulário sem célula vazia → G-020; par de botões agrupado → G-082 |
| GP-SHEET-448 | Drawer create/edit ~448px |
| GP-PAGINATION-NESTED | Paginação dentro do card da tabela → G-044 |
| GP-GRAPH-OK | Gráfico com a primária e no máximo um acento → G-008 |

#### Estrutura de tela de admin (`GP-…`) `[AS-IS 2026-10-24]`

> Correções do dono num painel administrativo real (outubro de 2026), rodadas 1 a 10 de revisão no canvas. Valem para toda tela nova ou redesenhada de painel admin/B2B.

| ID | Regra |
|----|--------|
| GP-SAVE-TOP | Salvar no topo ou fixo embaixo → G-053 |
| GP-SWITCH-STATUS | Switch não é status (na edição, o switch de ativo fica no cabeçalho do card principal) → G-075 |
| GP-REORDER-MODE | Reordenar só em modo de ordem, com Cancelar que desfaz, mesmo que a biblioteca grave cada arrasto → G-074 |
| GP-ROW-ACTIONS | Switch (quando houver) + até 3 ícones do DS com dica; o resto no ⋮ → G-017 |
| GP-RELATED-BADGES | Vários itens numa célula: um selo e "+N" → G-070 |
| GP-CREATE-INPLACE | Criar no lugar, ao lado do seletor → G-055 |
| GP-POPUP-FOOTER | Rodapé de botões em ordem fixa → G-083 |
| GP-CREATE-IN-SECTION | Criar fica no título da seção → G-054 |
| GP-DERIVED-TAB | Lista derivada vira aba da entidade → G-050 |
| GP-TABS-ONE-LEVEL | Abas num nível só → G-047 |
| GP-KPI-TOP | **Toda tela de lista começa com uma linha de cards de KPI** com os contadores do que a tela mostra |
| GP-KPI-3SUB | Card de KPI com 3 submétricas reais, o mesmo número em toda a fileira, nunca inventadas → G-099 |
| GP-KPI-BIG-NUMBER | **O número grande do card é o mais importante para o negócio**, não uma regra de formato (ex.: em "primeiros depósitos", a **quantidade** vale mais que o valor; em "depósitos", o **total em dinheiro**). O valor secundário vai ao lado, na mesma linha ("1.412 · R$ 89.000,00") |
| GP-SECTION-CARD | Seção = card com cabeçalho e conteúdo juntos; assuntos diferentes, seções diferentes → G-044, G-024 |
| GP-TABLE-PAGESIZE | 10 linhas por página, no máximo 50 → G-062 |
| GP-FILTER-ALL | Todo filtro tem "Todas" → G-063 |
| GP-COLUMN-PICKER | Botão **"Colunas · N de M"** (Contorno neutro, na linha de filtros do card) + popup seletor de colunas (checkbox por coluna, alça para reordenar, coluna principal fixa, "Restaurar padrão" à esquerda e "Aplicar" à direita). Coluna que sai do padrão continua disponível, desmarcada. Escolha salva por pessoa → G-064 |
| GP-TABLE-FIT | Nada vaza do card → G-066 |
| GP-ROW-CLICK | Clicar na linha abre a folha lateral → G-052 |
| GP-ENTITY-LINK | Nome ou imagem de outra entidade abre a entidade → G-069 |
| GP-LESS-TEXT | Só coluna que ajuda a decidir → G-067 |

#### Anti-padrões (`AP-…`) — FAIL em Apply

| ID | Crime |
|----|--------|
| AP-NEON-PRIMARY | Primary neon → G-014 |
| AP-DUAL-BRAND | Segunda cor de marca no logotipo → G-014 |
| AP-CHROME-WASTE | Faixa só com subtítulo/filtro/migalha → G-043 |
| AP-KPI-VOID | Poço vazio em KPI/card → G-020 |
| AP-BADGE-DRIFT | Vários formatos de badge → G-008, G-036 |
| AP-TABLE-RAINBOW | >2 tintas na grade além do selo de status → G-008 |
| AP-TABLE-ALIGN-CHAOS | Alinhamento sem regra por tipo de coluna → G-060 |
| AP-TABLE-NO-OVERFLOW | Sem picker `⋯` com grade larga |
| AP-TABLE-NO-TOTAL | Lista financeira sem total → G-061 |
| AP-LABEL-MICRO | Rótulo de formulário < 14px → G-080 |
| AP-FILTER-STRIP | Linha-título vazia ("Filtros") → G-043 |
| AP-PAGINATION-ORPHAN | Paginação fora do card → G-044 |
| AP-METRIC-CRUSH | 5–7 KPIs numa row rígida quebrando texto em ~1300 |
| AP-ID-AS-PRIMARY | ID/TXN pintado de Primary → G-014 |
| AP-FORM-VOID | Vão vazio entre colunas de layout → G-020 |
| AP-GRID-HOLE | Buraco no grid do formulário → G-020 |
| AP-CTA-SPREAD | Par de botões um em cada borda → G-082 |
| AP-META-BASELINE | Meta alinhada embaixo, com poço em cima → G-020 |
| AP-TWO-FONTS | Duas famílias numa célula → G-080 |
| AP-SAVE-FOOTER | Salvar só no fim da página → G-053 |
| AP-SWITCH-AS-STATUS | Switch como único sinal de estado → G-075 |
| AP-HANDLE-ALWAYS | Alça sempre visível; ordem sem Cancelar → G-074 |
| AP-TWO-TAB-ROWS | Duas fileiras de abas → G-047 |
| AP-FILTER-NO-RESET | Filtro sem "Todas" → G-063 |
| AP-TABLE-OVERFLOW-CARD | Tabela vazando do card → G-066 |
| AP-PAGESIZE-UNBOUNDED | Mais de 50 linhas por página ou sem seletor → G-062 |

#### Mapa GOSTA / NÃO GOSTA do dono (admin) `[AS-IS 2026-12-16]`

> Avaliação do dono sobre um redesenho completo de painel administrativo, tela a tela (rodadas de 2026-12-16 e 2026-12-17). **Toda tela de admin, antes de ir ao cliente e no prompt do revisor sem contexto, é conferida contra este mapa: cada linha PASS/FAIL.** Um FAIL aqui é reprovação provável. O porquê de cada linha está no `G-` citado.
>
> **Antes de aplicar qualquer correção do cliente, achar a causa e corrigi-la em todas as telas e componentes onde ela aparece** → G-006.

**GOSTA**

| ID | O quê |
|----|-------|
| GO-SIDE-SHEET | Clicar na linha abre a folha lateral → G-052 |
| GO-HOVER-CARD | Cartão flutuante no nome da pessoa, no sistema todo → G-095 |
| GO-STICKY-ACTIONS | Botões fixos no rodapé da folha ou do modal → G-053 |
| GO-TIMELINE | Linha do tempo no detalhe → G-096 |
| GO-ONE-PLACE-HISTORY | Histórico num lugar só → G-051 |
| GO-KPI-CARD | Card de KPI **bem desenhado**: número principal grande + submétricas (G-099). Por quê: lê o estado da tela num olhar; hierarquia clara |
| GO-QUICK-ACTIONS | Ações rápidas no topo das telas de operação → G-072 (KPIs no topo: GP-KPI-TOP) |
| GO-FILTER-PANEL | Filtro avançado em painel lateral → G-056 |
| GO-EXPORT-COLUMNS | Exportar escolhendo as colunas → G-073 |
| GO-EMPTY-ERROR | Todo estado desenhado, um conjunto só → G-092 (skeleton: G-091) |
| GO-RULES-VISIBLE | O que decide fica visível na tela da entidade → G-057 |
| GO-HEALTH-METRIC | Métrica que denuncia falha de fornecedor → G-097 |
| GO-TOPBAR-NUMBERS | Os números do negócio que o dono olha toda hora (saldo dos jogadores, lucro do dia) na **barra de cima**, como no sistema atual. Por quê: consulta a todo momento sem trocar de tela. Corrigido em 2026-12-16: o dono não gostou do **desenho** da barra, não da informação |
| GO-DOTTED-HINT | Dica marcada com tracejado no valor → G-094 |
| GO-BULK | Ação em massa → G-072 |
| GO-ICON-ROW-ACTIONS | Ações da linha em ícone com dica → G-017 |
| GO-SWITCH-PROVIDER | Trocar o fornecedor de um item (ex.: o gateway de um pagamento) por uma ação fácil + modal de escolha. Por quê: o item vem atribuído e às vezes precisa sair por outro |
| GO-STATE-FIRST-ACTION | O Primário é a ação real do estado → G-016 |
| GO-TIMELINE-COLLAPSE | Linha do tempo em card de altura limitada rola por dentro, sem "Ver tudo" → G-100 |
| GO-CARD-GRID-ITEMS | Itens visuais em cards, como o usuário final vê → G-068 |
| GO-HINT-TYPES | Um tipo de dica por dado, igual em todas as telas → G-094, G-022 |
| GO-SIDEBAR-CLEAR | Barra lateral com grupos claros, item ativo óbvio e botão de fixar/recolher → G-058 |

**NÃO GOSTA**

| ID | O quê → fazer assim |
|----|---------------------|
| NG-INVENTED-INFO | Redesenho que inventa ou perde informação → G-009 |
| NG-THIN-KPI | KPI como faixa de texto fino, sem card. Por quê: sem hierarquia; parece rodapé. Fazer: GO-KPI-CARD |
| NG-KPI-UNEVEN | Cards da mesma fileira com número diferente de submétricas → G-099 |
| NG-HEADER-TALL | Cabeçalho da página em várias linhas → uma linha, G-043 |
| NG-FLAT | Superfícies chapadas, linhas sem separação → G-077 |
| NG-BAD-LABEL | Rótulo estranho ou coloquial → G-086 |
| NG-SMALL-TEXT | Letra abaixo da escala do DS → G-080 |
| NG-NO-TOOLTIP | Rótulo, ícone ou motivo sem dica → G-094 |
| NG-BUREAUCRACY | Etapa que o cliente não pediu → G-037 |
| NG-LOG-AS-SCREEN | Tela própria para log → G-051 |
| NG-SPLIT-COLUMNS | Colunas que parecem duas tabelas na mesma linha → G-024 |
| NG-USELESS-COPY | Dado técnico sem uso na tabela → G-067 |
| NG-MISSING-VISUAL | Item com imagem sem a miniatura → G-068 |
| NG-MISSING-TYPE | Tipo do lançamento escondido → G-071 |
| NG-HEAVY-TABS | Abas e chips "quadradões" → G-049 |
| NG-TABS-CHANGE-COLUMNS | Filtro rápido que troca as colunas → G-048 |
| NG-UNPAIRED-QUALIFIER | Qualificador sem par → G-088 |
| NG-INVISIBLE-SURFACE | Degrau de superfície invisível num monitor comum → G-077 |
| NG-ACTION-NO-INPUT | Ação com parâmetro sem o campo → G-085 |
| NG-VAGUE-ACTION | Botão que não diz o que faz → G-084 |
| NG-BIG-SECTION-TITLE | Título de seção grande demais → G-042 |
| NG-NOISE-CAPTION | Aviso que explica o óbvio → G-087 |
| NG-NO-STANDARD | A mesma coisa com formas diferentes → G-036 |
| NG-SHEET-HOLE | Blocos lado a lado com alturas diferentes → G-018 |
| NG-MIXED-ALIGN | Alinhamento misto na mesma lista → G-060 |
| NG-ACTIONS-MESS | Rodapé de botões bagunçado, ⋮ no meio → G-083 |
| NG-HINT-ON-HEADER | Marca de dica no cabeçalho da coluna → G-094 |
| NG-OVERLAP | Barra que cobre outro controle → G-041 |
| NG-BURIED-INFO | O que decide lá embaixo da página → G-019 |
| NG-CARD-FOR-ONE-FIELD | Card grande para um dado só → G-020 |
| NG-INTERNAL-CONCEPT | Conceito interno que o operador não usa → G-089 |
| NG-COLOR-NO-MEANING | Cor que não diz nada → G-079, G-008 |
| NG-INVENTED-SURFACE | Cor de fundo fora dos degraus do DS → G-025 |
| NG-ODD-ROW-ACTION | Ação da linha com forma estranha ou solta → G-017 |

#### Checklist admin (PASS/FAIL)

- [ ] **Mapa GOSTA / NÃO GOSTA conferido linha a linha** (PASS/FAIL), e a tela nova comparada lado a lado com a aprovada: nada útil dela some (G-009)

- [ ] Primary sóbrio (não neon) · um hue de ação (G-014)
- [ ] Logotipo sem segunda marca competindo (G-014)
- [ ] Sem faixa chrome morta; período no header (G-043)
- [ ] KPI/cards sem poço (G-020); métricas wrap em 1300 (AP-METRIC-CRUSH)
- [ ] Um formato de badge (G-008)
- [ ] Tabela: alinhamento pelo tipo (G-060), sem rainbow (G-008), `⋯`, total se financeiro (G-061), paginação no card (G-044)
- [ ] Rótulos ≥14 (G-080)
- [ ] Forms: sem AP-GRID-HOLE / AP-CTA-SPREAD / AP-META-BASELINE, caçando **dentro** do card, não só entre seções (G-020, G-082)
- [ ] Scan feito em **1300** + mobile; entrega de tela conferida × PNG do canvas em **1280, 1536 e 1920** (GP-QA-3-WIDTHS, G-007)
- [ ] Estrutura: Salvar no topo ou fixo embaixo (G-053) · switch + coluna Status (G-075) · Reordenar com Cancelar (G-074) · ações da linha em até 3 ícones com dica, o resto no ⋮ (G-017) · criar no título da seção (G-054) · abas de um nível (G-047) · KPIs no topo (GP-KPI-TOP) com 3 submétricas reais, o mesmo número na fileira (G-099) · seção em card com cabeçalho em uma linha (G-044)
- [ ] Tabela: 10/25/50 (G-062) · filtro com "Todas" (G-063) · "Colunas · N de M" (G-064) · clique na linha abre a folha lateral (G-052) · nada vaza do card (G-066)
- [ ] Skeleton na hora do clique (G-091) · lista volta como estava (G-064) · busca abre vazia (G-065)  
- [ ] Prints/círculos do humano no chat → cada um PASS/FAIL com evidência (proibido “mitigado” sem reabrir a rota)  

### 11.3 Novo tipo

Ao aparecer um tipo recorrente (ex.: e-commerce, comparador, SaaS de produtividade), criar `11.N` com: princípios do tipo, cor/tipografia se houver padrão da casa, ordem mental das telas, componentes do tipo, referências do segmento, checklist, lacunas. Até existir a seção, o tipo usa só a parte geral.

---

## 12. Anti-slop (AI tells) — Space-compatible

Adaptado de [Taste Skill](https://github.com/Leonxlnx/taste-skill) (método). **Não** importar bans Inter/Lucide/glass-as-upgrade.

Os sinais de IA a matar estão no G-038 (gradiente decorativo, brilho, neon, pulse, vidro, pílula em botão de formulário, card dentro de card, 3 cards iguais de marketing, chip HTML sobre foto). No lugar deles:

| Tell (matar) | Preferir |
|--------------|----------|
| Multi-accent / carnaval | Neutros + 1 acento da marca (G-014, G-008) |
| Glow / neon / pulse / glass | Encaixe + borda + degrau de superfície (G-076) |
| Ícone empilhado numa linha só em cima do título | Ícone na linha do título (G-018) |
| Cards dentro de cards | surface-2 + borda (G-078) |
| Fake UI de divs como “screenshot” | Arte real ou omitir |
| Pill em CTA de form | Radius ~8 (G-015) |
| Motion theater / scroll cue / hero ilegível | Hero estático, legível (G-093) |
| 3 feature cards idênticos | Ritmo assimétrico ou rows do produto |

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
| 4.0.0 | 2026-12-21 | Regras de gosto saíram para os registros `G-` (`gosto/`): aqui ficam princípios, checklists e o que é de produto, cada regra com o título e o id. Contradições decididas pelo dono em 2026-12-21: clique na linha abre a folha lateral (G-052), ações da linha em até 3 ícones (G-017), Contorno no máximo um por grupo (G-016), datas "Criado / Pago" sem "em" (G-090), seleção com um sinal só (G-098), KPI com 3 submétricas reais (G-099). |
