# Roteador MikroTik — Fase 1

**Status:** Planejamento — modelo e compra pendentes.

## Objetivo
Selecionar e configurar um MikroTik físico como roteador e firewall principal do Home Lab. Será responsável por NAT, roteamento, DHCP conforme decisão do projeto, regras de firewall e segmentação da rede.

## Topologia inicial

~~~text
Internet
   |
Modem/ONT da operadora
   |
WAN — MikroTik — LAN/uplink
                  |
           Switch gerenciável
             |           |
         Mini PC     Patch panel
         Proxmox     (pontos cabeados)
~~~

O MikroTik liga-se ao switch. O Mini PC também liga-se ao switch. O patch panel é passivo e serve para terminação e organização do cabeamento.

## Funções a estudar
- WAN e LAN;
- NAT de saída;
- DHCP e DNS conforme arquitetura aprovada;
- firewall de entrada e encaminhamento;
- roteamento entre redes autorizadas;
- VLANs 802.1Q quando necessárias;
- administração restrita;
- logs, atualização e backup da configuração.

## Critérios de escolha
- RouterOS v7 e suporte às funções necessárias;
- VLAN 802.1Q;
- desempenho adequado ao link e ao conjunto de regras;
- portas e velocidades compatíveis com o switch;
- atualizações, suporte e procedência;
- preço total, fonte e acessórios.

RB5009UG+S+IN, L009UiGS-RM e hEX S (2025) permanecem como referências para comparação, não como compra aprovada. A escolha final depende do orçamento e do modelo exato do switch. PoE não é requisito inicial, pois o switch será separado.

## Plano de configuração
1. Registrar modelo, revisão, RouterOS e firmware.
2. Atualizar de forma planejada e registrar a versão.
3. Definir hostname, horário e NTP.
4. Criar credenciais administrativas individuais e proteger o acesso.
5. Identificar WAN, LAN e uplink para o switch.
6. Configurar IP, rota padrão e DNS.
7. Configurar NAT e DHCP conforme plano de endereçamento.
8. Aplicar firewall com princípio de negar por padrão e liberar somente o necessário.
9. Configurar VLANs/trunk após confirmar compatibilidade do switch.
10. Restringir administração à rede/dispositivo autorizado; não expor WinBox, SSH ou WebFig à Internet.
11. Habilitar logs necessários e planejar monitoramento.
12. Exportar e proteger cópia da configuração após alterações.
13. Testar Internet, DHCP, DNS, firewall e isolamento.

## Dados pendentes
| Campo | Valor |
|---|---|
| Modelo/código | A definir |
| RouterOS/firmware | A preencher após aquisição |
| Interface WAN | A definir |
| Uplink para switch | A definir |
| Rede de gerenciamento | A definir |
| VLANs/sub-redes | Definir após desenho lógico |

## Critérios de aceite
- [ ] WAN e LAN identificadas.
- [ ] NAT validado.
- [ ] DHCP/DNS validados, se utilizados no MikroTik.
- [ ] Regras de firewall testadas.
- [ ] Acesso administrativo restrito.
- [ ] Comunicação entre segmentos testada.
- [ ] Backup da configuração salvo em local protegido.

Não publicar exports com senhas, chaves, endereços públicos ou dados sensíveis.
