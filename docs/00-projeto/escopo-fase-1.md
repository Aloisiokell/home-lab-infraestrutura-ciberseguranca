# Escopo técnico — Home Lab Fase 1

**Status:** Planejamento  
**Versão:** 1.0  
**Premissa operacional:** o laboratório será ligado somente durante as sessões de estudo.

## 1. Objetivo

Montar uma infraestrutura doméstica compacta, simples de operar e de custo inicial controlado, com um único Mini PC virtualizando laboratórios de redes, identidade e cibersegurança. Todo o planejamento, implantação, configuração, validação e aprendizado será registrado neste repositório.

## 2. Escopo aprovado para a Fase 1

| Componente | Quantidade | Requisito inicial | Função |
|---|---:|---|---|
| MikroTik | 1 | Modelo a definir conforme portas, desempenho e recursos RouterOS | Roteador, firewall, NAT, DHCP, roteamento e VLANs |
| Switch gerenciável | 1 | 8 portas Gigabit como referência; VLAN 802.1Q | Conectividade cabeada e segmentação |
| Mini PC | 1 | Lenovo ThinkCentre Tiny ou LG equivalente; usado | Host único do laboratório |
| Processador | 1 | Intel Core i5 de 10ª geração | Virtualização dos ambientes de estudo |
| Memória | 32 GB | Já instalada na compra | Recursos das VMs e do Proxmox |
| SSD | 1 | NVMe de 1 TB recomendado | Proxmox, VMs, templates e snapshots |
| Mini rack | 1 | Dimensão compatível com switch, MikroTik, patch panel e bandeja | Organização física |
| Patch panel | 1 | Número de portas conforme cabeamento; 12/24 portas a avaliar | Terminação e identificação dos cabos |
| Acessórios | Conforme necessidade | Bandeja, organizadores, patch cords e etiquetas | Montagem e identificação |
| Backup externo | 1 | HDD USB com capacidade dimensionada para as VMs | Cópia independente dos backups |
| Nobreak | Futuro/avaliar | Dimensionar pela carga real | Desligamento seguro e proteção elétrica |

A escolha do MikroTik e do switch será fechada depois de confirmar orçamento, modelo exato, portas, suporte a VLAN e compatibilidade entre equipamentos. Não comprar somente pelo nome comercial.

## 3. Mini PC: critérios obrigatórios

- Ser Lenovo ThinkCentre Tiny ou Mini PC LG equivalente, com modelo completo identificado.
- Intel Core i5 de 10ª geração; priorizar modelos com 6 núcleos/12 threads, como i5-10400T ou i5-10500T, quando suportados pelo equipamento.
- 32 GB de RAM já instalados no momento da compra.
- SSD NVMe de 1 TB recomendado; 512 GB é o mínimo para iniciar, mas reduz a margem para várias VMs.
- Intel VT-x habilitável na BIOS/UEFI.
- VT-d/IOMMU desejável, caso seja necessário estudar passthrough.
- Ethernet Gigabit.
- BIOS/UEFI acessível, sem senha desconhecida.
- Refrigeração, fonte e SSD em bom estado.
- Confirmar no manual do SKU exato o limite de memória, quantidade de slots, armazenamento e compatibilidade. Não presumir que todo modelo aceita expansão para 64 GB.

A compra será precedida por comparação de pelo menos três anúncios e checklist de recebimento. A configuração de 32 GB é a base de início; expansão de RAM poderá ser avaliada no futuro se o modelo permitir.

## 4. Função dos equipamentos

### MikroTik

Será o único roteador/firewall dedicado da arquitetura inicial. As configurações a estudar e documentar incluem:

- WAN e LAN;
- NAT de saída;
- DHCP e DNS, conforme decisão de arquitetura;
- firewall de entrada e encaminhamento;
- roteamento entre redes;
- VLANs, quando necessárias;
- administração segura e backup de configuração;
- logs e testes de conectividade.

Não será utilizado pfSense como firewall principal. O pfSense virtual fica fora do escopo inicial e poderá ser adicionado como exercício futuro, sem substituir o MikroTik físico.

### Switch gerenciável

- Distribuirá a conectividade cabeada.
- Transportará VLANs quando implementadas.
- Terá portas identificadas e documentadas.
- Será gerenciado somente a partir de acesso administrativo autorizado.

### Mini rack e patch panel

O rack acomodará os equipamentos e a bandeja do Mini PC. O patch panel é passivo: cada porta do switch será ligada à porta correspondente do patch panel por um patch cord; a partir do patch panel saem os cabos permanentes para tomadas/pontos de rede. Um Mini PC instalado dentro do rack poderá conectar-se diretamente ao switch.

## 5. Plataforma de virtualização

Proxmox VE será instalado diretamente no Mini PC. A configuração inicial contemplará:

- armazenamento local em SSD;
- bridge de gerenciamento/rede principal;
- bridge virtual interna dedicada ao Cyber Lab, sem porta física;
- modelos de VM, nomes padronizados e limites de memória;
- acesso administrativo restrito;
- atualização e backup documentados.

O host Proxmox será desligado quando a sessão de estudos terminar. Portanto, as VMs, Zabbix e Grafana também ficarão indisponíveis fora das sessões. Não será prometido monitoramento 24x7 nesta etapa.

## 6. Laboratórios virtuais

Os laboratórios serão independentes e executados em momentos diferentes para respeitar os 32 GB de RAM.

| Cenário | Máquinas virtuais | Objetivo |
|---|---|---|
| Windows AD | Uma VM Windows Server com AD DS | Domínio, DNS, usuários, grupos, OUs, permissões e estudo de políticas |
| Samba AD | Uma VM Linux Server com Samba AD DC | Domínio Samba independente, DNS, Kerberos, usuários, grupos e permissões |
| Cyber Lab | Kali Linux + alvo(s) de treinamento | Exercícios autorizados em rede isolada |
| Monitoramento | Uma VM Linux com Zabbix e Grafana, dimensionada após escolher versões | Monitorar MikroTik, switch e Proxmox durante o funcionamento do laboratório |

A VM do Windows AD deverá estar desligada quando o Samba AD for utilizado, e vice-versa. Não unir os dois ambientes em um único domínio. Na fase inicial, não será obrigatória a criação de máquinas clientes para os laboratórios de identidade; a limitação de validação de GPOs em clientes deverá ser registrada.

A VM de monitoramento poderá ser ligada quando houver necessidade de monitorar a sessão. Se a memória ficar apertada, o monitoramento será desligado durante os cenários mais pesados. Zabbix e Grafana não serão tratados como serviço permanente enquanto o único host ficar desligado.

## 7. Isolamento do Cyber Lab

- Criar no Proxmox uma bridge interna sem interface física/uplink.
- Conectar Kali e os alvos somente a essa bridge.
- Não criar port forwarding para alvos vulneráveis.
- Não permitir rota para a rede doméstica.
- Testar conectividade entre as VMs do exercício e ausência de conectividade externa.
- Desligar o cenário ao final da prática.

Uma VLAN no switch não substitui a bridge interna isolada. O desenho deve comprovar que o tráfego do alvo vulnerável não sai para a rede física.

## 8. Backup e recuperação

O backup inicial deverá contemplar:

1. Backups das VMs do Proxmox para HDD externo ou outro destino independente.
2. Export/backup das configurações do MikroTik após mudanças.
3. Export/cópia da configuração do switch, se o modelo permitir.
4. Cópia da documentação e dos diagramas do GitHub.
5. Teste periódico de restauração de pelo menos uma VM.

O HDD externo será conectado durante a sessão de backup e desconectado após confirmar a cópia. Snapshot não é backup. O GitHub não receberá imagens de disco, backups de VM, senhas ou exports não sanitizados.

A política detalhada definirá frequência, retenção, criptografia, RPO/RTO e checklist de restauração.

## 9. Topologia física de referência

```text
                 INTERNET
                    |
          Modem/ONT da operadora
                    |
             WAN - MikroTik
             LAN / Firewall
                    |
             Switch gerenciável
              |      |      |
              |      |      +---- Patch cord ---- Patch panel
              |      |                              |
              |      |                         Pontos de rede
              |      |
              |      +---- Mini PC (se estiver no rack)
              |
              +---- Outras portas / equipamentos autorizados

                Mini PC
                  |
               Proxmox
        __________|____________
       |          |            |
    Windows AD  Samba AD   Cyber Lab
     (VM)         (VM)     (bridge interna)
       |
   Zabbix + Grafana (VM de monitoramento, sob demanda)
```

A representação lógica será detalhada em diagrama próprio, incluindo a bridge isolada, redes de gerenciamento e redes dos laboratórios. VLAN IDs, sub-redes e portas serão definidos após identificar os modelos dos equipamentos e a rede do provedor.

## 10. Fora do escopo inicial

Os itens abaixo ficam para uma fase futura, sem instalação ou compra agora:

- segundo Mini PC/servidor físico;
- servidor de arquivos pessoais;
- OpenMediaVault;
- Jellyfin e biblioteca de filmes/séries;
- serviço doméstico permanente/24x7;
- Wazuh, SIEM/SOC completo e Security Onion;
- pfSense virtual;
- cluster, alta disponibilidade e armazenamento compartilhado.

A expansão futura deverá ter documento próprio e não deve obrigar a comprar hardware acima da necessidade atual.

## 11. Etapas de implantação

1. Aprovar este escopo e revisar os requisitos.
2. Fechar MikroTik, switch, Mini PC, rack e patch panel.
3. Desenhar topologia física, lógica e mapa de portas.
4. Montar rack, cabeamento e identificação.
5. Configurar MikroTik e switch, validando acesso, NAT e firewall.
6. Instalar Proxmox e configurar redes virtuais.
7. Criar e validar Windows AD.
8. Criar e validar Samba AD independente.
9. Criar e validar Cyber Lab isolado.
10. Instalar Zabbix e Grafana e testar coleta durante as sessões.
11. Configurar backup externo e executar restauração de teste.
12. Consolidar evidências e relatório de portfólio.

Cada etapa terá checklist, evidências e status. Só marcar como validada depois da execução.

## 12. Critérios de aceite da Fase 1

- [ ] Topologia física e lógica atualizada.
- [ ] Equipamentos e modelos registrados no inventário.
- [ ] MikroTik com NAT, firewall e acesso administrativo protegido testados.
- [ ] Switch gerenciável com portas identificadas e VLANs validadas, se implantadas.
- [ ] Proxmox instalado e com backup de configuração.
- [ ] Windows AD e Samba AD funcionando em laboratórios separados.
- [ ] Cyber Lab sem conectividade com a rede doméstica/Internet.
- [ ] Zabbix coleta métricas e Grafana apresenta dashboards durante a sessão.
- [ ] Backup externo realizado e restauração testada.
- [ ] Relatório final e evidências sanitizadas publicados no repositório.

## 13. Estado do projeto

**Planejamento.** Nenhum item será marcado como adquirido, instalado ou validado até que exista evidência correspondente.
