# Portfólio técnico — Home Lab de Infraestrutura e Cibersegurança

Este diretório reúne relatórios das atividades realizadas no Home Lab. O objetivo é demonstrar planejamento, implementação, validação técnica, resolução de problemas e aprendizado prático.

## Situação atual

O projeto está em fase de planejamento e preparação da implantação. Os documentos de arquitetura e procedimentos não representam, por si só, equipamentos adquiridos ou configurações executadas.

## Como transformar uma atividade em item de portfólio

Para cada laboratório concluído:

1. Defina o objetivo e o escopo autorizado.
2. Registre os equipamentos, versões e recursos utilizados.
3. Descreva a arquitetura e o procedimento executado.
4. Registre os testes e os resultados esperados/obtidos.
5. Inclua capturas de tela sanitizadas.
6. Documente erros, diagnóstico e solução.
7. Registre limitações e melhorias futuras.
8. Atualize o status no [controle de implantação](../docs/00-projeto/controle-implantacao.md).

Use o [modelo de relatório de laboratório](../docs/10-portfolio/01-modelo-relatorio-laboratorio.md) e o [inventário de evidências](../docs/10-portfolio/02-inventario-evidencias.md).

## Áreas que o projeto pretende demonstrar

- Infraestrutura física e organização de rack.
- Redes, endereçamento, VLANs e firewall MikroTik.
- Virtualização com Proxmox VE.
- Windows Server e Active Directory.
- Linux e Samba Active Directory independente.
- Isolamento de laboratório de cibersegurança.
- Monitoramento com Zabbix e Grafana.
- Backup, restauração e documentação operacional.

Inclua uma tecnologia na descrição de experiência somente depois de executar e validar as atividades correspondentes.

## Descrição curta para currículo — utilizar após validação

> Planejamento e implementação de Home Lab para estudos de infraestrutura e cibersegurança, com virtualização Proxmox VE, administração de redes e firewall MikroTik, ambientes independentes Windows Active Directory e Samba AD, laboratório de testes isolado, monitoramento com Zabbix/Grafana e procedimentos de backup e restauração. Projeto documentado com diagramas, procedimentos técnicos e evidências de validação.

Adapte a descrição para refletir somente as atividades efetivamente realizadas.

## Estrutura sugerida para evidências

- `evidence/proxmox/`
- `evidence/mikrotik/`
- `evidence/active-directory/`
- `evidence/samba/`
- `evidence/cyber-lab/`

Antes de publicar, oculte senhas, tokens, nomes reais de usuários, endereços públicos, números de série e informações da rede doméstica. Não envie backups de máquinas virtuais ao GitHub.
