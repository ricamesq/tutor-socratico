# Tutor socrático

Skill do Claude Code que ensina um assunto por perguntas: diagnóstico inicial, mapa de subhabilidades com níveis de 0 a 5, uma pergunta por vez, revisão espaçada e avaliação final. Feita para o vault de estudo (Segundo Cérebro) dos alunos da disciplina.

## Instalar

Abra o Claude Code na pasta do seu vault e cole esta mensagem no chat:

    Instale a skill tutor-socratico neste vault. Baixe, sem alterar nada, os arquivos
    https://raw.githubusercontent.com/ricamesq/tutor-socratico/5f43827f54e709f3d3e47e23bc76240f38c60a9f/SKILL.md e
    https://raw.githubusercontent.com/ricamesq/tutor-socratico/5f43827f54e709f3d3e47e23bc76240f38c60a9f/LICENSE.md.
    Confira o SHA-256 de cada um: SKILL.md deve ser a8edd15eb28860e7927f264b123c598314aa5fb0967f774ed921dd9e079f7fee
    e LICENSE.md deve ser 92cd3e89e1331afd684eef3d4e98c3e53259f572cc57667b63da223f61ecbc84; se algum não bater, pare e me avise.
    Se a pasta .claude/skills/tutor-socratico já existir, pare e me pergunte antes de substituir.
    Salve os dois arquivos nessa pasta e mostre a lista dos arquivos salvos.

Quando o Claude Code pedir permissão para baixar ou gravar, confira se o endereço é o desta página. Depois feche o Claude Code (/exit) e abra de novo. Para usar, peça com suas palavras ("me ensina LGPD na saúde") ou digite /tutor-socratico seguido do assunto.

Os endereços apontam para uma versão fixa (commit 5f43827). Uma versão nova terá endereço e hashes novos, publicados aqui.

## Limites

Os níveis servem ao estudo e não são nota nem certificação. Não use dado de paciente real. O tutor não executa código nem abre arquivos; material de estudo entra colado ou anexado na conversa.

## Origem e licença

Adaptação em português da skill socratic-tutor de [janestreet/agent_skills](https://github.com/janestreet/agent_skills), licença MIT (ver LICENSE.md).
