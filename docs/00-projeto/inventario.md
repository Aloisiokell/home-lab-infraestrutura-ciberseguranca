# Inventário de Equipamentos e Recursos

## Objetivo

Registrar os equipamentos previstos, adquiridos e efetivamente instalados no Home Lab. Este inventário será atualizado durante o projeto.

> **Importante:** os itens abaixo representam planejamento inicial. Não indicam compra, posse ou instalação confirmada.

## Inventário planejado

| Item | Especificação de referência | Finalidade | Situação |
|---|---|---|---|
| Roteador | MikroTik hEX ou modelo equivalente a validar | Firewall e roteamento | A definir |
| Switch | Gerenciável Gigabit, 8 portas | VLANs e conectividade | A definir |
| Servidor inicial | Mini PC x86 compatível com Proxmox | Virtualização dos primeiros laboratórios | A definir |
| Memória RAM | Dimensionar conforme os serviços e a compra | Execução de VMs e containers | Pendente de decisão |
| Armazenamento interno | SSD, capacidade a dimensionar | Sistema e discos virtuais | A definir |
| Rack | Mini rack compacto | Organização física | A definir |
| Energia | Nobreak/UPS | Continuidade e desligamento seguro | Etapa futura |
| Backup externo | HDD externo e/ou gaveta compatível | Cópia independente dos dados | A definir |
| Wi-Fi | Roteador/AP dedicado | Acesso sem fio da rede doméstica | A definir |

## Decisões técnicas pendentes

Antes de fechar a lista de compras, confirmar:

1. **Memória do Mini PC:** o planejamento inicial menciona 16 GB expansíveis para 32 GB, enquanto decisões posteriores priorizaram Mini PCs usados já com 32 GB instalados. A especificação final deve ser confirmada antes da compra.
2. **Quantidade de servidores físicos:** iniciar com um servidor e planejar expansão para um segundo equipamento dedicado aos laboratórios ou serviços, conforme necessidade e orçamento.
3. **Processador e virtualização:** validar suporte a virtualização por hardware e compatibilidade com Proxmox VE.
4. **Armazenamento:** dimensionar SSD interno e estratégia de backup externo.
5. **Rede:** confirmar modelo do MikroTik, switch, portas necessárias e recursos de VLAN.
6. **Proteção elétrica:** definir nobreak, autonomia e procedimento de desligamento seguro.

## Inventário real

Preencher esta seção somente após a aquisição ou disponibilização dos equipamentos.

| Equipamento | Marca/modelo | CPU | RAM | Armazenamento | Identificação/local | Status |
|---|---|---|---|---|---|---|
| Servidor 1 | A preencher | A preencher | A preencher | A preencher | A preencher | Não adquirido/confirmar |
| Roteador | A preencher | — | — | — | A preencher | Não adquirido/confirmar |
| Switch | A preencher | — | — | — | A preencher | Não adquirido/confirmar |

## Histórico de atualização

| Data | Alteração | Responsável |
|---|---|---|
| 2026-12-14 | Criação do inventário inicial planejado | Responsável pelo projeto |

