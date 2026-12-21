# Correções — redesign

> Erros corrigidos que viraram regra. Registrado pelo `/skill-update` (fluxo F — `skill-update/playbook.md`, “Registrar correção”).
> Sem dado de cliente: descrever o padrão, não o produto. Mais recente em cima.

| Data | O que estava errado | Causa | Regra nova / ajuste | Onde na skill |
|------|--------------------|-------|---------------------|---------------|
| 2026-12-21 | O pedido nomeava um arquivo de canvas e a tela estava em outro; a cópia aberta no app era a da pasta principal, não a da worktree | A skill não mandava conferir qual arquivo e qual cópia estão abertos | Fase 0: conferir no app o arquivo e a cópia abertos e anotar o caminho na ficha | fases.md (Fase 0, passo 1); SKILL.md (Onde gravar) |
| 2026-12-21 | A fala do dono em itens ficou em nota da sessão porque a branch da demanda estava aberta em outra worktree | A skill não dizia onde gravar nesse caso | Branch própria a partir de `origin/<branch da demanda>` e push em fast-forward, sem force | SKILL.md (Onde gravar) |
| 2026-12-21 | O dono revisou várias telas numa fala só e a fase 8 supunha uma tela por vez | Faltava o passo de revisão em lote | Fase 8, passo 0: quebrar por tela, combinar a ordem, corrigir uma por vez com o OK de cada | fases.md (Fase 8) |
| 2026-12-21 | Na correção de uma tela, o dono teve de repetir três pedidos que já tinha feito (um deles na lista de outra tela) | A fase 8 não mandava cruzar itens de outras telas que tocam o mesmo componente | Fase 8, passo 5: cruzar os itens de outras telas antes de corrigir | fases.md (Fase 8) |
| 2026-12-21 | Mudar um componente compartilhado arriscava mudar telas já aprovadas | A skill não dizia como estender componente em uso | Fase 5: a parte nova entra desligada por padrão e é ligada só nas instâncias da tela | fases.md (Fase 5) |
| 2026-12-21 | Na sessão do redesenho, a fala do dono em itens e as decisões de Depósitos ficaram só em notas da sessão, e erros se repetiram sem prova de consulta à memória | A skill mandava anotar a fala na etapa, mas não commitar na hora; a escrita esperava o gatilho 7; a consulta não tinha momento de correção nem de conferência antes da entrega | Fala do dono commitada na etapa na mesma resposta; escrita na hora (§7.9); consulta com os momentos "o dono corrige" e "antes de mostrar" (§7.8) | SKILL.md (Consulta e escrita na memória); fases.md (fases 8 e 9) |
