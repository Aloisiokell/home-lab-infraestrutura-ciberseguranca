# 01 — Proxmox VE: instalação e configuração inicial

**Status:** Planejamento

## Objetivo
Documentar instalação e baseline de cada nó Proxmox.

## Pré-requisitos
- Mini PC compatível e virtualização habilitada na BIOS/UEFI.
- RAM e SSD testados.
- Mídia de instalação oficial.
- Endereço IP reservado e nome DNS planejado.
- Backup dos dados existentes antes de qualquer instalação.

## Dados da instalação
| Campo | Servidor 1 | Servidor 2 |
|---|---|---|
| Modelo | A preencher | A preencher |
| Versão Proxmox VE | A preencher | A preencher |
| Hostname | A preencher | A preencher |
| IP de gerenciamento | A preencher | A preencher |
| CPU/RAM/SSD | A preencher | A preencher |

## Procedimento
1. Baixar ISO oficial e verificar checksum.
2. Preparar mídia de instalação.
3. Configurar boot e virtualização na BIOS/UEFI.
4. Instalar no SSD escolhido, confirmando cuidadosamente o disco de destino.
5. Definir hostname, IP, gateway e DNS conforme plano.
6. Acessar interface web pela rede administrativa.
7. Atualizar sistema usando repositórios apropriados à edição instalada.
8. Criar usuários individuais e aplicar menor privilégio.
9. Configurar armazenamento e bridges de rede.
10. Configurar horário, alertas e backup.
11. Registrar versão, alterações e testes.

## Rede virtual
- `vmbr0`: bridge de gerenciamento/rede principal, conforme topologia aprovada.
- `vmbr1`: bridge interna sem uplink físico para Cyber Lab isolado, quando aplicável.
- Bridges e VLAN-aware devem ser configuradas somente após validar o desenho e o risco de perda de acesso.

## Checklist
- [ ] Interface web acessível pela rede administrativa.
- [ ] Atualizações aplicadas.
- [ ] Armazenamento reconhecido.
- [ ] Bridge principal validada.
- [ ] Bridge isolada sem caminho acidental para a rede doméstica.
- [ ] Usuários e permissões revisados.
- [ ] Backup de configuração e VMs planejado.
- [ ] Evidências anexadas.
