# 02 — Samba Active Directory

**Status:** Planejamento  
**Ambiente:** Independente do Windows Active Directory

## Objetivo
Implantar um domínio Samba AD separado para estudar provisionamento, DNS, usuários, grupos, permissões e políticas suportadas.

## Premissas
- Samba AD será ambiente independente do Windows AD.
- Não integrar os dois domínios nesta etapa.
- Não criar máquinas clientes inicialmente; registrar quais testes exigem clientes.
- Confirmar versão da distribuição e versão Samba suportada antes da implantação.

## Planejamento
| Campo | Valor |
|---|---|
| Distribuição | A definir |
| Versão Samba | A definir |
| Hostname | A definir |
| Realm/domínio DNS | A definir |
| IP estático | A definir |
| DNS | Integrado/planejado conforme versão |
| vCPU/RAM/disco | A dimensionar |
| Rede | LAB |

## Procedimento
1. Criar VM independente no Proxmox.
2. Instalar sistema operacional suportado.
3. Configurar hostname, IP, DNS e horário.
4. Atualizar pacotes e instalar dependências documentadas.
5. Provisionar domínio Samba AD conforme documentação oficial da versão.
6. Validar DNS, Kerberos e serviços do domínio.
7. Criar usuários, grupos e unidades organizacionais de teste.
8. Estudar delegação e permissões.
9. Registrar políticas e limitações sem presumir equivalência total com GPO Windows.
10. Planejar backup consistente e recuperação.

## Registro de objetos e políticas
| Item | Finalidade | Procedimento | Resultado |
|---|---|---|---|
| Usuários | Identidades fictícias | A documentar | Pendente |
| Grupos | Controle de acesso | A documentar | Pendente |
| OUs | Organização | A documentar | Pendente |
| Políticas | Estudo de recursos compatíveis | A documentar | Pendente |

## Validação
- [ ] Domínio provisionado.
- [ ] DNS responde conforme esperado.
- [ ] Kerberos validado.
- [ ] Usuários e grupos criados.
- [ ] Permissões revisadas.
- [ ] Limitações e testes dependentes de cliente registrados.

## Referência técnica
Registrar links e versões da documentação oficial Samba consultada durante a implantação. Não executar comandos de provisionamento sem validar hostname, DNS, domínio e pré-requisitos da versão.
