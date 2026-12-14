# Home Lab — Infraestrutura de Redes, Virtualização e Cibersegurança

[![Status](https://img.shields.io/badge/status-em%20planejamento-yellow)]()
[![Virtualização](https://img.shields.io/badge/virtualização-Proxmox%20VE-orange)]()
[![Áreas](https://img.shields.io/badge/áreas-Infraestrutura%20%7C%20Cibersegurança-blue)]()

## Sobre o projeto

Este repositório documenta o planejamento, a implantação e a evolução de um **Home Lab compacto**, destinado ao estudo prático de infraestrutura de TI, redes, virtualização, administração de servidores e cibersegurança.

O projeto será desenvolvido por etapas. Cada atividade deverá possuir objetivo, pré-requisitos, procedimento, testes, evidências, problemas encontrados e aprendizados. O repositório também servirá como portfólio técnico, distinguindo claramente o que está planejado do que foi efetivamente implantado e validado.

## Arquitetura prevista

- **Servidor 1:** serviços pessoais, arquivos, mídia e estratégia de backup.
- **Servidor 2:** laboratórios técnicos, Windows Active Directory, Samba Active Directory independente, SIEM/SOC e Cyber Lab.
- **MikroTik:** roteador e firewall físico principal.
- **Switch gerenciável TP-Link de 8 portas:** conectividade e segmentação por VLANs.
- **Proxmox VE:** virtualização dos servidores.
- **Wi-Fi:** equipamento dedicado, separado da função de firewall principal.
- **Proteção:** nobreak e cópia externa de backup.

Os Mini PCs serão preferencialmente usados, adquiridos com **32 GB de RAM já instalados**. Para o segundo servidor, será priorizada a possibilidade de expansão para 64 GB ou mais.

## Tecnologias e laboratórios previstos

| Tecnologia | Finalidade |
|---|---|
| Proxmox VE | Virtualização |
| MikroTik RouterOS | Roteamento, firewall, NAT e VLANs |
| Windows Server AD | Diretório Windows independente |
| Samba Active Directory | Diretório Samba independente |
| OpenMediaVault | Arquivos e compartilhamentos |
| Jellyfin | Biblioteca pessoal de mídia |
| Kali Linux + Metasploitable | Exercícios em Cyber Lab isolado |
| pfSense | Estudos virtuais de firewall |
| Zabbix + Grafana | Monitoramento e visualização |
| Wazuh / outras soluções SIEM | Estudos de segurança, conforme recursos |

## Documentação

Consulte o [Índice completo da documentação](docs/INDEX.md). Ele reúne planejamento físico, rede, virtualização, serviços, identidade, cibersegurança, monitoramento, backup, operação e portfólio.

## Metodologia

Cada laboratório deverá registrar:
1. Objetivo e escopo.
2. Pré-requisitos e recursos.
3. Arquitetura e planejamento.
4. Instalação e configuração passo a passo.
5. Testes de validação.
6. Evidências sanitizadas.
7. Problemas encontrados e soluções.
8. Resultados, aprendizados e melhorias futuras.

## Segurança

- Os testes serão realizados somente em sistemas próprios ou autorizados.
- Kali e alvos vulneráveis permanecerão em rede isolada, sem exposição acidental à rede doméstica ou à Internet.
- Não publicar senhas, tokens, chaves privadas, dados pessoais, IPs públicos ou backups com informações sensíveis.
- Configurações e evidências devem ser revisadas e sanitizadas antes de cada commit.

## Status do projeto

**Fase atual: planejamento e estruturação da documentação.** A criação dos documentos não significa que os equipamentos foram adquiridos ou que os serviços estão instalados. Uma etapa somente será marcada como concluída após execução, testes e registro de evidências.

## Objetivo do portfólio

Apresentar uma infraestrutura de estudos documentada e reproduzível, demonstrando planejamento, configuração, validação, segurança, resolução de problemas e evolução técnica.

---
Projeto de estudo independente — Home Lab de Infraestrutura de Redes, Virtualização e Cibersegurança.
