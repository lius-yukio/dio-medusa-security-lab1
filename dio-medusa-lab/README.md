# Laboratório de Auditoria de Senhas com Kali Linux, Medusa, Metasploitable 2 e DVWA

> Projeto educacional para execução. 

## 1. Objetivo

Construir um laboratório controlado para compreender:
- reconhecimento de serviços com Nmap;
- auditoria de autenticação FTP com Medusa;
- enumeração de usuários e avaliação do risco de password spraying em SMB;
- análise de autenticação web no DVWA;
- identificação de evidências e proposição de controles defensivos.

## 2. Arquitetura

| Componente | Papel | Exemplo |
|---|---|---|
| Kali Linux | estação de auditoria | `192.168.56.102` |
| Metasploitable 2 | alvo vulnerável | `192.168.56.101` |
| DVWA | aplicação web vulnerável | instalada em VM/lab isolado |

### 3. Rede segura
1. Desligue as VMs.
2. No VirtualBox, configure o adaptador de laboratório como **Host-Only Adapter** (ou uma rede interna equivalente).

## 4. Pré-requisitos

- VirtualBox instalado.
- Kali Linux atualizado.
- Metasploitable 2 importado.
- DVWA em ambiente local isolado.
- Medusa, Nmap e ferramentas de enumeração instaladas - Já vem com o Kali Linux.
- Permissão administrativa sobre todas as VMs.

## 5. Fluxo de trabalho

1. Configurar e validar a rede.
2. Descobrir os endereços e validar conectividade.
3. Enumerar portas e serviços.
4. Executar o teste FTP (`docs/ftp-bruteforce.md`).
5. Estudar SMB e password spraying (`docs/smb-password-spraying.md`).
6. Avaliar o formulário do DVWA.

## 6. Evidências

Estão com o passo a passo e com as imagens dos formulários


## 7. Aviso ético

Todos os testes devem ocorrer em ativos próprios, isolados e autorizados. Interrompa os testes se houver tráfego inesperado, instabilidade ou qualquer indício de que o alvo não é o laboratório previsto.
