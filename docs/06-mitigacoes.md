# 06 — Como inviabilizar a força bruta

Se os capítulos anteriores mostraram do que a força bruta precisa para dar certo — senha previsível, tentativas ilimitadas, informação exposta e serviços esquecidos no ar —, defender-se é essencialmente negar cada uma dessas condições. Nenhuma medida isolada resolve o problema; a ideia é empilhar camadas, de modo que a falha de uma seja coberta por outra. É mais fácil organizar essas camadas por aquilo que elas atacam: a qualidade da senha, os limites da plataforma, a visibilidade sobre o que está acontecendo e o tamanho da superfície exposta.

## Tornar a senha um alvo ruim

Tudo começa pela senha, porque é ela que o ataque tenta adivinhar. Uma boa política hoje, na linha do que o NIST recomenda, prioriza **comprimento** sobre as velhas regras de complexidade — pelo menos doze caracteres, com incentivo a frases-senha e a gerenciadores de senha. Mais importante do que exigir símbolos é **barrar senhas já conhecidas**: verificar cada senha nova contra listas de vazamentos e senhas comuns impede que o usuário escolha justamente aquilo que está em toda wordlist. Exigências artificiais costumam sair pela culatra, empurrando as pessoas para padrões óbvios como `Senha@123`, que são previsíveis apesar de "complexos".

Por mais forte que seja a senha, ela ainda pode vazar — e é aí que entra a **autenticação multifator**. A MFA é provavelmente a defesa mais eficaz contra força bruta e spraying porque muda o resultado do ataque: mesmo que o Medusa acerte a senha, falta o segundo fator, e a conta continua fechada. Ela transforma um comprometimento de senha num quase nada.

## Limitar o que a plataforma aceita

Senha boa resolve metade; a outra metade é o sistema parar de aceitar tentativas infinitas. A **limitação de tentativas** (*rate limiting*) restringe quantos logins um usuário ou IP pode tentar numa janela de tempo. O efeito é brutal sobre a viabilidade: em vez de milhares de tentativas por segundo, o atacante fica preso a algumas por minuto, e o ataque de dicionário deixa de caber em tempo útil. No Linux, o `fail2ban` implementa isso lendo os logs e banindo os IPs que insistem.

Complementar a isso está o **bloqueio temporário de contas** depois de um número de falhas consecutivas. Ele corta o ataque concentrado num usuário, mas tem um efeito colateral que precisa de cuidado: um atacante pode disparar bloqueios de propósito para causar negação de serviço contra usuários legítimos. Por isso o bloqueio costuma andar junto do rate limiting por IP e da MFA, em vez de ser usado sozinho. Vale notar que é exatamente essa combinação — limite, atraso e bloqueio — que diferencia o nível `impossible` do DVWA dos demais, como vimos no [capítulo 04](04-ataques-web-dvwa.md).

## Enxergar o ataque acontecendo

Controles que ninguém observa falham em silêncio. **Centralizar e analisar os logs** de autenticação é o que permite notar o padrão de um ataque — rajadas de falhas, origens estranhas, horários atípicos. Mas log parado não defende: é preciso **transformar esses sinais em alertas**. Uma rajada de falhas num usuário aponta força bruta clássica; uma mesma senha testada em muitas contas diferentes é a assinatura de um password spraying, e geralmente passaria despercebida sem monitoramento dedicado, porque cada conta sofre poucas tentativas. Detectar cedo encurta a distância entre o início do ataque e a reação.

Ainda no campo da informação, há a **proteção contra enumeração de usuários**, que é negar ao atacante o mapa dos alvos. Na prática, isso significa mensagens de erro genéricas que não revelam se foi o usuário ou a senha que errou, tempos de resposta uniformes para contas válidas e inválidas, e o fim das sessões nulas no SMB. Sem saber quais contas existem, o spraying perde o chão, já que ele depende justamente de uma lista de usuários reais.

## Diminuir o que pode ser atacado

A última camada é a mais simples de enunciar e a mais esquecida: quanto menos coisa exposta, menos há para atacar. **Serviços desnecessários devem ser desligados** — FTP e SMBv1 vivem ativos em máquinas que não os usam, cada um sendo uma porta a mais. E o que precisa continuar no ar deve falar **protocolos seguros**: SFTP ou FTPS no lugar do FTP, SSH no lugar do Telnet, HTTPS no lugar do HTTP, SMBv3 com assinatura no lugar do SMBv1. Isso não impede o brute force diretamente, mas elimina o risco paralelo de a senha ser capturada em texto claro na rede — algo que, no caso do FTP, seria tão fácil quanto adivinhá-la.

Fechando o conjunto está o **princípio do menor privilégio**, que não evita o ataque mas limita o estrago. Se a conta eventualmente comprometida só tinha as permissões estritamente necessárias, o atacante ganha pouco e o movimento lateral fica contido. É o outro lado da distinção entre autenticação e autorização lá da [introdução](01-introducao.md): já que não se pode garantir que a autenticação nunca caia, limita-se o que a autorização concede.

## O raciocínio em uma olhada

Essas defesas fazem mais sentido quando ligadas às fraquezas que elas respondem:

| Fraqueza explorada | Defesa principal |
|---|---|
| Senha previsível | Política de senhas fortes + MFA |
| Tentativas ilimitadas | Rate limiting + bloqueio temporário |
| Erros que revelam contas válidas | Mensagens genéricas, sem sessão nula |
| Senhas comuns na organização | MFA + detecção de spraying |
| Credencial trafegando em texto claro | Protocolos seguros (SFTP, HTTPS, SMBv3) |
| Serviços legados no ar | Desativação + segmentação de rede |
| Ataque invisível | Monitoramento e alertas |

A leitura que fica é que segurança de autenticação é responsabilidade dividida: parte vem do comportamento do usuário, com senhas fortes, e parte vem da plataforma, que precisa tornar cada tentativa cara e cada acerto, por si só, insuficiente.

---

Anterior: [05 — Enumeração SMB](05-enumeracao-smb.md) · Próximo: [07 — Conclusão](07-conclusao.md)
