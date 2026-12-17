# Proxmox VE — instalação e configuração inicial

**Status:** Planejamento — um único Mini PC na Fase 1.

## Objetivo
Instalar Proxmox VE no Mini PC e estabelecer uma configuração segura e reproduzível para executar os laboratórios por cenários.

## Pré-requisitos
- Mini PC com Intel Core i5 de 10ª geração e 32 GB de RAM já instalados.
- SSD verificado; 1 TB recomendado.
- Virtualização habilitada na BIOS/UEFI.
- ISO oficial e checksum verificado.
- Plano de IP, hostname e rede aprovado.
- Backup dos dados existentes antes da instalação.

## Registro do host
| Campo | Valor |
|---|---|
| Fabricante/modelo/SKU | A preencher |
| CPU | A preencher |
| RAM | 32 GB (confirmar no recebimento) |
| SSD | A preencher |
| Versão Proxmox VE | A preencher |
| Hostname | A definir |
| IP de gerenciamento | A definir |

## Procedimento
1. Baixar ISO oficial e verificar checksum.
2. Preparar mídia de instalação.
3. Habilitar Intel VT-x na BIOS/UEFI.
4. Instalar no SSD correto, confirmando o destino.
5. Definir hostname, IP, gateway e DNS conforme plano.
6. Acessar interface web pela rede autorizada.
7. Atualizar o host conforme repositórios e versão instalados.
8. Criar contas individuais e aplicar menor privilégio.
9. Configurar armazenamento local.
10. Configurar bridges conforme diagrama.
11. Definir limites de recursos das VMs considerando a memória do host.
12. Configurar backup para destino independente.
13. Registrar testes e evidências sanitizadas.

## Bridges previstas
- vmbr0: bridge conectada à rede física para gerenciamento e conectividade autorizada.
- vmbr1: bridge interna sem porta física/uplink para o Cyber Lab.

A configuração real depende das interfaces disponíveis e do plano aprovado. Não alterar a bridge de gerenciamento remotamente sem console ou plano de recuperação, pois isso pode interromper o acesso ao host.

## Operação por cenários
Com 32 GB, não manter todos os laboratórios ligados simultaneamente. Windows AD, Samba AD e Cyber Lab serão iniciados em sessões separadas. Zabbix/Grafana serão ligados quando a sessão exigir monitoramento.

## Checklist
- [ ] Proxmox instalado e acessível.
- [ ] CPU, RAM e SSD reconhecidos.
- [ ] Atualizações aplicadas.
- [ ] Bridge principal validada.
- [ ] Bridge Cyber Lab sem uplink físico validada.
- [ ] Usuários e permissões revisados.
- [ ] Backup de configuração e VMs planejado/testado.
- [ ] Evidências sanitizadas anexadas.
