# 05 — Enumeração SMB e password spraying

Até aqui o estudo foi "escolher um usuário e testar senhas". O SMB muda o jogo porque, antes de tentar qualquer senha, costuma ser possível *perguntar ao próprio alvo* quais usuários existem — e, com essa lista na mão, o ataque mais inteligente deixa de ser força bruta tradicional e passa a ser password spraying.

## O que é o SMB e por que ele é um alvo valioso

O SMB (*Server Message Block*) é o protocolo de compartilhamento de arquivos e impressoras das redes Windows, também falado por sistemas Linux através do Samba. Ele opera nas portas 139 (NetBIOS) e 445 (SMB direto sobre TCP). Por ser a espinha dorsal de compartilhamento em ambientes corporativos, uma credencial SMB válida raramente dá acesso a "só uma pasta": ela costuma abrir documentos sensíveis e, com frequência, serve de trampolim para outras máquinas da rede. Historicamente, o abuso de SMB está por trás de episódios graves de disseminação de ransomware, o que dá a medida do risco.

A autenticação valida usuário e senha (ou um hash) contra a máquina ou contra um domínio. O ponto que torna o SMB peculiar é que, dependendo da configuração, ele aceita **sessões nulas** — conexões anônimas, sem credencial alguma — e essas sessões podem revelar informação. É exatamente essa brecha que transforma a enumeração numa etapa tão produtiva.

## Enumerar antes de atacar

Enumeração é a coleta de informação sobre o alvo: usuários, grupos, compartilhamentos, políticas de senha, versão do sistema. No contexto SMB, enumerar os usuários válidos é quase um pré-requisito, porque não dá para fazer spraying sem saber quais contas existem. E há uma relação direta entre quanto se descobre e quão eficiente fica o ataque seguinte — um ataque direcionado a nomes reais é incomparavelmente melhor do que chutar usuários no escuro.

O reconhecimento começa confirmando que o serviço está lá:

```bash
nmap -p 139,445 -sV 192.168.56.102
```

Com o serviço confirmado, os scripts NSE do Nmap já tiram bastante informação:

```bash
nmap --script smb-enum-users,smb-enum-shares,smb-os-discovery -p 445 192.168.56.102
```

Esses três scripts fazem o trabalho pesado: `smb-enum-users` tenta listar as contas, `smb-enum-shares` mostra os compartilhamentos disponíveis e `smb-os-discovery` identifica o sistema operacional do alvo. Para uma visão ainda mais completa, o **enum4linux** reúne tudo isso numa tacada só:

```bash
enum4linux -a 192.168.56.102
```

O `-a` roda todas as verificações — usuários, grupos, shares e políticas. Já o **smbclient** serve para olhar os compartilhamentos diretamente, e é aqui que a sessão nula aparece na prática:

```bash
smbclient -L //192.168.56.102 -N
```

O `-L` pede a lista de compartilhamentos e o `-N` tenta a conexão sem senha. Se isso funciona, o alvo está entregando informação a qualquer um — uma falha de configuração que a [seção de mitigações](06-mitigacoes.md) trata como prioridade.

## Password spraying na prática

Com uma lista de usuários em mãos, o spraying entra em cena. A ideia, como vimos na [introdução](01-introducao.md), é testar poucas senhas comuns contra muitos usuários, em vez do contrário. O motivo é puramente tático: martelar senhas num único usuário dispara o bloqueio por excesso de falhas, enquanto uma única senha espalhada por centenas de contas mantém cada uma com uma ou duas tentativas apenas — abaixo de qualquer limite de bloqueio, e muitas vezes perdida no meio do tráfego normal.

```text
Força bruta tradicional          Password spraying
─────────────────────            ─────────────────────
usuário: joao                    senha: Empresa@2024
  tenta senha1                     testa em joao
  tenta senha2                     testa em maria
  tenta senha3  → bloqueia         testa em ana   → 1 tentativa por conta
```

No Medusa, isso se traduz em inverter onde está o arquivo: a lista vai no usuário (`-U`), e a senha é única (`-p`):

```bash
medusa -h 192.168.56.102 -U usuarios.txt -p "Empresa@2024" -M smbnt -t 1 -F
```

O `-U` recebe o arquivo de usuários enumerados, o `-p` fixa a única senha testada — a assinatura do spraying —, e o `-M smbnt` seleciona o módulo SMB. O `-t 1` roda com uma só thread, de propósito: espaçar as tentativas reduz o barulho e imita melhor o comportamento discreto de um spraying real. O `-F` encerra no primeiro sucesso. Basta um usuário da lista ter escolhido `Empresa@2024` para o ataque vencer, e é por isso que o spraying assusta tanto em organizações grandes: ele não depende de quebrar ninguém em particular, só de que *alguém* tenha usado a senha óbvia.

## Onde isso se corrige

Os riscos que a enumeração e o spraying exploram têm resposta clara. Sessões nulas devem ser desabilitadas, para que o alvo pare de entregar a lista de usuários de graça. Versões antigas como o SMBv1 precisam sair de cena em favor do SMBv2/SMBv3 com assinatura, tanto por vulnerabilidades conhecidas quanto por segurança do protocolo. Senhas comuns e compartilhadas entre usuários são o que alimenta o spraying, então política de senhas fortes somada a MFA corta o problema pela raiz — com MFA, acertar a senha deixa de ser suficiente. E, como sempre, um serviço SMB que não precisa estar acessível deveria ser restringido por firewall ou segmentação de rede. O [capítulo seguinte](06-mitigacoes.md) amarra essas defesas num quadro único.

Vale repetir o óbvio: enumeração e spraying só são legítimos no seu laboratório ou com autorização formal por escrito. Apontar isso para uma rede de terceiros é crime, não estudo.

---

Anterior: [04 — Autenticação web no DVWA](04-ataques-web-dvwa.md) · Próximo: [06 — Mitigações](06-mitigacoes.md)
