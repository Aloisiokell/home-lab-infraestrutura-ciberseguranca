# Documento mestre de infraestrutura — Home Lab Fase 1

**Status:** Planejamento técnico  
**Revisão:** 1.0  
**Data:** 2026-12-16  
**Escopo:** um único Mini PC com 32 GB de RAM, ligado durante as sessões de estudo.

> Este documento consolida a arquitetura de referência. Não comprova compra, instalação ou configuração. Um item só deve ser marcado como validado após execução, teste e registro de evidências.

## 1. Objetivo e princípios

Construir uma infraestrutura doméstica compacta e didática para estudar redes, firewall, virtualização, serviços de diretório Windows e Linux, cibersegurança, monitoramento e recuperação de dados. O repositório também será um portfólio técnico.

Princípios:
- Começar com apenas um Mini PC físico usado, com 32 GB de RAM já instalados.
- Preferir Intel Core i5 de 10ª geração ou superior e possibilidade de expansão para 64 GB ou mais.
- Preferir SSD NVMe de 1 TB; 500 GB poderá ser considerado após avaliar preço e capacidade.
- Executar laboratórios em momentos diferentes, respeitando a memória disponível.
- Manter Windows Active Directory e Samba Active Directory em ambientes independentes.
- Não criar máquinas clientes para a etapa inicial de estudo dos diretórios; documentar limitações dos testes que dependam de cliente.
- Usar MikroTik físico como roteador/firewall principal e switch gerenciável.
- Manter o Cyber Lab em bridge virtual interna sem conexão física.
- Fazer backup externo e testar restauração.
- Não dimensionar a primeira fase como datacenter nem manter todos os serviços ligados continuamente.

## 2. Escopo da Fase 1

| Componente | Papel | Requisito ou decisão |
|---|---|---|
| MikroTik | Roteador e firewall principal | Modelo a definir; RouterOS v7; conferir recursos e portas |
| Switch gerenciável | Distribuição cabeada | TP-Link ou equivalente, 8 portas, VLAN 802.1Q confirmada |
| Mini PC | Host de virtualização | Usado, Core i5 10ª geração ou superior, 32 GB RAM já instalados |
| SSD | Sistema e VMs | NVMe; preferência por 1 TB |
| Proxmox VE | Hipervisor | Um host, operação sob demanda |
| Windows Server | Estudo de AD | Domínio de laboratório independente |
| Linux Samba | Estudo de Samba AD | Domínio independente do Windows |
| Cyber Lab | Exercícios de segurança | Kali e alvo(s) vulneráveis em rede virtual isolada |
| Zabbix/Grafana | Monitoramento | Durante sessões, conforme recursos disponíveis |
| HDD externo | Backup | Destino externo para backups e cópias sanitizadas |
| Nobreak | Proteção elétrica | Dimensionar após conhecer consumo real |
| Mini rack e acessórios | Organização | Definir medidas após selecionar os equipamentos |

### Fora da primeira fase

Segundo servidor físico; servidor permanente de arquivos/mídia; OpenMediaVault; Jellyfin; Wazuh/SIEM pesado; Security Onion; cluster ou alta disponibilidade. pfSense virtual poderá ser estudado futuramente, em ambiente controlado.

## 3. Topologia física de referência

~~~
                 INTERNET
                    |
             Modem/ONT da operadora
                    |
                  WAN
                MIKROTIK
          roteador / firewall
                  LAN
                    |
          SWITCH GERENCIÁVEL
             8 portas 802.1Q
              |           |
          Mini PC      Patch panel
          Proxmox      (passivo)
              |           |
        VMs e bridges   pontos de rede
~~~

Observações:
1. A conexão da operadora chega à WAN do MikroTik. O modo bridge ou roteado do equipamento da operadora será definido conforme o serviço e as condições do provedor.
2. A LAN do MikroTik conecta-se ao switch gerenciável.
3. O Mini PC conecta-se ao switch por Ethernet.
4. O patch panel é passivo: organiza e termina os cabos; não substitui o switch.
5. Um roteador Wi-Fi separado poderá atender os dispositivos sem fio, ligado a uma porta adequada conforme a topologia final.
6. O nobreak deverá proteger os equipamentos selecionados e permitir desligamento controlado.
7. Identificar cabos e portas nas duas extremidades.

## 4. Arquitetura lógica e segmentação

Os endereços IP e IDs de VLAN serão definidos no [Plano de endereçamento e VLANs](../02-rede/01-plano-enderecamento-vlans.md). Não considerar números como definitivos antes da revisão e da configuração real.

| Segmento | Finalidade | Acesso esperado |
|---|---|---|
| Administração | Gerenciar MikroTik, switch e Proxmox | Somente dispositivos administrativos autorizados |
| Doméstica/usuários | Dispositivos comuns | Internet e serviços explicitamente permitidos |
| Servidores/laboratórios | Serviços e VMs autorizados | Somente fluxos necessários |
| Cyber Lab | Kali e alvos de treinamento | Comunicação apenas dentro do laboratório |

Regras:
- Não expor WinBox, SSH, WebFig ou Proxmox diretamente à Internet.
- Restringir administração a dispositivos e segmentos autorizados.
- Aplicar princípio do menor privilégio no firewall.
- Não criar redirecionamento de portas para máquinas vulneráveis.
- Não permitir que o Cyber Lab alcance a rede doméstica, administração ou Internet.
- A bridge isolada do Proxmox não deve ter interface física associada.
- Qualquer exceção entre segmentos exige justificativa, origem, destino, porta e teste documentados.

## 5. Virtualização e cenários

O Proxmox VE será instalado diretamente no Mini PC. As VMs serão ligadas por cenário, somente quando necessárias.

| Bridge | Finalidade | Associação física |
|---|---|---|
| vmbr0 | Conectividade autorizada do host e VMs que precisarem da rede física | Interface Ethernet física, conforme configuração validada |
| vmbr1 | Rede interna exclusiva do Cyber Lab | Nenhuma interface física |

A configuração definitiva depende do plano de rede e das interfaces do equipamento. Antes dos exercícios, testar o isolamento e registrar resultados.

| Cenário | Componentes | Regra de uso |
|---|---|---|
| Windows AD | Windows Server com AD DS e DNS | Executar como laboratório independente |
| Samba AD | Linux com Samba AD DC e DNS conforme desenho | Domínio independente; não integrar ao Windows AD |
| Cyber Lab | Kali Linux e alvo(s) de treinamento | Somente em vmbr1; validar isolamento antes de cada exercício |
| Monitoramento | Zabbix e Grafana | Ligar durante a sessão de monitoramento |

Não há exigência de manter os cenários simultaneamente ligados. Limites de CPU, RAM e disco serão definidos após confirmar o Mini PC e instalar o Proxmox.

## 6. Requisitos de compra do Mini PC

- Formato Tiny/Micro ou equivalente.
- Intel Core i5 de 10ª geração ou superior.
- 32 GB de RAM instalados no momento da compra.
- Preferência por possibilidade oficial de expansão para 64 GB ou mais.
- SSD NVMe, preferencialmente 1 TB.
- Ethernet Gigabit ou superior.
- BIOS/UEFI com Intel VT-x e, se disponível, VT-d.
- Fonte compatível e em bom estado.

Antes de comprar, confirmar modelo/SKU completo, CPU exata, módulos de memória, tipo e saúde do SSD, fonte, portas, BIOS, possibilidade de devolução e condição física. Não decidir apenas pelo nome comercial.

## 7. MikroTik e switch

### MikroTik

Será o roteador/firewall principal. A seleção deve considerar quantidade e velocidade das portas, RouterOS v7, capacidade de roteamento/firewall/NAT, VLANs necessárias, atualizações e facilidade de administração.

A configuração será documentada em exemplo sanitizado. Nunca publicar senhas, chaves, endereços públicos sensíveis ou exports integrais contendo segredos.

### Switch gerenciável

Requisitos: oito portas Ethernet, preferencialmente Gigabit; suporte a VLAN IEEE 802.1Q confirmado para modelo e revisão exatos; gerenciamento restrito; portas suficientes para MikroTik, Mini PC, Wi-Fi e patch panel.

Não presumir ACL, espelhamento de portas, LACP ou outros recursos sem verificar o manual do modelo e revisão escolhidos.

## 8. Energia, rack e cabeamento

O tamanho final do rack depende das dimensões reais do MikroTik, switch, Mini PC, patch panel, nobreak e acessórios. Prever ventilação e acesso aos equipamentos.

Antes de comprar o nobreak:
1. Listar equipamentos conectados.
2. Consultar consumo informado pelos fabricantes.
3. Somar a carga prevista.
4. Definir autonomia desejada.
5. Verificar potência em VA e W, tomadas, bateria e sinalização/USB.
6. Registrar o procedimento de desligamento seguro.

Não obstruir entradas e saídas de ar. Organizar cabos de energia e dados, identificar conexões e respeitar limites elétricos.

## 9. Backup e recuperação

O backup das VMs será direcionado ao armazenamento externo, conforme a [Política de backup](../08-backup-recuperacao/01-politica-backup.md).

- Snapshot não substitui backup.
- Manter cópia fora do SSD principal do Mini PC.
- Verificar logs e integridade após cada execução.
- Desconectar e guardar o HDD externo quando não estiver em uso, sempre que possível.
- Manter cópias sanitizadas das configurações relevantes de rede.
- Testar restauração em ambiente controlado e registrar resultado.
- Definir retenção, RPO e RTO após conhecer volume real e frequência de alteração.

## 10. Operação por sessões

Antes de iniciar cada cenário:
1. Conferir espaço livre em disco e memória disponível.
2. Confirmar que cenários anteriores foram desligados corretamente.
3. Iniciar somente as VMs necessárias.
4. Executar os testes previstos no roteiro.
5. Registrar resultados e evidências sanitizadas.
6. Desligar serviços e host de forma controlada ao terminar.

## 11. Matriz de validação

| Item | Como validar | Evidência esperada | Status |
|---|---|---|---|
| Equipamentos físicos | Conferir modelo, SKU e estado | Inventário e fotos sanitizadas | Não iniciado |
| MikroTik | Testar WAN, LAN, DHCP, firewall e administração | Export sanitizado e matriz de testes | Não iniciado |
| Switch | Testar VLANs e portas | Tabela de portas/VLANs e testes | Não iniciado |
| Proxmox | Acesso restrito, armazenamento e bridges | Capturas sanitizadas e configuração | Não iniciado |
| Windows AD | Domínio, DNS, usuários, grupos e permissões | Relatório de laboratório | Não iniciado |
| Samba AD | Domínio independente, DNS, usuários e grupos | Relatório de laboratório | Não iniciado |
| Cyber Lab | Comunicação interna e ausência de acesso externo | Matriz de conectividade | Não iniciado |
| Zabbix/Grafana | Coleta e visualização durante a sessão | Capturas e relatório | Não iniciado |
| Backup | Executar backup e conferir resultado | Log sanitizado | Não iniciado |
| Restauração | Restaurar VM e validar serviço | Relatório de restauração | Não iniciado |

## 12. Segurança e publicação no GitHub

Publicar somente documentação e evidências sanitizadas. Não publicar senhas, tokens, chaves privadas, códigos de recuperação, backups de VMs, exports integrais sem sanitização, dados pessoais ou informações da rede doméstica que aumentem o risco.

Antes de publicar, revisar imagens, arquivos de configuração e histórico de commits. Conferir a visibilidade do repositório nas configurações do GitHub; mesmo em repositório privado, não incluir segredos desnecessários.

## 13. Roadmap de expansão

Após concluir e validar a Fase 1, avaliar separadamente: segundo Mini PC; servidor de arquivos e mídia com OpenMediaVault/Jellyfin; Wazuh, SIEM/SOC e Security Onion; pfSense virtual para estudo; expansão de RAM e armazenamento conforme medições reais.

Nenhuma expansão deve ser tratada como comprada ou implantada antes de aprovação e validação.

## 14. Documentos relacionados

- [Índice geral](../INDEX.md)
- [Escopo técnico da Fase 1](escopo-fase-1.md)
- [Controle de implantação](controle-implantacao.md)
- [Dimensionamento do Mini PC](../01-infraestrutura/01-dimensionamento-minipc.md)
- [MikroTik](../01-infraestrutura/02-roteador-mikrotik.md)
- [Switch gerenciável](../01-infraestrutura/03-switch-gerenciavel.md)
- [Mini rack](../01-infraestrutura/04-mini-rack-organizacao.md)
- [Energia e cabeamento](../01-infraestrutura/05-energia-nobreak-cabeamento.md)
- [Topologia física e lógica](../01-infraestrutura/06-topologia-fisica-logica.md)
- [Plano de endereçamento e VLANs](../02-rede/01-plano-enderecamento-vlans.md)
- [Baseline Proxmox](../03-virtualizacao/01-proxmox-instalacao-baseline.md)
- [Política de backup](../08-backup-recuperacao/01-politica-backup.md)

---
Documento de planejamento. Atualizar a revisão e a matriz de validação conforme a implantação real.
