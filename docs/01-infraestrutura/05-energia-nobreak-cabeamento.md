# 05 — Energia, nobreak e cabeamento

**Status:** Planejamento

## Objetivo
Documentar alimentação elétrica, proteção, autonomia e cabeamento do Home Lab.

## Levantamento de carga
| Equipamento | Potência nominal (W) | Quantidade | Total (W) |
|---|---:|---:|---:|
| Mini PC 1 | A medir | 1 | A calcular |
| Mini PC 2 | A medir | 1 | A calcular |
| MikroTik | A medir | 1 | A calcular |
| Switch | A medir | 1 | A calcular |
| AP Wi-Fi | A medir | 1 | A calcular |
| Armazenamento externo | A medir | 1 | A calcular |

## Dimensionamento do UPS
Dimensionar com base na potência real, fator de potência, autonomia desejada, tipo de carga e possibilidade de desligamento automático. Não escolher apenas pela indicação em VA. Verificar compatibilidade com fontes dos equipamentos e orientação do fabricante.

**Modelo/capacidade:** A definir após medição da carga.

## Procedimento de falta de energia
1. Identificar evento e autonomia restante.
2. Interromper tarefas não essenciais.
3. Executar desligamento controlado de VMs e containers.
4. Desligar o hipervisor conforme procedimento documentado.
5. Desligar demais equipamentos na ordem definida.
6. Após retorno, verificar energia estável e ligar na ordem inversa.
7. Validar serviços, armazenamento e integridade dos dados.

## Cabeamento
| Identificação | Origem | Destino | Tipo/comprimento | Status |
|---|---|---|---|---|
| CAB-001 | Modem | MikroTik WAN | Ethernet | Planejado |
| CAB-002 | MikroTik LAN | Switch uplink | Ethernet | Planejado |
| CAB-003 | Switch | Servidor 1 | Ethernet | Planejado |
| CAB-004 | Switch | Servidor 2 | Ethernet | Planejado |

## Segurança
Não realizar intervenções em quadro elétrico ou instalações energizadas. Aterramento, circuitos e adequações devem ser avaliados por profissional habilitado. Não sobrecarregar tomadas ou extensões.
