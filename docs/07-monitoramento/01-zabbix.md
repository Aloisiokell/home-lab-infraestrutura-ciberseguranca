# 01 — Zabbix: monitoramento

**Status:** Planejamento

## Objetivo
Monitorar disponibilidade, recursos e serviços do Home Lab.

## Itens previstos
- Proxmox e hosts.
- Uso de CPU, RAM e armazenamento.
- Disponibilidade de rede.
- Serviços essenciais.
- Alertas de indisponibilidade e capacidade.

## Planejamento
| Campo | Valor |
|---|---|
| Versão Zabbix | A definir |
| Tipo de instalação | VM/CT a decidir |
| IP/hostname | A definir |
| Banco de dados | Conforme requisitos da versão |
| Retenção | A definir |
| Notificações | A definir |

## Procedimento
1. Consultar requisitos oficiais da versão escolhida.
2. Dimensionar VM/CT e banco de dados.
3. Instalar componentes suportados.
4. Configurar frontend e acesso restrito.
5. Criar credenciais individuais.
6. Adicionar hosts e agentes conforme necessidade.
7. Aplicar templates adequados.
8. Configurar triggers e períodos de manutenção.
9. Testar alertas.
10. Documentar backup e atualização.

## Indicadores
| Indicador | Limite/critério | Ação |
|---|---|---|
| Host indisponível | A definir | Investigar conectividade |
| CPU elevada | A definir | Analisar carga |
| RAM elevada | A definir | Revisar alocação |
| Disco próximo do limite | A definir | Planejar expansão/limpeza |

## Testes
- [ ] Hosts reportam dados.
- [ ] Gráficos exibem histórico.
- [ ] Trigger de teste gera alerta.
- [ ] Notificação chega ao destino configurado.
- [ ] Retenção e backup verificados.
