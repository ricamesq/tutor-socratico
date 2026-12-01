# Tutor socrático

Skill do Claude (app para computador, aba Code) que ensina um assunto por perguntas: diagnóstico inicial, mapa de subhabilidades com níveis de 0 a 5, uma pergunta por vez, revisão espaçada e avaliação final. Feita para o vault de estudo (Segundo Cérebro) dos alunos da disciplina.

## Instalar

No app do Claude para computador, abra a aba Code, comece uma sessão nova com a pasta do seu vault como pasta de trabalho e cole esta mensagem no chat:

    Instale a skill tutor-socratico neste vault. Baixe, sem alterar nada, os arquivos
    https://raw.githubusercontent.com/ricamesq/tutor-socratico/e22ffbc60365510a066b893f0d020ed40b888041/SKILL.md e
    https://raw.githubusercontent.com/ricamesq/tutor-socratico/e22ffbc60365510a066b893f0d020ed40b888041/LICENSE.md.
    Confira o SHA-256 de cada um: SKILL.md deve ser 83120df955a7b3276b1c8f6c491112034f0962ce318c37c6075e9a46e0dfbcc9
    e LICENSE.md deve ser 92cd3e89e1331afd684eef3d4e98c3e53259f572cc57667b63da223f61ecbc84; se algum não bater, pare e me avise.
    Se a pasta .claude/skills/tutor-socratico já existir, pare e me pergunte antes de substituir.
    Salve os dois arquivos nessa pasta e mostre a lista dos arquivos salvos.

Quando o app pedir permissão para baixar ou gravar, confira se o endereço é o desta página e permita. Depois comece uma sessão nova na mesma pasta: a skill vale nas sessões abertas depois da instalação. Para usar, peça com suas palavras ("me ensina LGPD na saúde") ou digite /tutor-socratico seguido do assunto.

Os endereços apontam para uma versão fixa (commit e22ffbc). Uma versão nova terá endereço e hashes novos, publicados aqui.

## Limites

Os níveis servem ao estudo e não são nota nem certificação. Não use dado de paciente real. O tutor não executa código nem abre arquivos; material de estudo entra colado ou anexado na conversa, e exercício usa só dado inventado.

## Origem e licença

Adaptação em português da skill socratic-tutor de [janestreet/agent_skills](https://github.com/janestreet/agent_skills), licença MIT (ver LICENSE.md).
