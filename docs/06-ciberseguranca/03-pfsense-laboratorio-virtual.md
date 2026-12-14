# 03 — pfSense virtual para estudos

**Status:** Planejamento  
**Função:** Laboratório didático; não substitui o MikroTik físico principal.

## Objetivo
Estudar firewall, roteamento, NAT, regras, DHCP, DNS e VPN em uma instância virtual controlada.

## Arquitetura
- VM pfSense no Proxmox.
- Interfaces virtuais WAN/LAN definidas em redes de laboratório.
- Não inserir a VM no caminho de produção da rede doméstica.
- Não habilitar acesso administrativo pela WAN.
- Documentar cada interface e segmento antes de aplicar regras.

## Dimensionamento
| Recurso | Valor planejado | Valor aplicado |
|---|---|---|
| vCPU | A definir conforme versão/carga | Pendente |
| RAM | A definir conforme requisitos oficiais | Pendente |
| Disco | A definir | Pendente |
| Interfaces | WAN/LAN virtuais | Pendente |
| Rede | LAB isolado/controlado | Pendente |

## Procedimento
1. Consultar requisitos e imagem oficial da versão escolhida.
2. Criar VM e interfaces virtuais no Proxmox.
3. Instalar pfSense e definir interfaces.
4. Configurar endereçamento de laboratório.
5. Criar regras de firewall mínimas.
6. Estudar NAT, DHCP, DNS e VPN em escopo controlado.
7. Testar tráfego permitido e bloqueado.
8. Exportar backup da configuração sem expor segredos.
9. Documentar restauração e rollback.

## Testes
- [ ] Interface administrativa acessível somente pela rede autorizada.
- [ ] Regras de firewall testadas.
- [ ] NAT validado no cenário de laboratório.
- [ ] Segmentos isolados conforme desenho.
- [ ] Backup de configuração criado.
- [ ] VM não interfere no gateway doméstico.

## Registro de exercícios
| Data | Tema | Configuração | Teste | Resultado |
|---|---|---|---|---|
| A preencher | A preencher | A preencher | A preencher | Pendente |
