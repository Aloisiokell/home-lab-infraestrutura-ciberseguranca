# Índice da documentação do Home Lab

Este índice separa a **Fase 1 (laboratório inicial)** das expansões futuras. Os documentos são planejamento até que uma execução seja testada e acompanhada de evidências.

## 00 — Projeto
- [Documento mestre de infraestrutura — Fase 1](00-projeto/documento-mestre-infraestrutura.md)
- [Apresentação e visão geral](00-projeto/apresentacao.md)
- [Escopo técnico da Fase 1 — documento principal](00-projeto/escopo-fase-1.md)
- [Objetivos](00-projeto/objetivos.md)
- [Inventário](00-projeto/inventario.md)
- [Cronograma](00-projeto/cronograma.md)
- [Evolução e melhorias futuras](00-projeto/evolucao-e-melhorias.md)
- [Controle de implantação e critérios de validação](00-projeto/controle-implantacao.md)

## 01 — Infraestrutura física
- [Dimensionamento do Mini PC único](01-infraestrutura/01-dimensionamento-minipc.md)
- [MikroTik](01-infraestrutura/02-roteador-mikrotik.md)
- [Switch gerenciável](01-infraestrutura/03-switch-gerenciavel.md)
- [Mini rack e patch panel](01-infraestrutura/04-mini-rack-organizacao.md)
- [Energia, nobreak e cabeamento](01-infraestrutura/05-energia-nobreak-cabeamento.md)
- [Topologia física e lógica](01-infraestrutura/06-topologia-fisica-logica.md)

## 02 — Rede
- [Política de arquitetura e segmentação](02-rede/00-politica-geral-arquitetura-segmentacao.md)
- [Plano de endereçamento e VLANs](02-rede/01-plano-enderecamento-vlans.md)

## 03 — Virtualização
- [Instalação e baseline Proxmox VE](03-virtualizacao/01-proxmox-instalacao-baseline.md)
- [Padrões de VMs e containers](03-virtualizacao/02-padroes-vm-containers.md)

## 04 — Identidade
- [Visão geral dos laboratórios](05-identidade/00-visao-geral-laboratorios-identidade.md)
- [Windows Active Directory](05-identidade/01-windows-active-directory.md)
- [Samba Active Directory independente](05-identidade/02-samba-active-directory.md)
- [Operação alternada Windows/Samba](05-identidade/03-operacao-alternada-laboratorios.md)

## 05 — Cibersegurança
- [Cyber Lab e isolamento](06-ciberseguranca/01-cyber-lab-isolamento.md)
- [SIEM/SOC — expansão futura](06-ciberseguranca/02-siem-soc-planejamento.md)

## 06 — Monitoramento
- [Zabbix](07-monitoramento/01-zabbix.md)
- [Grafana](07-monitoramento/02-grafana.md)

## 07 — Backup e recuperação
- [Política de backup](08-backup-recuperacao/01-politica-backup.md)
- [Backup do Proxmox](08-backup-recuperacao/02-procedimento-backup-proxmox.md)
- [Restauração](08-backup-recuperacao/03-procedimento-restauracao.md)

## 08 — Operação e portfólio
- [Manutenção e atualizações](09-operacao/01-manutencao-atualizacoes.md)
- [Troubleshooting e incidentes](09-operacao/02-troubleshooting-registro-incidentes.md)
- [Modelo de relatório de laboratório](10-portfolio/01-modelo-relatorio-laboratorio.md)
- [Inventário de evidências](10-portfolio/02-inventario-evidencias.md)

## Expansões futuras (não fazem parte da Fase 1)
- Servidor físico adicional para arquivos, fotos, documentos, filmes e séries.
- OpenMediaVault e Jellyfin.
- SIEM/SOC mais pesado, Wazuh e Security Onion.
- pfSense virtual para estudos comparativos.
- Aumento de memória e armazenamento conforme necessidade comprovada.

## Diretórios de apoio
- `diagrams/`: diagramas físicos, lógicos e de virtualização.
- `configs/`: exemplos sanitizados, sem credenciais.
- `evidence/`: capturas e resultados de testes sem dados sensíveis.
- `portfolio/`: relatórios de atividades efetivamente concluídas.
