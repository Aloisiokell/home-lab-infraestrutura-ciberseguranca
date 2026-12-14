# Observações do Projeto Inicial e Plano de Evolução

## 1. Visão do projeto inicial

O Home Lab será construído de forma gradual, com foco em aprendizado prático, organização, segurança e documentação. A primeira versão não pretende entregar uma infraestrutura definitiva ou de grande porte. O objetivo é iniciar com os recursos essenciais, validar a arquitetura e adquirir experiência em cada etapa.

O escopo inicial prioriza:

- Montagem e organização da infraestrutura física compacta.
- Configuração da rede com MikroTik e switch gerenciável.
- Instalação do Proxmox VE e aprendizado de virtualização.
- Criação dos ambientes de estudo Windows Active Directory e Samba Active Directory, separados entre si.
- Construção de um Cyber Lab isolado para exercícios controlados.
- Implantação gradual de monitoramento, documentação e rotinas de backup.

A quantidade de equipamentos e os recursos de hardware poderão ser ajustados depois que os requisitos forem testados na prática.

## 2. Projeto em evolução

Este repositório representa um projeto vivo. A arquitetura apresentada inicialmente é uma base de partida e poderá receber melhorias, correções e novos componentes ao longo do tempo.

As mudanças deverão ser registradas com:

- Motivo da alteração.
- Benefício esperado.
- Recursos necessários.
- Impacto na rede, no consumo de energia e no armazenamento.
- Procedimento de implantação e validação.
- Atualização dos diagramas e documentos afetados.

As melhorias serão feitas sem perder o histórico das decisões anteriores. Uma funcionalidade só será indicada como implantada depois de instalada e testada.

## 3. Expansão futura: servidor dedicado a mídia e arquivos

Como evolução do projeto, está prevista a possibilidade de adicionar **mais um servidor físico**, dedicado aos serviços pessoais de armazenamento e entretenimento.

Esse servidor adicional poderá concentrar:

- **Filmes e séries:** serviço de biblioteca e streaming pessoal, como Jellyfin.
- **Servidor de arquivos:** armazenamento organizado de documentos, fotos e outros arquivos pessoais.
- **Backup:** armazenamento de cópias de segurança dos dados e, conforme o desenho final, de backups das máquinas virtuais e configurações do laboratório.

A separação desses serviços em um equipamento próprio permitirá evoluir a capacidade de armazenamento sem misturar desnecessariamente os serviços pessoais com os ambientes de estudo e testes de cibersegurança.

A definição final dependerá de avaliação de capacidade, discos, redundância, consumo elétrico, disponibilidade, orçamento e estratégia de cópias externas. O servidor de arquivos e o servidor de backup não devem ser tratados como a única cópia dos dados: será necessário planejar cópias adicionais e testar periodicamente a restauração.

## 4. Evolução por fases

| Fase | Direção planejada | Situação |
|---|---|---|
| 1 | Planejar e documentar o Home Lab inicial | Em planejamento |
| 2 | Montar a infraestrutura física e a rede | A executar |
| 3 | Instalar Proxmox e iniciar os laboratórios | A executar |
| 4 | Implantar e validar os ambientes de diretório e Cyber Lab | A executar |
| 5 | Melhorar monitoramento, segurança e procedimentos de backup | Evolução planejada |
| 6 | Adicionar servidor físico para mídia, arquivos e backup | Expansão futura |

As fases não representam prazos fixos. A ordem poderá mudar conforme disponibilidade de equipamentos e resultados dos testes.

## 5. Princípios para as próximas melhorias

1. Priorizar estabilidade e segurança antes de adicionar novos serviços.
2. Dimensionar memória, processador e armazenamento conforme a carga real.
3. Manter o laboratório de pentest isolado da rede doméstica e dos dados pessoais.
4. Separar, sempre que possível, serviços pessoais e ambientes de experimentação.
5. Manter cópias de segurança em destinos distintos e realizar testes de restauração.
6. Atualizar diagramas, inventário e procedimentos sempre que a arquitetura mudar.
7. Registrar claramente o que está planejado, adquirido, instalado e validado.

## 6. Observação sobre o status

A expansão para um servidor adicional de filmes, séries, arquivos e backup é uma **possibilidade futura planejada**, não uma implantação já realizada. Modelos de equipamentos, capacidade dos discos, sistema operacional e ferramentas serão definidos em uma etapa própria, após levantamento dos requisitos.

---

**Nota:** o objetivo é evoluir o Home Lab com planejamento e documentação, mantendo o projeto viável, seguro e adequado ao aprendizado.
