# 01 — Laboratório Windows Server Active Directory

**Status:** Planejamento técnico — não implantado  
**Ambiente:** Domínio independente do Samba AD  
**Finalidade:** estudo e documentação de administração de identidades em ambiente controlado.

## 1. Objetivos de aprendizagem

- Instalar e promover um Windows Server a controlador de domínio.
- Compreender floresta, domínio, DNS, catálogo global e SYSVOL.
- Criar usuários, grupos e unidades organizacionais (OUs).
- Estudar delegação administrativa, permissões e políticas de senha.
- Criar e organizar objetos de Política de Grupo (GPO).
- Consultar a saúde do domínio e registrar evidências.
- Planejar backup e recuperação do Active Directory.

## 2. Arquitetura planejada

| Item | Definição |
|---|---|
| Hipervisor | Proxmox VE |
| Máquina virtual | Uma VM dedicada ao AD DS |
| Sistema operacional | Windows Server — versão a definir conforme licença e recursos |
| Nome do servidor | `SRV-AD-WIN` (proposta) |
| Nome DNS do domínio | `adwin.lab.test` (proposta didática; confirmar antes da implantação) |
| NetBIOS | `ADWIN` (proposta) |
| Endereço IP | Reservar no plano de endereçamento; usar IP estático |
| DNS da VM | O próprio controlador de domínio após a promoção |
| vCPU, RAM e disco | Definir no dimensionamento do Servidor 2 |
| Rede | VLAN/rede de laboratório, sem exposição direta à Internet |

Os nomes acima são sugestões de documentação, não configurações já aplicadas. Não utilizar domínio público de terceiros nem dados reais.

## 3. Pré-requisitos

- Mini PC e Proxmox instalados e validados.
- VM criada com recursos compatíveis com a versão do Windows Server escolhida.
- ISO obtida de fonte oficial e licença/avaliação em conformidade.
- IP, máscara, gateway, DNS e VLAN definidos no plano de rede.
- Snapshot inicial da VM antes da instalação da função.
- Senha forte e exclusiva para a conta administrativa e para o modo de restauração dos serviços de diretório (DSRM).
- Relógio sincronizado e conectividade de rede validada.

## 4. Instalação do sistema operacional

1. Criar VM no Proxmox e anexar a ISO oficial.
2. Instalar Windows Server com interface gráfica para facilitar o aprendizado inicial.
3. Definir senha forte para o Administrador local.
4. Instalar atualizações disponíveis.
5. Configurar nome do servidor e reiniciar.
6. Configurar endereço IPv4 estático conforme o plano aprovado.
7. Confirmar data, hora, fuso e conectividade.
8. Registrar versão, build, CPU, memória, disco e endereço IP no inventário.

## 5. Instalar a função AD DS

Executar no PowerShell como Administrador:

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

Verificar a instalação:

```powershell
Get-WindowsFeature AD-Domain-Services
Get-Command -Module ADDSDeployment
```

## 6. Criar a floresta e promover o controlador

**Atenção:** substituir o nome de domínio somente depois de aprovar o plano de endereçamento e nomes. O exemplo abaixo cria uma floresta nova; não deve ser usado para ingressar em domínio existente.

```powershell
Install-ADDSForest -DomainName "adwin.lab.test" -DomainNetbiosName "ADWIN" -InstallDNS
```

O assistente solicitará a senha DSRM e executará verificações de pré-requisitos. Conferir os avisos antes de confirmar. O servidor será reiniciado ao final.

## 7. Verificações após a promoção

Executar e guardar as saídas relevantes:

```powershell
Get-ADDomain
Get-ADForest
Get-ADDomainController -Filter *
dcdiag /v
nslookup adwin.lab.test
```

Verificar também se os serviços essenciais estão em execução e se as zonas DNS esperadas foram criadas.

## 8. Estrutura inicial de OUs

Estrutura didática sugerida, a ser criada após o domínio estar saudável:

- `OU=LAB`
  - `OU=Usuarios`
  - `OU=Grupos`
  - `OU=Servidores`
  - `OU=Contas-Administrativas`
  - `OU=Contas-Desativadas`

Criar apenas contas e grupos fictícios. Evitar aplicar políticas diretamente na raiz do domínio durante os primeiros testes.

## 9. Usuários, grupos e delegação

Registrar cada exercício com objetivo, procedimento, resultado e evidência:

- Criar usuário de teste e definir atributos.
- Criar grupos de segurança e estudar escopos.
- Adicionar/remover usuários de grupos.
- Desabilitar, desbloquear e redefinir senha de contas fictícias.
- Delegar tarefas administrativas em uma OU de laboratório.
- Comparar permissões atribuídas diretamente com permissões via grupo.

## 10. Políticas de Grupo (GPO)

Criar GPOs de teste com escopo controlado. Registrar nome, vínculo, configuração, filtro de segurança e resultado esperado.

| GPO de estudo | Tema | Status |
|---|---|---|
| LAB-GPO-SENHA | Política de senha, observando o escopo aplicável | A planejar |
| LAB-GPO-BLOQUEIO | Bloqueio de conta | A planejar |
| LAB-GPO-AUDITORIA | Configurações de auditoria | A planejar |
| LAB-GPO-RESTRICOES | Restrições em OU de teste | A planejar |

**Limite importante:** é possível criar e inspecionar GPOs no controlador, mas comprovar a aplicação efetiva a usuários/computadores exige um sistema cliente ou estação administrativa ingressada no domínio. Como o escopo inicial não prevê clientes, esses testes ficam explicitamente pendentes para uma etapa futura.

## 11. Backup e recuperação

- Definir política de backup do Proxmox e backup compatível com AD DS.
- Não tratar snapshot como substituto de backup.
- Registrar procedimento de recuperação do System State/AD DS e dependências.
- Fazer teste de restauração em cópia isolada, nunca sobre o domínio ativo sem planejamento.
- Guardar logs e evidências sem expor senhas, hashes ou dados pessoais.

## 12. Checklist de aceite

- [ ] VM criada e inventariada.
- [ ] Windows Server atualizado.
- [ ] IP estático e DNS coerentes com o projeto.
- [ ] Função AD DS instalada.
- [ ] Floresta criada e controlador reiniciado.
- [ ] DNS e diagnóstico do domínio validados.
- [ ] OUs, usuários e grupos fictícios criados.
- [ ] GPOs de estudo documentadas.
- [ ] Limitações de testes sem cliente registradas.
- [ ] Backup planejado e restauração testada em ambiente isolado.

## 13. Evidências a anexar

- Configuração da VM no Proxmox (sem dados sensíveis).
- Tela de Server Manager mostrando AD DS.
- Saídas selecionadas de `Get-ADDomain`, `Get-ADForest` e `dcdiag`.
- Árvore de OUs e objetos fictícios.
- GPOs criadas e respectivos vínculos.
- Registro de testes, data, resultado e observações.

## Referências oficiais

- [Microsoft Learn — Instalar os Serviços de Domínio do Active Directory](https://learn.microsoft.com/pt-br/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
- [Microsoft Learn — Implantação do AD DS](https://learn.microsoft.com/windows-server/identity/ad-ds/deploy/ad-ds-deployment/)

---
**Regra de documentação:** só alterar o status para “Concluído” depois de executar os passos e anexar evidências verificáveis.
