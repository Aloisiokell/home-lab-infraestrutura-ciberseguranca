# Índice da documentação do Home Lab

Este índice reúne os documentos de planejamento, configuração, operação e portfólio. Todos os arquivos começam como modelos de planejamento; atualizar o status somente após execução e validação.

## 00 — Projeto
- [Apresentação](00-projeto/apresentacao.md)
- [Objetivos e escopo](00-projeto/objetivos.md)
- [Inventário](00-projeto/inventario.md)
- [Cronograma](00-projeto/cronograma.md)

## 01 — Infraestrutura física
- [Dimensionamento dos Mini PCs](01-infraestrutura/01-dimensionamento-minipc.md)
- [Roteador MikroTik](01-infraestrutura/02-roteador-mikrotik.md)
- [Switch gerenciável](01-infraestrutura/03-switch-gerenciavel.md)
- [Mini rack](01-infraestrutura/04-mini-rack-organizacao.md)
- [Energia, nobreak e cabeamento](01-infraestrutura/05-energia-nobreak-cabeamento.md)
- [Topologia física e lógica](01-infraestrutura/06-topologia-fisica-logica.md)

## 02 — Rede
- [Política geral de arquitetura e segmentação](02-rede/00-politica-geral-arquitetura-segmentacao.md)
- [Endereçamento IP e VLANs](02-rede/01-plano-enderecamento-vlans.md)

## 03 — Virtualização
- [Instalação e baseline Proxmox VE](03-virtualizacao/01-proxmox-instalacao-baseline.md)
- [Padrões de VMs e containers](03-virtualizacao/02-padroes-vm-containers.md)

## 04 — Serviços pessoais
- [OpenMediaVault](04-servicos/01-openmediavault-arquivos.md)
- [Jellyfin](04-servicos/02-jellyfin-servidor-midia.md)

## 05 — Identidade
- [Visão geral dos laboratórios de identidade](05-identidade/00-visao-geral-laboratorios-identidade.md)
- [Windows Active Directory](05-identidade/01-windows-active-directory.md)
- [Samba Active Directory independente](05-identidade/02-samba-active-directory.md)
- [Operação alternada dos laboratórios](05-identidade/03-operacao-alternada-laboratorios.md)

## 06 — Cibersegurança
- [Cyber Lab e isolamento](06-ciberseguranca/01-cyber-lab-isolamento.md)
- [Planejamento SIEM/SOC](06-ciberseguranca/02-siem-soc-planejamento.md)
- [pfSense virtual para estudos](06-ciberseguranca/03-pfsense-laboratorio-virtual.md)

## 07 — Monitoramento
- [Zabbix](07-monitoramento/01-zabbix.md)
- [Grafana](07-monitoramento/02-grafana.md)

## 08 — Backup e recuperação
- [Política de backup](08-backup-recuperacao/01-politica-backup.md)
- [Backup do Proxmox](08-backup-recuperacao/02-procedimento-backup-proxmox.md)
- [Procedimento de restauração](08-backup-recuperacao/03-procedimento-restauracao.md)

## 09 — Operação
- [Manutenção e atualizações](09-operacao/01-manutencao-atualizacoes.md)
- [Troubleshooting e incidentes](09-operacao/02-troubleshooting-registro-incidentes.md)

## 10 — Portfólio
- [Modelo de relatório de laboratório](10-portfolio/01-modelo-relatorio-laboratorio.md)
- [Inventário de evidências](10-portfolio/02-inventario-evidencias.md)

## Diretórios de apoio
- `diagrams/`: diagramas físicos, lógicos e de virtualização.
- `configs/`: exemplos sanitizados, sem credenciais.
- `evidence/`: capturas e resultados de testes sem dados sensíveis.
- `portfolio/`: relatórios finais de atividades concluídas.
