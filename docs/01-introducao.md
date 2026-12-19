# 01 — Introdução aos ataques de força bruta

Força bruta é, no fundo, adivinhação automatizada. A ideia é tentar credenciais repetidamente até acertar, e ela funciona sempre que duas coisas acontecem ao mesmo tempo: a senha é previsível e o serviço aceita tentativas suficientes para que o atacante chegue até ela. Se qualquer um desses dois pilares cai — a senha vira imprevisível, ou o sistema para de aceitar palpites —, o ataque deixa de ser viável. Essa tensão entre "senha boa" e "sistema que limita tentativas" é o fio condutor de todo este material.

## O ciclo de tentativas

Por mais variações que existam, o processo é sempre o mesmo loop. O atacante escolhe um serviço que pede autenticação (FTP, SSH, HTTP, SMB), define um ou mais nomes de usuário e aponta uma lista de senhas candidatas. A ferramenta então envia cada combinação usuário + senha e observa a resposta do serviço: aceitou ou recusou? Se recusou, segue para a próxima senha; se aceitou, registra a credencial e, normalmente, para por ali.

O detalhe que separa um ataque fácil de um difícil está na resposta. Em protocolos como o FTP, o servidor devolve um código claro para sucesso e outro para falha, e a ferramenta sabe na hora que acertou. Já numa aplicação web não existe esse código: o servidor só manda de volta uma página HTML, e cabe ao atacante dizer à ferramenta qual trecho daquela página significa "errou". Esse contraste é o que torna os capítulos de [FTP](03-ataques-ftp-medusa.md) e [web](04-ataques-web-dvwa.md) tão diferentes na prática.

## Três sabores do mesmo ataque

As pessoas costumam usar "força bruta" como se fosse uma coisa só, mas na prática há três abordagens com comportamentos bem distintos.

A **força bruta tradicional** testa todas as combinações possíveis de caracteres — `aaaa`, `aaab`, `aaac` e assim por diante. Ela sempre encontra a senha, em teoria, mas o custo cresce tão rápido com o comprimento que, para senhas longas, o tempo necessário se mede em séculos. É mais um conceito-limite do que uma técnica do dia a dia.

O **ataque de dicionário** é o que realmente se usa. Em vez de gerar tudo, ele parte de uma lista pronta de senhas comuns — a _wordlist_ — e testa só aquilo que tem chance real de estar em uso. É rápido e cruel contra senhas previsíveis, e é o modo de operação padrão de ferramentas como o Medusa.

O **password spraying** inverte a lógica. Em vez de martelar muitas senhas contra um usuário, ele testa poucas senhas comuns contra muitos usuários. A diferença parece sutil, mas é decisiva: concentrar tentativas numa única conta dispara o bloqueio por excesso de falhas, enquanto espalhar uma senha por centenas de contas mantém cada uma abaixo desse limite. Por isso o spraying é tão associado a ambientes corporativos, onde basta um funcionário usar `Empresa@2024` para o ataque dar certo sem levantar alarme. Aprofundo esse ponto no [capítulo sobre SMB](05-enumeracao-smb.md).

Para fixar a diferença, pense numa senha como `Primavera2024`. A força bruta pura levaria muito tempo até montar essa sequência caractere por caractere. Um dicionário com senhas sazonais a encontraria quase imediatamente. E o spraying nem se importa com _qual_ usuário a tem — ele aposta que, numa lista grande o suficiente, alguém a escolheu.

## Por que senha fraca é o problema de verdade

Uma senha é fraca quando é previsível, e previsibilidade tem muitas formas: palavras de dicionário (`senha`, `admin`), sequências de teclado (`qwerty`), dados pessoais, o nome da empresa com o ano atual, ou qualquer senha curta. O problema é matemático. Uma senha de seis dígitos numéricos tem um milhão de combinações, o que um serviço rápido cobre em minutos. Cada caractere a mais, e cada caractere realmente aleatório, multiplica o espaço de busca — e é por isso que comprimento costuma proteger mais do que a famosa exigência de "um símbolo e um número". Um pequeno aumento no tamanho da senha vale mais, em segurança, do que regras de complexidade que só empurram as pessoas para padrões óbvios como `Senha@123`.

## Autenticar não é autorizar

Vale separar dois conceitos que vivem juntos mas não são a mesma coisa. **Autenticação** responde "quem é você?" — é a verificação da identidade, e é exatamente essa etapa que a força bruta ataca. **Autorização** responde "o que você pode fazer?" — são as permissões concedidas depois que a identidade já foi aceita.

A ordem importa: o sistema autentica primeiro e autoriza depois. Quando um ataque de força bruta tem sucesso, ele quebra a autenticação, e o atacante passa a herdar toda a autorização daquela conta. É por isso que o **menor privilégio** (que retomo nas [mitigações](06-mitigacoes.md)) faz tanta diferença: se a conta comprometida mal tinha permissões, o estrago fica contido mesmo com a senha nas mãos erradas.

## O papel dos testes

Tudo isso só vira conhecimento útil quando reproduzido num teste controlado. Um teste de intrusão autorizado usa as mesmas técnicas de um atacante real, mas com um objetivo invertido: encontrar as senhas fracas e os serviços expostos antes que outra pessoa o faça, e verificar se os controles de defesa — bloqueio, MFA, monitoramento — de fato funcionam quando são postos à prova. A diferença entre esse exercício legítimo e um ato ilícito é inteiramente o **escopo**: por isso o próximo capítulo começa justamente pelo ambiente isolado onde tudo isso pode acontecer com segurança.

---

Próximo: [02 — Configuração do ambiente](02-configuracao-ambiente.md)
