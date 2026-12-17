# Changelog

Alterações relevantes do repositório serão registradas neste arquivo.

## [0.8.0] - 2026-12-16

### Alterado
- Criada uma linha de trabalho simplificada para a Fase 1 com apenas um Mini PC ligado sob demanda.
- Definido como requisito do Mini PC: Lenovo ThinkCentre Tiny ou LG equivalente, Intel Core i5 de 10ª geração e 32 GB de RAM já instalados.
- Reorganizado o escopo para MikroTik, switch gerenciável, mini rack, patch panel, Proxmox, Windows AD, Samba AD independente, Cyber Lab isolado, Zabbix, Grafana e backup externo.
- Transferidos servidor de arquivos pessoal, filmes/séries, segundo servidor físico, OpenMediaVault, Jellyfin e SIEM/SOC pesado para expansão futura.
- Corrigida a representação do patch panel como componente passivo de terminação, não como equipamento em série entre switch e Mini PC.

### Adicionado
- Documento principal `docs/00-projeto/escopo-fase-1.md`.
- Índice reorganizado para distinguir a primeira etapa das expansões futuras.

### Observações
- Alterações preparadas na branch `simplificacao-fase-inicial`; a branch principal não foi alterada.
- O projeto continua em planejamento. Não há declaração de compra, instalação ou validação.
- Com 32 GB, os laboratórios serão executados por cenários alternados; o monitoramento ficará ativo somente enquanto o host estiver ligado.

## [0.7.0] - 2026-12-14

### Adicionado
- Política geral de arquitetura e segmentação de rede, independente de fabricante.
- Princípios de menor privilégio, negação por padrão, administração protegida e isolamento do Cyber Lab.
- Diretrizes de comunicação entre segmentos, responsabilidades por camada, etapas de implantação e matriz mínima de testes.

### Alterado
- Índice atualizado para incluir a nova política geral de rede.

### Observações
- A política permanece em planejamento; VLAN IDs, sub-redes, gateways, regras finais e equipamentos serão definidos e validados nas próximas etapas.
- A compatibilidade dos recursos dependerá dos modelos e versões de hardware/firmware selecionados.

## [0.6.0] - 2026-12-14

### Alterado
- Documento do roteador MikroTik ampliado com topologia, critérios técnicos e comparação entre RB5009UG+S+IN, L009UiGS-RM e hEX S (2025).
- Incluída recomendação provisória do RB5009UG+S+IN e alternativas conforme orçamento.
- Detalhados os requisitos de VLAN, firewall, isolamento do Cyber Lab, segurança operacional e validação.

### Observações
- A escolha do MikroTik permanece provisória; compra não autorizada nesta etapa.
- O RB5009UG+S+IN é a preferência técnica caso o orçamento comporte; o L009UiGS-RM é alternativa intermediária.
- Modelo e firmware do switch ainda precisam ser definidos para validar a compatibilidade de VLANs.

## [0.5.0] - 2026-12-14

### Alterado
- Documento de dimensionamento dos dois Mini PCs ampliado com requisitos de CPU, RAM, armazenamento, rede e virtualização.
- Definida a estratégia de operação por cenários no Servidor 2 enquanto houver somente 32 GB de RAM.
- Incluídos modelos de referência para pesquisa, critérios de avaliação de equipamentos usados e checklist de recebimento.

### Observações
- A compra continua pendente; os modelos citados são referências e precisam ser validados pelo SKU exato.
- Os dois Mini PCs devem ser adquiridos com 32 GB de RAM já instalados.
- O Servidor 2 deverá permitir expansão confirmada para pelo menos 64 GB.
- Valores de anúncios são referências pontuais, não cotações garantidas.

## [0.4.0] - 2026-12-14

### Adicionado
- Procedimento de operação alternada entre os laboratórios Windows Active Directory e Samba Active Directory.
- Regras de inicialização e desligamento, planejamento de recursos, cuidados com DNS/IP, checklist e modelo de registro de sessão.

### Alterado
- Índice atualizado com o procedimento de operação alternada dos laboratórios de identidade.

### Observações
- A execução alternada foi planejada para reduzir o consumo de memória RAM na fase inicial.
- Os dois controladores permanecem independentes e não devem ficar ativos simultaneamente nesta etapa.
- O procedimento continua em planejamento e deverá ser revisado após a definição de hardware, endereçamento e configuração do Proxmox.

## [0.3.0] - 2026-12-14

### Adicionado
- Visão geral dos laboratórios independentes Windows AD DS e Samba AD DC.
- Procedimentos planejados para instalação, promoção/provisionamento, validação, objetos, políticas, backup e evidências.
- Referências oficiais Microsoft e Ubuntu/Samba.

### Alterado
- Índice atualizado com a visão geral dos laboratórios de identidade.
- Documentação de identidade detalhada com comandos de referência, checklists e limites dos testes sem máquinas clientes.

### Observações
- Os domínios, hostnames e sistemas operacionais indicados são propostas didáticas, ainda não implantadas.
- IPs, VLANs e recursos de VM permanecem pendentes da conclusão do dimensionamento e do plano de rede.
- Não há declaração de aquisição ou instalação concluída.

## [0.2.0] - 2026-12-14

### Adicionado
- Índice central da documentação técnica em `docs/INDEX.md`.
- Planejamento de Mini PCs, MikroTik, switch, mini rack, energia, cabeamento e topologia.
- Plano de endereçamento IP e VLANs.
- Procedimentos-base de instalação do Proxmox e padronização de VMs/containers.
- Documentação de OpenMediaVault e Jellyfin.
- Documentação independente para Windows Active Directory e Samba Active Directory.
- Planejamento de Cyber Lab isolado, SIEM/SOC e pfSense virtual.
- Documentação de Zabbix e Grafana.
- Política de backup, procedimento de backup Proxmox e procedimento de restauração.
- Modelos de manutenção, troubleshooting, relatórios de laboratório e inventário de evidências.

### Alterado
- README reorganizado para apontar para o índice atual da documentação.
- Reforçada a distinção entre planejamento, configuração, teste e documentação.

### Observações
- Os documentos são modelos iniciais e permanecem em planejamento.
- Modelos, endereçamento, recursos e configurações definitivas serão preenchidos após validação técnica.
- Nenhuma aquisição ou implantação é declarada como concluída.
