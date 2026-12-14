# 01 — Plano de endereçamento IP e VLANs

**Status:** Planejamento

## Objetivo
Centralizar sub-redes, gateways, VLAN IDs, DHCP e reservas.

## Plano inicial (não definitivo)
| VLAN ID | Nome | Sub-rede CIDR | Gateway | DHCP | Uso |
|---:|---|---|---|---|---|
| A definir | MGMT | A definir | A definir | A definir | Gerenciamento |
| A definir | HOME | A definir | A definir | A definir | Rede cotidiana |
| A definir | SERVICES | A definir | A definir | A definir | Serviços pessoais |
| A definir | LAB | A definir | A definir | A definir | Estudos |
| A definir | CYBER | A definir | A definir | Desabilitado/restrito | Pentest isolado |

Os IDs e endereços serão escolhidos para evitar sobreposição com a rede da operadora, VPNs e redes existentes.

## Reservas
| Dispositivo | Nome DNS | IP reservado | MAC (não publicar em repositório público) |
|---|---|---|---|
| MikroTik | A definir | A definir | Manter em registro privado |
| Switch | A definir | A definir | Manter em registro privado |
| Proxmox 1 | A definir | A definir | Manter em registro privado |
| Proxmox 2 | A definir | A definir | Manter em registro privado |

## Registro de mudanças
Documentar data, responsável, endereço anterior, novo endereço, motivo e testes. Remover MACs e identificadores sensíveis das versões públicas.
