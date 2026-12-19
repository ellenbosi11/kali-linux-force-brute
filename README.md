# Laboratório de Força Bruta — Kali Linux e Medusa

Este repositório reúne minhas anotações de estudo sobre ataques de força bruta: como eles funcionam na prática, contra quais serviços costumam ser usados e, principalmente, o que torna um sistema resistente a eles. O projeto nasceu de um desafio da [DIO](https://www.dio.me/), mas acabou virando um material de referência que eu mesmo consulto.

A proposta é teórica e demonstrativa. Os comandos aqui servem para entender *como* cada ferramenta pensa — quais perguntas ela faz ao serviço, como interpreta as respostas — e devem ser executados apenas em laboratório próprio ou em sistemas com autorização formal. No Brasil, acessar sistemas de terceiros sem permissão é crime (Lei nº 12.737/2012 e Lei nº 14.155/2021), então todo o cenário descrito aqui vive dentro de uma rede isolada.

## Por que estudar o ataque para defender

Força bruta é uma das técnicas mais antigas que existem e continua funcionando por um motivo simples: muita gente usa senha fraca e muitos serviços aceitam tentativas sem limite. Entender a mecânica do ataque — o ritmo das tentativas, como a ferramenta distingue acerto de erro, onde ela trava — é o que permite desenhar defesas que realmente atrapalham o atacante, em vez de controles que só existem no papel.

O estudo passa por três superfícies bem diferentes entre si, justamente para mostrar que o protocolo muda tudo:

- **FTP**, onde a autenticação é direta e a resposta do servidor é explícita;
- **aplicações web** (usando o DVWA), onde não existe um "código de erro" padrão e é preciso ler o conteúdo da resposta;
- **SMB**, onde a enumeração de usuários abre caminho para o *password spraying*.

## Ferramentas envolvidas

O ambiente é montado em torno do **Kali Linux** como máquina atacante, com o **Metasploitable 2** e o **DVWA** fazendo o papel de alvos propositalmente vulneráveis. O **Medusa** é a estrela do estudo de brute force; o **Nmap** aparece sempre que preciso descobrir hosts e serviços antes de qualquer tentativa; e o **VirtualBox** amarra tudo numa rede host-only sem saída para a internet.

## Organização

Os capítulos foram escritos para serem lidos em sequência — cada um retoma algo do anterior:

- [01 — Introdução](docs/01-introducao.md): o que é força bruta e suas variações.
- [02 — Ambiente](docs/02-configuracao-ambiente.md): como o laboratório é estruturado e por quê.
- [03 — FTP com Medusa](docs/03-ataques-ftp-medusa.md): o caso mais direto, bom para entender a ferramenta.
- [04 — Autenticação web no DVWA](docs/04-ataques-web-dvwa.md): o que muda quando o alvo é um formulário.
- [05 — Enumeração SMB e password spraying](docs/05-enumeracao-smb.md): coletar informação antes de atacar.
- [06 — Mitigações](docs/06-mitigacoes.md): como quebrar a viabilidade do ataque.
- [07 — Conclusão](docs/07-conclusao.md): o que ficou do estudo.
- [wordlists/](wordlists/README.md): o papel das listas de senhas.

## Referências que usei

- [Documentação do Kali Linux](https://www.kali.org/docs/) e a [página do Medusa no Kali Tools](https://www.kali.org/tools/medusa/)
- [Medusa no GitHub](https://github.com/jmk-foofus/medusa)
- [Metasploitable 2 (Rapid7)](https://docs.rapid7.com/metasploit/metasploitable-2/) e [DVWA](https://github.com/digininja/DVWA)
- [Manual do Nmap](https://nmap.org/book/man.html)
- [OWASP — Blocking Brute Force Attacks](https://owasp.org/www-community/controls/Blocking_Brute_Force_Attacks) e [NIST SP 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html)
