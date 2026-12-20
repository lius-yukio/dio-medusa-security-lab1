# 2. Reconhecimento e enumeração

## Objetivo

Confirmar que o alvo é a VM da Meta e realizar o reconhecimento e enumeração.

## Passos

```bash
ip addr - 192.168.56.102
ifconfig - 192.168.56.101
ping -c 4 192.168.56.101
nmap -sV -p 21,80,139,445 192.168.56.101
nmap -sC -sV -p 21,80,139,445 192.168.56.101
```

Conclusão: A enumeração identificou portas abertas, serviços expostos e configurações inseguras.