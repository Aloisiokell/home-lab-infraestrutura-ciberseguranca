# Zabbix — monitoramento do Home Lab

**Status:** Planejamento — monitoramento sob demanda na Fase 1.

## Objetivo
Acompanhar disponibilidade, recursos do Proxmox, MikroTik e switch gerenciável durante as sessões de estudo.

## Premissa operacional
O único Mini PC será desligado quando não houver estudo. Portanto, Zabbix e Grafana não funcionarão 24x7 nesta etapa. O monitoramento será iniciado quando necessário e ficará indisponível com o host desligado.

## Alvos previstos
- Proxmox VE: disponibilidade, CPU, memória e armazenamento.
- MikroTik: disponibilidade, interfaces e métricas suportadas.
- Switch: disponibilidade e interfaces, conforme suporte do modelo.
- VMs em execução: disponibilidade e métricas pertinentes.

## Planejamento
| Campo | Valor |
|---|---|
| Versão Zabbix | A definir |
| Tipo de instalação | VM Linux, a dimensionar |
| CPU/RAM/disco da VM | Definir após versão e requisitos |
| Banco de dados | Conforme documentação oficial |
| Retenção | A definir |
| Notificações | Opcionais na fase inicial |

## Procedimento
1. Consultar requisitos oficiais da versão escolhida.
2. Dimensionar a VM sem comprometer memória do host.
3. Instalar componentes suportados.
4. Restringir acesso ao frontend.
5. Criar credenciais individuais.
6. Adicionar Proxmox, MikroTik e switch usando métodos suportados.
7. Aplicar templates compatíveis com as versões.
8. Configurar triggers e períodos de manutenção.
9. Testar coleta e alertas.
10. Documentar backup e atualização.

## Critérios de validação
- [ ] Proxmox envia ou disponibiliza métricas.
- [ ] MikroTik aparece disponível.
- [ ] Switch monitorado conforme recursos suportados.
- [ ] Histórico é coletado durante a sessão.
- [ ] Trigger de teste funciona.
- [ ] Configuração do Zabbix está incluída no plano de backup.

Grafana será utilizado para dashboards com a fonte de dados Zabbix, conforme compatibilidade das versões e plugin escolhido. Documentar instalação, autenticação e painéis usados.
