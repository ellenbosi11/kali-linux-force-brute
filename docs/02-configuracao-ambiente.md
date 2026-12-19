# 02 — O ambiente de laboratório

Antes de qualquer tentativa de ataque, é preciso ter onde praticar sem causar dano nem cometer ilegalidade. A montagem clássica para estudar força bruta é enxuta: uma máquina atacante, uma ou mais máquinas-alvo propositalmente vulneráveis, e uma rede fechada que conecta só elas. Tudo roda sobre um virtualizador no próprio computador.


O **Kali Linux** é a máquina de onde partem as tentativas: ele já vem com Medusa, Nmap, Hydra e praticamente tudo o que se usa num estudo desses. O **Metasploitable 2** é uma VM mantida pela Rapid7 que foi deliberadamente deixada insegura — serviços antigos, senhas padrão, configurações frouxas — exatamente para servir de alvo. O **DVWA** é uma aplicação web vulnerável que uso no [capítulo 04](04-ataques-web-dvwa.md); ele pode rodar dentro do próprio Metasploitable ou numa instância separada. E o **VirtualBox** amarra as peças, criando a rede virtual que as isola.

## O isolamento não é detalhe

Insistir na rede **host-only** tem três razões concretas, não burocracia. A primeira é legal: brute force só é legítimo contra o que é seu ou autorizado, e uma rede sem rota externa garante que nenhum pacote de ataque escape para um sistema de terceiros. A segunda é de autopreservação do laboratório — uma máquina como o Metasploitable 2, se exposta à internet, é comprometida por bots em questão de minutos, e aí você estaria estudando o ataque de outra pessoa. A terceira é proteger o seu próprio computador: mantendo o alvo vulnerável numa rede fechada, ele não vira ponte para a sua máquina real nem para a rede de casa.

Na prática, isso significa nunca usar os modos "bridge" ou "NAT com acesso à internet" para o alvo. O host-only cria um adaptador virtual privado onde as VMs enxergam umas às outras e o host, recebendo IPs de uma mesma faixa (algo como `192.168.56.0/24`), mas sem saída para fora.

## Descobrir quem é quem na rede

Com as duas VMs no mesmo adaptador host-only, a comunicação entre elas é questão de estarem na mesma sub-rede. Para saber o endereço do próprio Kali, `ip addr show` (ou o mais curto `hostname -I`) resolve. O endereço do alvo raramente é conhecido de antemão, então o caminho é varrer a rede com o Nmap:

```bash
nmap -sn 192.168.56.0/24
```

O `-sn` faz um *ping scan*: ele só procura hosts vivos, sem escanear portas, o que é rápido e suficiente para localizar o alvo. Uma vez que o IP aparece, dá para olhar o que está rodando nele:

```bash
nmap -sV -p 21,139,445,80 192.168.56.102
```

Aqui o `-sV` tenta identificar a versão de cada serviço, e o `-p` limita a varredura às portas que interessam no estudo — FTP na 21, SMB na 139 e 445, HTTP na 80. Esse reconhecimento inicial é o embrião da **enumeração**, que o [capítulo 05](05-enumeracao-smb.md) leva bem mais longe. Ninguém ataca às cegas: primeiro se descobre o que existe, depois se decide onde insistir.

## Confirmando o Medusa

No Kali o Medusa já está instalado, então a questão é só confirmar a versão e ver quais módulos estão disponíveis — afinal, é o módulo que determina contra qual protocolo a ferramenta sabe falar:

```bash
medusa -V      # versão instalada
medusa -d      # lista os módulos: ftp, http, smbnt, ssh, ...
```

A saída do `-d` costuma incluir `ftp`, `http`, `web-form`, `smbnt`, `ssh` e vários outros. São esses nomes que aparecem depois na opção `-M` dos comandos. Em outra distribuição que não trouxesse o Medusa de fábrica, ele estaria a um `apt install medusa` de distância — mas no Kali isso não é necessário.

---

Anterior: [01 — Introdução](01-introducao.md) · Próximo: [03 — FTP com Medusa](03-ataques-ftp-medusa.md)
