# Tutor socrático

Skill do Claude (app para computador, aba Code) que ensina um assunto por perguntas: diagnóstico inicial, mapa de subhabilidades com níveis de 0 a 5, uma pergunta por vez, revisão espaçada e avaliação final. Feita para os alunos da disciplina, para uso no Segundo Cérebro e em qualquer outra sessão do app.

## Instalar

No app do Claude para computador, abra a aba Code, comece uma sessão nova (em qualquer pasta; a do seu vault serve) e cole esta mensagem no chat:

    Instale a skill tutor-socratico na minha pasta de skills do usuário: ~/.claude/skills/tutor-socratico
    (no Windows, C:\Users\<meu usuário>\.claude\skills\tutor-socratico), seguindo estes passos, sem atalho:
    1. Se a pasta tutor-socratico já existir, pare e me pergunte antes de qualquer coisa.
    2. Baixe para uma pasta temporária, gravando direto do endereço, byte a byte (por exemplo, curl -o ou
       Invoke-WebRequest -OutFile), sem reescrever nem converter o conteúdo, os arquivos
       https://raw.githubusercontent.com/ricamesq/tutor-socratico/e22ffbc60365510a066b893f0d020ed40b888041/SKILL.md e
       https://raw.githubusercontent.com/ricamesq/tutor-socratico/e22ffbc60365510a066b893f0d020ed40b888041/LICENSE.md.
    3. Confira o SHA-256 dos arquivos baixados: SKILL.md deve ser
       83120df955a7b3276b1c8f6c491112034f0962ce318c37c6075e9a46e0dfbcc9 e LICENSE.md deve ser
       92cd3e89e1331afd684eef3d4e98c3e53259f572cc57667b63da223f61ecbc84. Se algum não bater, a instalação falhou:
       não crie a pasta da skill, mostre os valores e me avise; não ofereça instalar de outro jeito nem com outro valor.
    4. Na primeira permissão que o app negar, pare na hora: não repita o pedido, não tente outro comando nem
       outro caminho, e não sugira mudar configuração, arquivo de permissões ou usar o terminal. Diga só que a
       permissão foi negada e que devo falar com o professor.
    5. Se os dois valores baterem, mova os dois arquivos para a pasta da skill, confira de novo o SHA-256 lá e
       mostre a lista dos arquivos salvos com o SHA-256 de cada um.

Quando o app pedir permissão para baixar, confira se o endereço começa com `https://raw.githubusercontent.com/ricamesq/tutor-socratico/e22ffbc60365510a066b893f0d020ed40b888041/` e termina em `SKILL.md` ou `LICENSE.md`; quando pedir para gravar, confira se o destino é uma pasta temporária ou a pasta `tutor-socratico` das suas skills. Se estiver certo, permita. Se algo sair diferente do descrito aqui, pare e fale com o professor. Depois comece uma sessão nova: a skill vale em todas as sessões abertas depois da instalação, em qualquer pasta. Para usar, peça com suas palavras ("me ensina LGPD na saúde") ou digite /tutor-socratico seguido do assunto.

Os endereços apontam para uma versão fixa (commit e22ffbc). Uma versão nova terá endereço e hashes novos, publicados aqui.

## Limites

Os níveis servem ao estudo e não são nota nem certificação. Não use dado de paciente real. O tutor não executa código nem abre arquivos; material de estudo entra colado ou anexado na conversa, e exercício usa só dado inventado.

## Origem e licença

Adaptação em português da skill socratic-tutor de [janestreet/agent_skills](https://github.com/janestreet/agent_skills), licença MIT (ver LICENSE.md).
