# 07 — O que ficou do estudo

Depois de percorrer FTP, web e SMB, a impressão que fica é que a força bruta é menos uma técnica e mais uma consequência: ela funciona onde encontra senha previsível e um sistema disposto a aceitar tentativas de sobra. O ataque em si é quase trivial — o que varia, e o que vale aprender, é como ele se adapta a cada protocolo e o que cada ambiente faz para resistir.

A comparação entre os três cenários foi o que mais ensinou, porque mostrou que o protocolo determina tanto o ataque quanto a defesa. O FTP entrega a resposta de autenticação de bandeja, com seus códigos `230` e `530`, e por isso serviu para entender o Medusa sem ruído. A autenticação web obrigou a mudar de abordagem: sem código padrão, foi preciso ensinar a ferramenta a ler o conteúdo da resposta e a lidar com sessão, cookies e tokens — e os níveis do DVWA funcionaram como uma pequena aula de como cada camada de proteção encarece o ataque. O SMB trouxe a dimensão que faltava, a da enumeração, e com ela o password spraying, que inverte a força bruta justamente para escapar dos bloqueios que o FTP e a web ensinaram a usar.

Essa ideia de que a enumeração vem antes do ataque foi uma das lições mais úteis. Conhecer usuários, serviços e versões transforma um chute no escuro num ataque direcionado, e o reflexo disso na defesa é imediato: reduzir a informação exposta — mensagens genéricas, nada de sessões nulas, serviços desnecessários desligados — tira do atacante o mapa de que ele precisa.

Ficou claro também que ferramentas como Medusa, Hydra, Nmap e enum4linux não são boas nem más por si. No lugar certo, com autorização, elas são instrumentos de auditoria que respondem a uma pergunta honesta: minhas senhas e meus serviços aguentariam um atacante de verdade? Tudo isso, porém, só vale porque aconteceu dentro de uma rede isolada. A separação entre atacante e alvo e a ausência de rota para a internet não são formalidade — são o que separa o exercício do crime, e essa fronteira é tão técnica quanto ética.

No fim, estudar o ataque valeu pela defesa. As medidas que reuni no [capítulo anterior](06-mitigacoes.md) convergem para uma frase só: a melhor proteção contra força bruta é tornar cada tentativa cara e cada acerto inútil. Senha forte e verificada contra vazamentos encarece as tentativas; limitação, bloqueio e monitoramento reduzem quantas delas são possíveis; e a MFA garante que, mesmo quando a senha cai, a conta não cai junto. É a soma disso — comportamento do usuário de um lado, controles de plataforma do outro — que faz a força bruta, essa técnica tão antiga, deixar de compensar.

---

Anterior: [06 — Mitigações](06-mitigacoes.md) · [Voltar ao início](../README.md)
