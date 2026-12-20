# 3. Auditoria de autenticação FTP com Medusa

## Objetivo

Testar o FTP com a porta aberta

## Conectar ao FTP

```bash
ftp 192.168.56.101
```
##Verificação do conteúdo acessado

```bash
put teste.txt
```

Foi criado um arquivo chamado teste.txt e tentado abrir pelo Kali Linux, no entanto, o servidor recusou.

##Apesar da aula dizer que o Kali já vem com a Medusa instalada, utilizamos o Medusa -h para verificar se estava instalado.

##Criamos uma lista pequena de usuários e uma lista de senhas de testes

Depois, foi executado o teste com ambas as listas

```bash
medusa -h 192.168.56.101 -U ftp-users.txt -P ftp-passwords.txt -M ftp -t 2 -f
```