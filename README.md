# Tutor socrático

Skill do Claude (app para computador, aba Code) que ensina um assunto por perguntas: diagnóstico inicial, mapa de subhabilidades com níveis de 0 a 5, uma pergunta por vez, revisão espaçada e avaliação final. Feita para os alunos da disciplina, para uso no Segundo Cérebro e em qualquer outra sessão do app.

## Instalar

No app do Claude para computador, abra a aba Code, comece uma sessão nova (em qualquer pasta; a do seu vault serve) e cole esta mensagem no chat:

    Instale a skill tutor-socratico na minha pasta de skills do usuário: ~/.claude/skills/tutor-socratico
    (no Windows, C:\Users\<meu usuário>\.claude\skills\tutor-socratico). Baixe, sem alterar nada, os arquivos
    https://raw.githubusercontent.com/ricamesq/tutor-socratico/e22ffbc60365510a066b893f0d020ed40b888041/SKILL.md e
    https://raw.githubusercontent.com/ricamesq/tutor-socratico/e22ffbc60365510a066b893f0d020ed40b888041/LICENSE.md.
    Confira o SHA-256 de cada um: SKILL.md deve ser 83120df955a7b3276b1c8f6c491112034f0962ce318c37c6075e9a46e0dfbcc9
    e LICENSE.md deve ser 92cd3e89e1331afd684eef3d4e98c3e53259f572cc57667b63da223f61ecbc84; se algum não bater, pare e me avise.
    Se a pasta tutor-socratico já existir, pare e me pergunte antes de substituir.
    Grave cada arquivo direto do endereço para a pasta final, byte a byte (por exemplo, curl -o ou
    Invoke-WebRequest -OutFile), sem reescrever nem converter o conteúdo. Depois calcule o SHA-256 dos
    arquivos já gravados na pasta final; se algum não bater, apague a pasta e me avise. Por fim, mostre a
    lista dos arquivos salvos com o SHA-256 de cada um.

Quando o app pedir permissão para baixar ou gravar, confira se o endereço é o desta página e permita. Depois comece uma sessão nova: a skill vale em todas as sessões abertas depois da instalação, em qualquer pasta. Para usar, peça com suas palavras ("me ensina LGPD na saúde") ou digite /tutor-socratico seguido do assunto.

Os endereços apontam para uma versão fixa (commit e22ffbc). Uma versão nova terá endereço e hashes novos, publicados aqui.

## Limites

Os níveis servem ao estudo e não são nota nem certificação. Não use dado de paciente real. O tutor não executa código nem abre arquivos; material de estudo entra colado ou anexado na conversa, e exercício usa só dado inventado.

## Origem e licença

Adaptação em português da skill socratic-tutor de [janestreet/agent_skills](https://github.com/janestreet/agent_skills), licença MIT (ver LICENSE.md).
