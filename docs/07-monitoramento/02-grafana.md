# 02 — Grafana: dashboards

**Status:** Planejamento

## Objetivo
Criar painéis para visualização de indicadores de infraestrutura e, futuramente, dados de segurança.

## Fontes previstas
- Zabbix, conforme integração suportada.
- Outras fontes avaliadas somente quando houver necessidade.

## Planejamento
| Campo | Valor |
|---|---|
| Versão | A definir |
| Tipo de implantação | A definir |
| Fontes de dados | A definir |
| Autenticação | Individual/restrita |
| Dashboards | Infraestrutura, capacidade e disponibilidade |

## Dashboards propostos
1. Visão geral dos servidores.
2. CPU, memória e armazenamento.
3. Disponibilidade de hosts e serviços.
4. Saúde da rede.
5. Indicadores de segurança, se fonte apropriada estiver implantada.

## Procedimento
1. Consultar requisitos e compatibilidade das versões.
2. Instalar e atualizar.
3. Restringir acesso administrativo.
4. Integrar fontes de dados com credenciais de menor privilégio.
5. Criar painéis e variáveis.
6. Validar valores e intervalos de atualização.
7. Exportar dashboards sem segredos.
8. Documentar backup e restauração.

## Validação
- [ ] Fonte de dados conectada.
- [ ] Indicadores conferidos com fonte original.
- [ ] Acesso de leitura e administração separados.
- [ ] Dashboards exportados e versionados.
