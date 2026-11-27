---
name: axioma-dev-flow
description: Executar desenvolvimento de funções da Academy Axioma com escopo, isolamento Git, testes pertinentes, revisões, publicação e registro de evidências. Use em novas funções, correções relevantes e entregas entre Codex e Claude Code; não use para perguntas ou edições triviais.
---

# Fluxo de desenvolvimento Axioma

Esta é uma adaptação operacional do processo descrito por Matheus Gomes no vídeo fornecido por Yuri em 27/11/2026. O vídeo cita dez etapas, mas não fornece o prompt, o repositório nem uma especificação exata delas. As etapas abaixo são nossa implementação, não uma cópia oficial. Invoque com `$axioma-dev-flow` no Codex ou como skill `axioma-dev-flow` no Claude Code.

## Regra central

Prossiga até um resultado verificável, respeitando o escopo e as autorizações da tarefa. Não declare uma etapa concluída só porque um comando terminou. Registre evidência concreta e pendências. Em trabalho pequeno, agrupe etapas sem criar cerimônia desnecessária; em código sensível, aprofunde a revisão.

## Dez etapas

1. **Entender.** Escreva em poucas linhas o resultado esperado, quem usa, limites e critérios de aceite. Verifique as regras do `AGENTS.md` e a situação real do produto. Pergunte apenas pelo que não é possível inferir ou executar com segurança.
2. **Isolar.** Leia `git status --short`, branch, remoto e arquivos concorrentes. Preserve alterações alheias. Para mudanças amplas, crie branch ou worktree isolada a partir de base conhecida; se isso não for seguro em um worktree compartilhado, trabalhe em arquivos próprios e registre a limitação.
3. **Explorar opções.** Considere o caminho mais simples que satisfaz os critérios e uma alternativa relevante. Escolha com base em código existente, custo de manutenção, segurança e experiência do usuário; evite introduzir infraestrutura sem necessidade.
4. **Planejar.** Divida a implementação em passos pequenos com arquivos, dados, migrações, testes e impacto público. Para Academy Axioma, confira separação da antiga página de captura, papéis/permissões, cursos privados e o registro de divulgação exigido por `AGENTS.md`.
5. **Preparar verificação.** Defina como provar o comportamento. Escreva teste antes do código quando houver regra de negócio, regressão, autorização ou fluxo importante; para ajuste visual simples, faça inspeção real. Não crie testes que apenas espelham o código.
6. **Implementar.** Faça incrementos pequenos, preserve interfaces existentes e execute a verificação pertinente a cada incremento. Não misture refatoração ampla com a função solicitada. Não exponha segredos nem dados reais em fixtures ou logs.
7. **Validar localmente.** Rode TypeScript, build e testes pertinentes conforme `AGENTS.md`; teste o fluxo afetado no navegador ou Worker local quando aplicável. Registre comandos, resultados e limites. Falha de teste ou build impede alegar conclusão.
8. **Revisar o diff.** Faça revisão crítica de comportamento, segurança, dados, UX móvel, acessibilidade e textos públicos conforme o risco. Corrija achados e repita a verificação. Use ciclos adicionais quando houver achados reais; o vídeo menciona 3–5 ciclos, mas não faça rodadas vazias para atingir um número.
9. **Integrar e publicar.** Se houver remoto e PR, abra a PR com escopo, evidências e riscos; revise o diff da PR e comentários, corrija achados e só então faça merge conforme a autorização vigente. O vídeo menciona 2–3 revisões na PR. Se não houver remoto, marque PR/merge como não aplicável e entregue o diff verificável. Deploy e mudança de dados exigem as verificações do projeto; não suponha que PR, merge, deploy e resultado em produção são a mesma coisa.
10. **Verificar e limpar.** Após integração, confirme a versão e o comportamento no destino real. Registre links, testes, data e pendências no documento de execução do projeto. Só remova branch/worktree quando não contiver trabalho não integrado e o caminho absoluto tiver sido conferido. Nunca limpe o worktree compartilhado para forçar um estado verde.

## Registro de passagem

Ao terminar ou transferir para outro agente, entregue: objetivo; base/branch; arquivos alterados; critérios de aceite; testes e resultados; status de PR, merge e deploy separados; URLs verificadas; riscos e próxima ação. Use `feito`, `verificado`, `pendente` e `não aplicável` com precisão. Não inclua senhas, tokens ou dados de alunos.

## Limites de automação

- Não invente um remoto Git, PR ou permissão de merge. Quando ausentes, avance nas demais etapas e documente o bloqueio específico.
- Não ative pagamentos ou mude dados de produção só porque a etapa de integração chegou; siga as decisões comerciais e as regras do repositório.
- O fluxo é aplicável a Codex e Claude Code. O comando `/autopilot` citado no vídeo é apenas um exemplo: esta skill não o instala automaticamente nem pressupõe que exista.
