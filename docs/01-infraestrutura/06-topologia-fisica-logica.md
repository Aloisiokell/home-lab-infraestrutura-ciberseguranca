# Topologia física e lógica — Fase 1

**Status:** Planejamento — um único Mini PC.

## Objetivo
Documentar conexões físicas, redes lógicas e bridges virtuais. Portas, VLAN IDs e endereços serão definidos após seleção dos equipamentos.

## Topologia física
~~~text
             INTERNET
                |
          Modem / ONT
                |
           WAN MikroTik
           LAN / Firewall
                |
        Switch gerenciável
           |          |
           |          +---- Patch cords ---- Patch panel ---- Pontos cabeados
           |
        Mini PC
        Proxmox VE
~~~

O patch panel é passivo. O Mini PC conecta-se ao switch; não é necessário passar pelo patch panel se estiver instalado dentro do rack.

## Ambientes virtuais
~~~text
Mini PC — Proxmox VE
|
+-- vmbr0: bridge ligada à rede física autorizada
|   +-- VM Windows Server AD DS (sessão Windows)
|   +-- VM Linux Samba AD DC (sessão Samba)
|   +-- VM Zabbix/Grafana (quando necessária)
|
+-- vmbr1: bridge interna, sem porta física/uplink
    +-- VM Kali Linux
    +-- VM alvo de treinamento
~~~

Windows AD e Samba AD são ambientes independentes e serão utilizados em sessões separadas. Kali e alvos vulneráveis permanecem exclusivamente na bridge interna isolada.

## Segmentos lógicos
| Segmento | Finalidade | CIDR/VLAN |
|---|---|---|
| Gerenciamento | Administrar MikroTik, switch e Proxmox | A definir |
| Rede de estudo | Acesso controlado aos serviços/VMs de identidade | A definir |
| Cyber Lab | Kali e alvos vulneráveis | Bridge interna sem uplink |

Não criar VLANs sem necessidade. A bridge interna do Cyber Lab é camada adicional de isolamento e não deve ser confundida com VLAN no switch.

## Regras
- Administração somente a partir de origem autorizada.
- Negar por padrão tráfego entre segmentos não necessário.
- Não permitir que alvos vulneráveis alcancem rede doméstica ou Internet.
- Não criar port forwarding para VMs vulneráveis.
- Documentar e testar qualquer exceção temporária.

## Validação
- [ ] Link WAN e LAN confirmados.
- [ ] Conectividade MikroTik-switch-Proxmox validada.
- [ ] DHCP, DNS e rota padrão validados.
- [ ] Acesso administrativo restrito.
- [ ] Comunicação necessária nos laboratórios AD validada.
- [ ] Comunicação Kali-alvo na bridge interna validada.
- [ ] Ausência de conectividade Cyber Lab para LAN/WAN confirmada.
- [ ] Diagrama atualizado após mudanças.
