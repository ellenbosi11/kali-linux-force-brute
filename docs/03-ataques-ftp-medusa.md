# 03 — Força bruta em FTP com Medusa

O FTP é um bom ponto de partida para entender o Medusa porque a autenticação dele não esconde nada. É um protocolo antigo de transferência de arquivos, que opera por padrão na porta 21 e nasceu numa época em que criptografia não era preocupação — por isso, na forma tradicional, ele envia usuário, senha e dados em texto claro pela rede. Isso o torna vulnerável em duas frentes ao mesmo tempo: alguém pode adivinhar a senha por força bruta, ou simplesmente capturá-la observando o tráfego.

## Como o servidor responde

O login FTP acontece em dois passos, e o servidor diz exatamente o que está acontecendo a cada um:

```text
Cliente → USER joao
Servidor → 331 Please specify the password.
Cliente → PASS senha123
Servidor → 230 Login successful.      ← acertou
            ou
Servidor → 530 Login incorrect.       ← errou
```

O código `230` significa sucesso e o `530`, falha. Essa clareza é o que faz do FTP um alvo didático: a ferramenta não precisa interpretar texto nem adivinhar nada — ela lê o código de retorno e sabe de imediato se a senha funcionou. Compare isso com o que acontece numa [aplicação web](04-ataques-web-dvwa.md), onde essa informação não vem de bandeja, e fica claro por que cada protocolo exige uma estratégia diferente.

## Por que o Medusa

O Medusa é uma ferramenta de brute force de autenticação criada por Joe Mondloch. Três características explicam por que ela é usada: é **modular**, com um módulo separado para cada protocolo (`ftp`, `ssh`, `smbnt`, `http`...); é **paralela**, testando várias credenciais ao mesmo tempo por meio de threads; e é **flexível**, aceitando usuários e senhas tanto na linha de comando quanto a partir de arquivos.

O propósito dela, num contexto autorizado, não é "arrombar" o serviço e sim responder a uma pergunta de auditoria: as senhas em uso aqui resistiriam a um ataque de dicionário? Se o Medusa encontra uma credencial, ele não revelou uma genialidade do atacante — ele revelou uma senha fraca que precisa ser trocada. É assim que uma ferramenta ofensiva serve a um objetivo defensivo.

O combustível desse processo é a *wordlist*, o arquivo com as senhas candidatas. A eficácia do ataque está muito mais nela do que na ferramenta: uma lista boa, com senhas comuns e vazamentos reais, encontra senhas fracas rapidamente, enquanto nenhuma lista do mundo quebra uma senha longa e aleatória em tempo útil. Dedico um [documento à parte](../wordlists/README.md) só a isso.

## Montando o comando

Um uso típico contra um FTP de laboratório fica assim:

```bash
medusa -h 192.168.56.102 -u msfadmin -P wordlist.txt -M ftp -t 4 -f
```

Lendo da esquerda para a direita: `-h` aponta o host alvo; `-u` define um único nome de usuário a testar (seria `-U` se eu quisesse passar um arquivo com vários); `-P` indica o arquivo de senhas — e aqui vale a regra que vale para o resto da ferramenta, letra **maiúscula** significa "arquivo" e **minúscula** significa "valor único", então `-p senha` testaria uma senha só. O `-M ftp` escolhe o módulo do protocolo. O `-t 4` dispara quatro tentativas em paralelo, o que acelera o ataque ao custo de fazer mais barulho na rede. E o `-f` manda parar assim que uma credencial válida for achada para aquele host, em vez de continuar varrendo a lista inteira à toa.

Alguns ajustes aparecem o tempo todo na prática. Se o FTP não estiver na porta 21, `-n` define a porta. Para atacar vários hosts de uma vez, `-H` recebe um arquivo com os endereços, e aí `-F` (maiúsculo) faz a ferramenta parar no primeiro sucesso de qualquer um deles. A troca entre `-u`/`-U` e `-p`/`-P` é o que permite montar desde um teste pontual até um spraying, dependendo de onde está a lista.

## O que esperar — e como confirmar

O cenário mais instrutivo é o próprio Metasploitable 2, que traz o usuário `msfadmin` com senha igual ao nome de usuário. É o caso-livro de senha fraca: um dicionário mínimo já conteria `msfadmin` e o acerto seria quase imediato. Num serviço com senha forte e sem proteção, o Medusa simplesmente esgotaria a wordlist sem encontrar nada. E num serviço protegido — com limitação de tentativas, por exemplo —, as respostas começariam a demorar ou a ser recusadas, que é justamente o efeito que as [mitigações](06-mitigacoes.md) buscam.

Quando o Medusa aponta uma credencial, o passo natural é confirmá-la manualmente, porque uma ferramenta pode interpretar mal uma resposta atípica:

```bash
ftp 192.168.56.102
# informar o usuário e a senha encontrada quando solicitado
```

Se o login entra, a credencial é real e a conclusão é direta: aquela senha precisa sair de produção.

## O que o ataque expõe

Um FTP que cai para força bruta geralmente acumula vários problemas de uma vez. Há a senha fraca ou padrão, que foi o que permitiu a entrada. Há, quase sempre, a ausência de qualquer limite de tentativas, que foi o que deu tempo ao atacante. E há a questão estrutural do texto claro, que significa que mesmo sem adivinhar a senha alguém poderia tê-la capturado na rede. Dependendo das permissões da conta, o acesso ainda abre portas para ler arquivos sensíveis, enviar um arquivo malicioso ou reaproveitar a mesma senha em outros serviços.

A correção acompanha esses pontos: trocar senhas padrão e aplicar uma política de senhas fortes resolve a raiz; limitar tentativas (com algo como o `fail2ban`) tira a viabilidade do ataque; migrar para **SFTP** ou **FTPS** elimina o texto claro; e desativar o FTP quando ele não é essencial simplesmente remove o alvo. O [capítulo de mitigações](06-mitigacoes.md) junta tudo isso num raciocínio só.

---

Anterior: [02 — Ambiente](02-configuracao-ambiente.md) · Próximo: [04 — Autenticação web no DVWA](04-ataques-web-dvwa.md)
