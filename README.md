# Home Lab – Infraestrutura de Redes, Virtualização e Cibersegurança

[![Status](https://img.shields.io/badge/status-em%20planejamento-yellow)]()
[![Plataforma](https://img.shields.io/badge/virtualiza%C3%A7%C3%A3o-Proxmox%20VE-orange)]()
[![Área](https://img.shields.io/badge/%C3%A1rea-Infraestrutura%20%7C%20Ciberseguran%C3%A7a-blue)]()

## Sobre o projeto

Este repositório documenta o planejamento, a implantação e a evolução de um **Home Lab compacto**, desenvolvido para estudos práticos de infraestrutura de TI, redes, virtualização, administração de servidores e cibersegurança.

A proposta é construir o ambiente gradualmente, registrar as decisões técnicas e validar cada etapa por meio de testes e evidências. O laboratório também será utilizado como portfólio técnico, apresentando atividades efetivamente realizadas sem confundir planejamento com implementação concluída.

## Objetivos

- Planejar e montar uma infraestrutura física compacta, organizada e de baixo consumo.
- Estudar roteamento, firewall, NAT, DHCP e segmentação de rede com MikroTik.
- Configurar um switch gerenciável e estudar VLANs.
- Implantar o Proxmox VE para virtualização e administração dos ambientes.
- Criar ambientes de diretório independentes: **Windows Active Directory** e **Samba Active Directory**.
- Estudar usuários, grupos, permissões e políticas de cada ambiente.
- Construir um laboratório de cibersegurança isolado para exercícios controlados com Kali Linux e Metasploitable.
- Implantar monitoramento de infraestrutura com Zabbix e, em etapa planejada, Grafana.
- Documentar procedimentos, testes, resultados, dificuldades e aprendizados.
- Planejar backup, restauração e expansão da infraestrutura.

## Escopo e arquitetura planejada

A arquitetura será definida e validada por etapas. A intenção é separar os serviços pessoais dos ambientes destinados aos estudos técnicos, evoluindo para servidores físicos distintos conforme o dimensionamento e a aquisição dos equipamentos.

### Componentes e tecnologias em estudo

| Componente | Finalidade |
|---|---|
| MikroTik | Roteamento, firewall e gerenciamento da rede |
| Switch gerenciável Gigabit | Conectividade e segmentação por VLAN |
| Proxmox VE | Plataforma de virtualização |
| Windows Server / Active Directory | Estudo independente de domínio, usuários, grupos e políticas |
| Samba Active Directory | Estudo independente de domínio, usuários, grupos e permissões |
| Kali Linux | Estações e ferramentas para exercícios de segurança autorizados |
| Metasploitable | Alvo vulnerável intencional para laboratório isolado |
| Zabbix | Monitoramento de disponibilidade e recursos |
| Grafana | Visualização de indicadores, conforme evolução do projeto |

**Atenção:** modelos definitivos, quantidade de servidores, memória, armazenamento, endereçamento IP, VLANs e topologia serão registrados nos documentos de planejamento após validação. Não considerar itens planejados como equipamentos já adquiridos ou serviços já implantados.

## repositório Organização do 

- `docs/`: documentação técnica, planejamento e procedimentos.
- `diagrams/`: arquitetura, topologia de rede e virtualização.
- `configs/`: exemplos de configuração revisados e sem dados sensíveis.
- `evidence/`: capturas de tela, resultados de testes e evidências da implantação.
- `portfolio/`: apresentação dos laboratórios concluídos e resultados consolidados.

A estrutura será preenchida progressivamente, conforme cada etapa for executada.

## Metodologia de cada laboratório

Cada atividade deverá registrar:

1. Objetivo e escopo.
2. Pré-requisitos e recursos necessários.
3. Arquitetura e planejamento.
4. Instalação e configuração passo a passo.
5. Testes de validação.
6. Evidências obtidas.
7. Problemas encontrados e soluções aplicadas.
8. Resultados, aprendizados e melhorias futuras.

## Etapas de implantação

1. Planejamento e inventário dos equipamentos.
2. Montagem física do mini rack e organização do cabeamento.
3. Configuração do MikroTik: firewall, NAT, DHCP e recursos de rede.
4. Configuração do switch e segmentação por VLANs.
5. Instalação e configuração do Proxmox VE.
6. Implantação e documentação do Windows Active Directory.
7. Implantação e documentação independente do Samba Active Directory.
8. Construção do Cyber Lab com rede isolada.
9. Implantação do monitoramento com Zabbix e evolução com Grafana.
10. Testes, documentação final e consolidação do portfólio.

As etapas poderão ser ajustadas conforme os equipamentos disponíveis e os resultados dos testes. A execução será gradual; não é necessário manter todas as máquinas virtuais ligadas ao mesmo tempo.

## Segurança e uso responsável

- Os testes de cibersegurança serão realizados somente em ambientes próprios, autorizados e isolados.
- O laboratório de pentest deverá permanecer separado da rede de uso cotidiano, sem exposição acidental de máquinas vulneráveis à Internet ou à rede doméstica.
- Não publicar senhas, tokens, chaves privadas, dados pessoais, endereços públicos, arquivos de backup com credenciais ou configurações sensíveis.
- Revisar arquivos e capturas de tela antes de adicioná-los ao repositório.
- Utilizar dados fictícios nos exemplos e relatórios públicos.

## Status atual

**Fase: planejamento e organização do repositório.**

A criação deste README é a primeira entrega documental. A infraestrutura física, os serviços e os laboratórios somente serão marcados como concluídos após implantação e validação documentadas.

## Objetivo do portfólio

Ao final, este repositório deverá demonstrar o processo de construção de um ambiente de estudos de infraestrutura e cibersegurança, com documentação reproduzível, diagramas, configurações sanitizadas, evidências de testes e relatórios técnicos.

---

**Projeto de estudo independente – Home Lab de Infraestrutura de Redes, Virtualização e Cibersegurança.**


## Evolução prevista

O projeto será desenvolvido por etapas. A arquitetura inicial é uma base de aprendizado e poderá receber melhorias conforme os testes, a disponibilidade de recursos e as necessidades identificadas.

Como expansão futura, está prevista a possibilidade de adicionar **mais um servidor físico dedicado a filmes e séries, servidor de arquivos e armazenamento de backups**. Essa expansão será dimensionada e documentada em etapa própria; não faz parte de uma implantação já concluída.

Veja o [plano de evolução e melhorias](docs/00-projeto/evolucao-e-melhorias.md) para entender as fases, os critérios e os cuidados previstos.


## Política de backup e recuperação

O projeto também documenta a proteção dos arquivos pessoais, configurações e máquinas virtuais, incluindo frequência, retenção, cópias externas e testes de restauração. Consulte a [Política de Backup](docs/10-backup/politica-de-backup.md) e o [Procedimento de Backup e Restauração](docs/10-backup/procedimento-backup-restauracao.md).

Os parâmetros publicados são uma proposta inicial e serão ajustados após a definição dos equipamentos e da capacidade de armazenamento.


## Planejamento da infraestrutura física

O planejamento técnico da infraestrutura inicial está documentado em [Planejamento Técnico da Infraestrutura Física](docs/01-infraestrutura/planejamento-tecnico-infraestrutura.md). O documento reúne dimensionamento dos Mini PCs, MikroTik, switch gerenciável, mini rack, energia, cabeamento, topologia física e estimativa inicial de custos. Os equipamentos permanecem classificados como planejados até serem adquiridos e validados.
