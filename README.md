# Axioma Dev Flow

Skill de desenvolvimento da Academy Axioma para Codex e Claude Code. Organiza uma entrega em dez etapas, da definição do resultado à verificação após a integração.

Este é um processo original da Axioma **inspirado** no vídeo de Matheus Gomes fornecido por Yuri Damasceno em 27/11/2026. O vídeo descreve a abordagem, mas não disponibiliza o prompt nem o repositório prometidos. Este repositório não é oficial nem afiliado a Matheus Gomes.

## Instalação

No Mac ou Linux, instale no cliente que usa:

```sh
# Codex
git clone https://github.com/Oyuridamascenoo/axioma-dev-flow.git ~/.codex/skills/axioma-dev-flow

# Claude Code (se também for usá-lo, clone em uma pasta diferente)
git clone https://github.com/Oyuridamascenoo/axioma-dev-flow.git ~/.claude/skills/axioma-dev-flow
```

No Windows, copie a pasta que contém `SKILL.md` para `%USERPROFILE%\.codex\skills\axioma-dev-flow` ou `%USERPROFILE%\.claude\skills\axioma-dev-flow`. Reinicie o cliente se a skill não aparecer na sessão atual.

## Uso

Peça uma nova função ou correção relevante e mencione `$axioma-dev-flow` no Codex. No Claude Code, invoque a skill `axioma-dev-flow`. A skill exige evidências para testes, revisão, integração e produção, sem supor que PR, merge ou deploy já tenham ocorrido.

Leia [SKILL.md](SKILL.md) para o fluxo e seus limites. O comando `/autopilot` citado no vídeo não é instalado por este repositório.
