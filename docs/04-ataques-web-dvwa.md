# 04 — Força bruta em autenticação web (DVWA)

No FTP, o servidor diz com todas as letras se o login deu certo. Na web, não. É essa diferença que torna o ataque a um formulário de login mais trabalhoso — e também mais interessante de estudar. Para praticar isso de forma legal, uso o **DVWA** (*Damn Vulnerable Web Application*), uma aplicação em PHP feita de propósito para ser insegura. O grande trunfo dela é permitir ajustar o nível de segurança do próprio código, o que deixa comparar, lado a lado, como o mesmo ataque se comporta contra uma aplicação desprotegida e contra uma bem feita.

## O problema de saber se acertou

Um formulário web manda usuário e senha por HTTP — via POST, normalmente, embora a página de brute force do DVWA use GET — e o servidor responde com uma página HTML. Não existe um código padronizado de "login falhou" como o `530` do FTP. A aplicação só devolve uma página, que num caso de erro pode conter a frase *"Username and/or password incorrect"* e, num caso de sucesso, algo como *"Welcome to the password protected area"*.

```text
GET /vulnerabilities/brute/?username=admin&password=senha&Login=Login
→ HTML com "Username and/or password incorrect."   (errou)
→ HTML com "Welcome to the password protected area" (acertou)
```

Isso muda a lógica da ferramenta. Em vez de ler um código, ela precisa procurar uma **assinatura** na resposta — um texto que só aparece quando o login falha (ou quando ele dá certo). O ataque, então, se resume a: descobrir o método e os campos do formulário, montar a requisição deixando usuário e senha como variáveis, e dizer à ferramenta qual trecho da resposta indica fracasso. A partir daí ela envia a wordlist e classifica cada página que volta.

## Um exemplo com o Hydra

A página de brute força do DVWA usa GET, o que combina bem com o módulo `http-get-form` do Hydra — uma ferramenta irmã do Medusa, também presente no Kali e especialmente boa para formulários web:

```bash
hydra 192.168.56.102 -l admin -P wordlist.txt \
  http-get-form "/dvwa/vulnerabilities/brute/:username=^USER^&password=^PASS^&Login=Login:Username and/or password incorrect.:H=Cookie: PHPSESSID=xxxx; security=low"
```

O `-l admin` fixa o usuário (seria `-L` para um arquivo de usuários) e o `-P` aponta a wordlist de senhas. O coração do comando é a string longa do `http-get-form`, dividida por dois-pontos em três partes. A primeira é o caminho da página. A segunda são os parâmetros enviados, onde `^USER^` e `^PASS^` são marcadores que o Hydra substitui pelo login e por cada senha testada. A terceira é a **condição de falha** — o texto `Username and/or password incorrect.`; sempre que ele aparecer na resposta, a tentativa falhou, e por eliminação o Hydra identifica o sucesso quando esse texto *não* aparece.

O trecho do cookie merece atenção porque é onde muita gente trava. O DVWA só processa aquela página se receber uma sessão já autenticada (`PHPSESSID`) e o cookie `security`, que define o nível ativo. Sem eles, a aplicação redireciona para o login e o ataque bate numa parede. Isso é uma lição por si só: aplicações web têm estado, e ignorar sessão e cookies é um erro comum de quem está começando. O Medusa resolveria o mesmo caso com o módulo `web-form`, com a mesma ideia por trás.

## Os níveis de segurança como aula de defesa

O DVWA tem quatro níveis, e passar por eles é quase um tutorial de como se defende um login. No **low** não há proteção nenhuma e o ataque acima funciona sem resistência. No **medium**, o código introduz um atraso artificial a cada falha — nada que impeça o ataque, mas o suficiente para torná-lo lento e mais detectável. No **high** entra um token anti-CSRF (`user_token`) que muda a cada requisição, então uma automação ingênua, que reenvia sempre o mesmo formulário, para de funcionar: a ferramenta passa a precisar extrair o token novo a cada tentativa. E o **impossible** junta as boas práticas de verdade — *prepared statements*, bloqueio temporário após várias falhas e o token — representando o código que você gostaria de ter em produção.

A sequência é instrutiva porque cada nível **acrescenta uma camada** e observa-se o custo do ataque subir degrau a degrau, do trivial ao inviável. É a demonstração prática de que segurança de login não é uma chave liga-desliga, e sim o empilhamento de obstáculos.

## Lendo um formulário com olhos de defensor

Depois de atacar, fica fácil reconhecer as defesas em qualquer formulário. Um campo oculto cujo valor muda a cada carregamento é um token anti-CSRF. Um CAPTCHA é um corte direto na automação. Respostas que ficam progressivamente mais lentas, ou uma mensagem de bloqueio depois de algumas tentativas, denunciam limitação de tentativas e bloqueio temporário. E uma mensagem de erro genérica — "credenciais inválidas", sem dizer se o problema foi o usuário ou a senha — é proteção contra enumeração de usuários, porque nega ao atacante a informação de quais contas existem.

Esses mecanismos funcionam melhor combinados. O CAPTCHA quebra o ataque em massa; a limitação de tentativas e o bloqueio temporário tornam a varredura lenta demais para valer a pena; a mensagem genérica esconde os alvos; e a autenticação multifator fecha a conta mesmo quando a senha certa é descoberta, já que ainda falta o segundo fator. Trato de cada uma dessas defesas com mais calma no [capítulo 06](06-mitigacoes.md).

---

Anterior: [03 — FTP com Medusa](03-ataques-ftp-medusa.md) · Próximo: [05 — Enumeração SMB](05-enumeracao-smb.md)
