# 03 — Switch gerenciável de 8 portas

**Status:** Planejamento

## Objetivo
Selecionar e documentar um switch Gigabit gerenciável, preferencialmente TP-Link, com suporte a VLANs.

## Critérios
- 8 portas Gigabit Ethernet ou configuração equivalente validada.
- VLAN 802.1Q.
- Gerenciamento web ou ferramenta suportada.
- Configuração de portas access/untagged e trunk/tagged.
- Espelhamento de porta (útil para estudos, se disponível).
- Tabela MAC, estatísticas e logs.
- Fonte e consumo compatíveis com o mini rack.

**Modelo:** A definir. Confirmar se é Easy Smart, Smart ou L2 gerenciável e quais recursos existem no firmware específico.

## Plano de implantação
1. Registrar modelo, revisão de hardware e firmware.
2. Atualizar firmware conforme instruções do fabricante.
3. Alterar credenciais padrão.
4. Definir IP de gerenciamento fixo ou reserva DHCP.
5. Criar VLANs conforme o plano de rede.
6. Definir porta de uplink como trunk/tagged quando aplicável.
7. Configurar portas de acesso conforme a função dos dispositivos.
8. Restringir gerenciamento à VLAN/rede administrativa.
9. Salvar e exportar configuração, se o modelo permitir.

## Mapa de portas — preencher após instalação
| Porta | Equipamento | VLAN/modo | Descrição | Estado |
|---|---|---|---|---|
| 1 | MikroTik | Trunk/definir | Uplink | Pendente |
| 2 | Servidor 1 | A definir | Proxmox/serviços | Pendente |
| 3 | Servidor 2 | A definir | Proxmox/labs | Pendente |
| 4–8 | A definir | A definir | Expansão/AP/outros | Pendente |

## Testes
- [ ] Acesso administrativo restrito.
- [ ] VLANs criadas e identificadas.
- [ ] Portas access e trunk validadas.
- [ ] Dispositivos recebem conectividade esperada.
- [ ] Isolamento entre segmentos testado.
- [ ] Configuração salva e cópia armazenada.

## Observações
A nomenclatura e os recursos variam entre modelos. Não assumir suporte a ACL, LACP, STP avançado ou espelhamento sem verificar o manual do modelo comprado.
