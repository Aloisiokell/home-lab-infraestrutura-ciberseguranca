# Diagramas — Home Lab Fase 1

Diagramas de referência do laboratório inicial. Atualizar quando os modelos e as conexões reais forem confirmados.

## 1. Topologia física

~~~mermaid
flowchart TD
    NET((Internet)) --> ISP[Modem / ONT da operadora]
    ISP -->|WAN| MT[MikroTik - Firewall / NAT]
    MT -->|LAN / Uplink| SW[Switch gerenciável]
    SW -->|Ethernet| PVE[Mini PC - Proxmox VE]
    SW --> PP[Patch panel passivo]
    PP --> POINTS[Pontos cabeados]
~~~

## 2. Ambientes virtuais

~~~mermaid
flowchart TB
    PVE[Mini PC - Proxmox VE]
    PVE --> MAIN[vmbr0 - Rede física autorizada]
    PVE --> ISO[vmbr1 - Bridge interna sem uplink]
    MAIN --> WIN[VM Windows Server AD DS]
    MAIN --> SAM[VM Linux Samba AD DC]
    MAIN --> MON[VM Zabbix + Grafana]
    ISO --> KALI[VM Kali Linux]
    ISO --> TARGET[VM alvo de treinamento]
~~~

Windows AD e Samba AD são domínios independentes e serão utilizados em sessões separadas. Kali e alvos vulneráveis ficam exclusivamente na bridge interna isolada. A configuração final das interfaces será ajustada conforme o plano lógico.

## 3. Organização de rack — referência

~~~text
+-----------------------------------+
| Patch panel                       |
+-----------------------------------+
| Switch gerenciável                |
+-----------------------------------+
| MikroTik                          |
+-----------------------------------+
| Bandeja / suporte para Mini PC    |
+-----------------------------------+
| Energia / nobreak conforme peso   |
+-----------------------------------+
~~~

A posição final depende das dimensões, ventilação e capacidade de carga do rack. O nobreak pode ficar externamente se for mais seguro.

## 4. Legenda
- Linha física: cabo Ethernet entre equipamentos.
- Patch panel: terminação passiva de cabos.
- vmbr0: bridge ligada à interface física, conforme configuração aprovada.
- vmbr1: bridge virtual sem interface física; isolamento obrigatório para Cyber Lab.
- VMs de identidade: ambientes Windows e Samba separados.
