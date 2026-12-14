# 01 — Windows Server Active Directory

**Status:** Planejamento  
**Ambiente:** Independente do Samba AD

## Objetivo
Criar um laboratório Windows Active Directory para estudar domínio, usuários, grupos, unidades organizacionais, permissões e políticas.

## Escopo inicial
Conforme decisão do projeto, o foco inicial é estudar e configurar o serviço de diretório e suas políticas, sem criar máquinas clientes nesta etapa. Algumas validações de aplicação de GPO em estações exigirão clientes em etapa futura; isso será identificado nos resultados.

## Planejamento
| Campo | Valor |
|---|---|
| VM/hostname | A definir |
| Versão Windows Server | A definir |
| Domínio de laboratório | Nome reservado de laboratório a definir |
| IP estático | A definir |
| vCPU/RAM/disco | A dimensionar |
| VLAN/rede | LAB |

## Procedimento
1. Criar VM isolada no Proxmox.
2. Instalar Windows Server a partir de mídia legítima.
3. Aplicar atualizações.
4. Configurar hostname, IP, DNS e horário.
5. Adicionar função AD DS e ferramentas de gerenciamento.
6. Promover o servidor a controlador de domínio.
7. Validar DNS e saúde do domínio.
8. Criar estrutura de OUs de laboratório.
9. Criar usuários e grupos de teste fictícios.
10. Definir políticas de senha e bloqueio conforme objetivo didático.
11. Criar GPOs de estudo e documentar configurações.
12. Configurar backup do estado do sistema e procedimento de recuperação.

## Estrutura de OUs — exemplo a adaptar
- Lab
  - Usuarios
  - Grupos
  - Servidores
  - Departamentos (simulados)

## Registro de políticas
| GPO | Escopo/OU | Configuração estudada | Resultado | Evidência |
|---|---|---|---|---|
| Política de senha | Domínio/OU conforme teste | A definir | Pendente | A anexar |
| Bloqueio de conta | Domínio/OU conforme teste | A definir | Pendente | A anexar |
| Restrições administrativas | OU de teste | A definir | Pendente | A anexar |

## Testes sem cliente
Documentar criação de objetos, resolução DNS, consulta de políticas, estado do serviço e ferramentas administrativas. Não declarar aplicação efetiva em estação sem teste com cliente.

## Segurança
Usar contas fictícias, senhas exclusivas de laboratório e rede restrita. Não publicar credenciais, nomes reais de usuários ou dados de domínio sensíveis.
