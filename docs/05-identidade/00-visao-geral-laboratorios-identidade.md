# Laboratórios de identidade — visão geral e padrões

**Status:** Planejamento técnico

## Objetivo

Manter dois laboratórios de diretório independentes para estudar administração de identidades em plataformas diferentes:

1. Windows Server Active Directory Domain Services (AD DS).
2. Samba Active Directory Domain Controller (Samba AD DC) em Linux.

## Separação lógica

| Característica | Windows AD DS | Samba AD DC |
|---|---|---|
| Sistema | Windows Server | Linux |
| Função | Controlador de domínio | Controlador de domínio |
| Domínio de estudo | `adwin.lab.test` (proposta) | `sambalab.test` (proposta) |
| VM | Exclusiva | Exclusiva |
| Usuários e grupos | Objetos fictícios | Objetos fictícios |
| Integração entre domínios | Não prevista | Não prevista |

Não criar uma relação de confiança entre os domínios nesta fase. Não reutilizar credenciais administrativas entre eles.

## Padrões comuns

- Hostnames únicos e documentados.
- IP estático reservado no plano de endereçamento.
- DNS configurado conforme a função do controlador de domínio.
- Sincronização de horário validada.
- Contas administrativas separadas das contas comuns de teste.
- Menor privilégio e senhas exclusivas.
- Snapshots antes de mudanças relevantes, sem tratá-los como backup.
- Backup e restauração testados em ambiente isolado.
- Evidências sem senhas, tokens, hashes ou dados pessoais.

## Sequência de implantação

1. Aprovar o plano de endereçamento, VLANs e nomes.
2. Dimensionar o Servidor 2 e as duas VMs.
3. Instalar Proxmox e validar rede/armazenamento.
4. Implantar e validar primeiro o Windows AD DS.
5. Implantar e validar o Samba AD DC separadamente.
6. Criar objetos fictícios e executar exercícios equivalentes.
7. Comparar administração, DNS, autenticação, grupos, permissões e políticas.
8. Planejar estações clientes de teste somente quando forem necessárias para validar aplicação de políticas.

## Critérios para comparar os laboratórios

- Facilidade de instalação e administração.
- Organização de usuários, grupos e OUs.
- Integração com DNS e Kerberos.
- Delegação e controle de acesso.
- Administração de GPOs e limitações.
- Auditoria, logs e monitoramento.
- Backup, recuperação e documentação.

## Registro de execução

| Data | Ambiente | Atividade | Resultado | Evidência |
|---|---|---|---|---|
| A preencher | Windows AD DS | A preencher | Pendente | A anexar |
| A preencher | Samba AD DC | A preencher | Pendente | A anexar |

## Referências

- [Microsoft Learn — Instalar AD DS](https://learn.microsoft.com/pt-br/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
- [Ubuntu Server — Provisionar Samba AD DC](https://ubuntu.com/server/docs/how-to/samba/provision-samba-ad-controller/)
