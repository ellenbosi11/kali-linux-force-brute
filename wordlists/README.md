# Wordlists

Uma wordlist é a coisa mais simples do mundo: um arquivo de texto com uma senha candidata por linha. Mas é dela que depende quase todo o sucesso de um ataque de dicionário — muito mais do que da ferramenta em si. O Medusa e o Hydra só percorrem a lista de cima para baixo; quem decide se o ataque vai encontrar algo é a qualidade do que está escrito nela.

```text
senha
123456
password
admin
qwerty
```

Cada linha é uma tentativa. A ferramenta lê a primeira, testa, passa para a segunda, e assim por diante, até acertar ou chegar ao fim do arquivo. É por isso que uma senha que aparece em qualquer wordlist comum é, na prática, quase o mesmo que não ter senha: ela cai em segundos.

## Que tipo de lista se usa

As listas genéricas trazem senhas comuns no mundo todo — a mais famosa é a `rockyou.txt`, que vem com o Kali e reúne milhões de senhas de um vazamento antigo. Elas funcionam porque as pessoas repetem as mesmas escolhas ruins em toda parte. Já as listas **direcionadas** são montadas com informação do alvo: nome da empresa, produtos, datas, nomes de pessoas. Costumam ser bem menores e, ainda assim, mais eficazes, porque exploram o contexto específico de quem criou a senha. É aqui que a enumeração do [capítulo 05](../docs/05-enumeracao-smb.md) se conecta com o tema — quanto mais se sabe sobre o alvo, melhor fica a lista.

No Kali, as wordlists ficam tradicionalmente em `/usr/share/wordlists/`, e o pacote `seclists` traz uma coleção grande organizada por finalidade.

## Em auditoria, a lista tem papel defensivo

Num teste autorizado, a wordlist não serve para "arrombar" nada — serve para medir se as senhas em uso resistiriam a um ataque real. O auditor escolhe uma lista adequada ao contexto, roda contra o serviço em laboratório, e cada credencial encontrada é tratada como um achado: uma senha fraca que precisa ser trocada e que alimenta recomendações de política de senhas. O valor do exercício está em descobrir essas senhas antes que outra pessoa o faça.

Isso, claro, só é legítimo contra sistemas próprios ou com autorização formal. Fora disso, é crime, e nenhuma lista justifica o contrário.

## O que torna uma senha "fácil"

Vale fechar com os padrões que qualquer lista razoável contém — e que, portanto, devem ser evitados na hora de criar uma senha de verdade:

```text
123456
senha
admin
password
qwerty
teste123
empresa2024
Senha@123
```

Repare que até `Senha@123`, apesar de ter maiúscula, número e símbolo, é previsível: é o padrão óbvio de quem só quer satisfazer uma regra de complexidade. São exemplos didáticos de **o que não fazer** — nenhum deles deveria existir num sistema real. A defesa contra tudo isso é a mesma das [mitigações](../docs/06-mitigacoes.md): comprimento, senhas verificadas contra vazamentos e um segundo fator de autenticação.

---

[Voltar ao início](../README.md)
