# Correções — limpar-sessao

> Erros corrigidos que viraram regra. Registrado pelo `/skill-update` (fluxo F — `skill-update/playbook.md`, “Registrar correção”).
> Sem dado de cliente: descrever o padrão, não o produto. Mais recente em cima.

| Data | O que estava errado | Causa | Regra nova / ajuste | Onde na skill |
|------|--------------------|-------|---------------------|---------------|
| 2026-12-20 | O gatilho 7 (PR juntado) só reindexava docs e a descrição do PR | O agente entendeu "PRs mergeados" como reindexação; o dono queria a mesma fila da limpeza | O gatilho 7 roda o mesmo fluxo: resumo do contexto + fila de candidatos para o ok do dono, sem limpar no fim. Assim nada depende só do dono mandar limpar | SKILL.md (Papel, Trigger, passos 0 e 7); metodo-agentes.md §7.3 |
| 2026-12-20 | No gatilho 7 o agente releu a conversa inteira e pediu aprovação da fila | Fluxo copiado da limpeza | Gatilho 7 lê só desde o PR anterior e grava sem perguntar; avisa o que gravou | SKILL.md (passos 0 e 5, Leis); metodo-agentes.md §7.3, §7.5, §7.7 |
