# 02 — Laboratório Samba Active Directory

**Status:** Planejamento técnico — não implantado  
**Ambiente:** Domínio independente do Windows Active Directory  
**Finalidade:** estudar o Samba como controlador de domínio compatível com Active Directory.

## 1. Objetivos de aprendizagem

- Entender o papel do Samba AD DC e seus componentes.
- Instalar e provisionar um domínio independente.
- Compreender DNS, Kerberos, LDAP, SMB e sincronização de horário.
- Administrar usuários, grupos e unidades organizacionais.
- Estudar delegação, autenticação e permissões.
- Conhecer compatibilidades e limitações em relação ao AD DS da Microsoft.
- Planejar backup e recuperação do domínio.

## 2. Arquitetura planejada

| Item | Definição |
|---|---|
| Hipervisor | Proxmox VE |
| Máquina virtual | Uma VM Linux dedicada ao Samba AD DC |
| Distribuição | Ubuntu Server LTS (proposta; confirmar versão suportada na implantação) |
| Nome do servidor | `SRV-AD-SAMBA` (proposta) |
| Realm DNS | `SAMBALAB.TEST` (proposta) |
| Domínio DNS | `sambalab.test` (proposta) |
| NetBIOS | `SAMBALAB` (proposta) |
| Endereço IP | Reservar no plano de endereçamento; usar IP estático |
| DNS | DNS interno do Samba AD DC, conforme backend escolhido |
| vCPU, RAM e disco | Definir no dimensionamento do Servidor 2 |
| Rede | VLAN/rede de laboratório, sem exposição direta à Internet |

Os nomes são propostas didáticas. Não são valores já configurados. Manter este domínio totalmente separado de `adwin.lab.test`.

## 3. Decisão de arquitetura

O controlador Samba AD DC será dedicado à autenticação e autorização do domínio. **Não usar o próprio controlador como servidor geral de arquivos ou impressão.** Se futuramente houver necessidade de compartilhamento, criar outra VM membro do domínio para essa função.

Não configurar trust ou relação de confiança com o domínio Windows nesta fase. O objetivo é aprender cada plataforma isoladamente.

## 4. Pré-requisitos

- Proxmox instalado e validado.
- VM Linux independente, com recursos dimensionados.
- ISO oficial da distribuição escolhida.
- Nome de host definitivo e FQDN planejados.
- IP estático, máscara, gateway, DNS e VLAN definidos.
- DNS e horário planejados antes do provisionamento.
- Snapshot inicial da VM antes da instalação do Samba.
- Senhas exclusivas e armazenamento seguro das credenciais.

## 5. Instalação do Linux

1. Criar VM no Proxmox e anexar ISO oficial.
2. Instalar Ubuntu Server LTS (se confirmado como versão escolhida).
3. Definir hostname conforme o plano.
4. Configurar IP estático conforme o plano de rede.
5. Atualizar o sistema.
6. Confirmar resolução de nomes, conectividade e horário.
7. Registrar versão, kernel, CPU, memória, disco e IP no inventário.

Exemplos de verificações iniciais:

```bash
hostnamectl
ip address
ip route
timedatectl
resolvectl status
```

Não copiar comandos de configuração de rede sem adaptar interface, endereço e gateway ao ambiente real.

## 6. Instalação e provisionamento do Samba

A lista de pacotes e o procedimento variam conforme distribuição e versão. Antes de executar, seguir a documentação oficial correspondente à versão instalada.

Etapas previstas:

1. Instalar pacotes necessários ao Samba AD DC e ferramentas de diagnóstico.
2. Verificar se não há serviços DNS ou Samba conflitantes.
3. Definir o hostname e confirmar resolução local.
4. Selecionar o backend DNS compatível com a implantação.
5. Provisionar uma nova floresta/domínio usando o assistente de provisionamento do Samba.
6. Definir realm, domínio NetBIOS e senha do administrador.
7. Configurar o resolvedor DNS do próprio controlador conforme a documentação da distribuição.
8. Ajustar sincronização de horário e Kerberos.
9. Habilitar e validar o serviço do controlador de domínio.

**Não executar provisionamento antes de fechar hostname, IP, DNS, realm e nome NetBIOS.** O provisionamento cria a base do domínio e erros nesses dados podem exigir refazer o laboratório.

## 7. Validação do domínio

Após provisionar, registrar a saída dos testes apropriados à versão instalada. Exemplos de ferramentas frequentemente utilizadas:

```bash
samba-tool domain info 127.0.0.1
samba-tool user list
samba-tool group list
host -t SRV _ldap._tcp.sambalab.test
host -t SRV _kerberos._udp.sambalab.test
kinit administrator
klist
```

Os comandos e nomes de serviço devem ser ajustados ao realm escolhido. Não registrar senhas em comandos, capturas ou histórico do terminal.

## 8. Usuários, grupos e unidades organizacionais

Exercícios planejados:

- Criar usuários fictícios com atributos didáticos.
- Criar grupos e organizar membros.
- Criar OUs para separar usuários, grupos e contas administrativas.
- Estudar delegação administrativa.
- Desabilitar e reabilitar contas de teste.
- Consultar objetos com `samba-tool` e ferramentas LDAP adequadas.

Registrar o comando utilizado, finalidade, resultado esperado e saída observada.

## 9. Políticas e GPOs

Documentar os recursos de política suportados pela versão Samba selecionada e distinguir:
- políticas que podem ser armazenadas/administradas pelo Samba;
- ferramentas necessárias para editar ou gerenciar GPOs;
- configurações que dependem de clientes Windows;
- diferenças de comportamento em relação ao AD DS Microsoft.

**Limite importante:** sem uma estação cliente ou estação administrativa Windows ingressada no domínio, não será possível comprovar toda a aplicação de GPOs. Essa validação ficará para uma etapa futura. Não presumir compatibilidade total entre Samba AD e Windows Server AD DS.

## 10. Backup e recuperação

- Documentar método de backup consistente suportado pela versão Samba.
- Incluir configuração, banco de diretório, SYSVOL e DNS conforme orientação oficial.
- Não depender apenas de snapshot da VM.
- Testar recuperação em cópia isolada.
- Registrar procedimento, resultado e limitações.

## 11. Checklist de aceite

- [ ] VM criada e inventariada.
- [ ] Linux instalado e atualizado.
- [ ] Hostname e IP estático configurados.
- [ ] DNS e horário validados.
- [ ] Pacotes Samba instalados.
- [ ] Domínio provisionado.
- [ ] Registros DNS SRV validados.
- [ ] Kerberos validado.
- [ ] Usuários, grupos e OUs de teste criados.
- [ ] Recursos e limitações de GPO documentados.
- [ ] Backup e recuperação planejados e testados em cópia isolada.

## 12. Evidências a anexar

- Configuração da VM no Proxmox (sem dados sensíveis).
- Versão do sistema e do Samba.
- Saídas de hostname, IP, DNS e horário.
- Resultado de `samba-tool domain info`.
- Consultas DNS SRV.
- Teste Kerberos sem exibir credenciais.
- Listagem de objetos fictícios.
- Relatório de testes e problemas encontrados.

## 13. Referências oficiais

- [Ubuntu Server — Provisioning a Samba Active Directory Domain Controller](https://ubuntu.com/server/docs/how-to/samba/provision-samba-ad-controller/)
- [Samba Wiki — Setting up Samba as an Active Directory Domain Controller](https://wiki.samba.org/index.php/Setting_up_Samba_as_an_Active_Directory_Domain_Controller)

---
**Regra de documentação:** só alterar o status para “Concluído” depois de executar os passos e anexar evidências verificáveis.
