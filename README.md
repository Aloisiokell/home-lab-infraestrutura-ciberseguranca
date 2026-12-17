# Home Lab — Infraestrutura e Cibersegurança

[![Status](https://img.shields.io/badge/status-em%20planejamento-yellow)]()
[![Virtualização](https://img.shields.io/badge/virtualização-Proxmox%20VE-orange)]()
[![Escopo](https://img.shields.io/badge/escopo-laboratório%20inicial-blue)]()

## Objetivo

Construir um Home Lab compacto, de baixo custo inicial e totalmente documentado, para estudar redes, firewall, virtualização, administração de identidades Windows/Linux e cibersegurança. O repositório será também um portfólio técnico, com diagramas, procedimentos, testes e evidências.

## Escopo da primeira etapa

A primeira etapa terá **um único Mini PC**, ligado somente durante as sessões de estudo:

- MikroTik como roteador/firewall principal: NAT, DHCP, regras de firewall, roteamento e VLANs quando necessárias.
- Switch gerenciável.
- Mini rack e patch panel para organização física.
- Um Mini PC Lenovo ThinkCentre Tiny ou LG equivalente, usado, com Intel Core i5 de 10ª geração e 32 GB de RAM instalados.
- Proxmox VE como plataforma de virtualização.
- Laboratório Windows Server Active Directory.
- Laboratório Linux com Samba Active Directory, independente do domínio Windows.
- Cyber Lab isolado com Kali Linux e máquinas de treinamento vulneráveis.
- Zabbix e Grafana para monitorar a infraestrutura durante as sessões.
- Backup das VMs e configurações em disco externo, com procedimento de restauração documentado.

**Os laboratórios serão ligados por cenário, não todos ao mesmo tempo.** Com 32 GB de RAM, Windows AD, Samba AD e Cyber Lab serão utilizados em sessões separadas, respeitando a memória disponível. O SIEM/SOC mais pesado ficará para uma etapa futura.

## O que não faz parte da primeira etapa

- Segundo servidor físico.
- Servidor permanente de filmes e séries.
- Servidor de arquivos pessoais sempre ligado.
- OpenMediaVault e Jellyfin em produção doméstica.
- Cluster Proxmox, alta disponibilidade ou infraestrutura de escala empresarial.
- Wazuh/SIEM pesado e Security Onion.

Esses itens ficam registrados como expansão futura, sem interferir no desenho inicial.

## Arquitetura resumida

```text
Internet / equipamento da operadora
              |
        MikroTik (WAN/LAN)
              |
      Switch gerenciável
         |          |
     Patch panel   Mini PC
         |        Proxmox VE
   pontos/cabos      |
                 VMs por cenário
          Windows AD | Samba AD
          Cyber Lab  | Zabbix/Grafana
```

O patch panel é um ponto passivo de terminação: as portas do switch são ligadas a ele por patch cords, e não é um equipamento que processa ou distribui a rede. O Mini PC poderá ser ligado diretamente ao switch se estiver no rack.

O Cyber Lab terá uma bridge virtual interna sem ligação física à rede doméstica. O isolamento será testado antes de cada exercício.

## Documentação

Comece pelo [escopo e arquitetura da Fase 1](docs/00-projeto/escopo-fase-1.md) e pelo [índice da documentação](docs/INDEX.md).

Cada procedimento deve conter objetivo, pré-requisitos, recursos, passo a passo, testes, evidências, problemas encontrados e resultado. Os estados serão identificados como **Planejado**, **Em execução** ou **Validado**. Criar um documento não significa que o equipamento foi comprado ou que a configuração foi implantada.

## Segurança e backup

- Utilizar somente sistemas próprios ou ambientes com autorização.
- Não conectar máquinas vulneráveis do Cyber Lab à rede doméstica ou à Internet.
- Não publicar senhas, tokens, chaves privadas, backups ou dados pessoais.
- Sanitizar exports e capturas antes de enviar ao GitHub.
- Fazer backup das VMs e das configurações do MikroTik/switch para destino externo; snapshots não substituem backup.
- Testar restaurações e registrar evidências.

## Evolução futura

Quando a primeira etapa estiver estável e documentada, avaliar um segundo servidor físico para arquivos pessoais, fotos, documentos, filmes e séries. A expansão será documentada separadamente e não é requisito para iniciar os estudos.

---
Projeto de estudo independente — Home Lab de Infraestrutura, Redes e Cibersegurança.
