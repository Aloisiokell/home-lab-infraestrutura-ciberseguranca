# 01 — Dimensionamento dos Mini PCs

**Status:** Planejamento  
**Última revisão:** 2026-12-14

## Objetivo
Definir os requisitos dos dois servidores físicos do Home Lab antes da compra.

## Premissas aprovadas
- Priorizar Mini PCs usados, com **32 GB de RAM já instalados**.
- Servidor 1 dedicado inicialmente aos serviços pessoais.
- Servidor 2 dedicado aos laboratórios técnicos e de cibersegurança.
- Avaliar expansão do Servidor 2 para 64 GB ou mais.
- Confirmar suporte a virtualização por hardware (Intel VT-x/VT-d ou AMD-V/IOMMU).
- Não comprar antes de validar compatibilidade, estado físico e possibilidade de expansão.

## Requisitos por servidor

| Item | Servidor 1 — serviços pessoais | Servidor 2 — estudos |
|---|---|---|
| RAM inicial | 32 GB | 32 GB, preferencialmente expansível |
| RAM desejável | Conforme carga real | 64 GB ou mais |
| CPU | x86-64 com virtualização | x86-64 com virtualização e múltiplos núcleos |
| Armazenamento | SSD NVMe/SATA para sistema e VMs | SSD para hipervisor e VMs; avaliar armazenamento adicional |
| Rede | Preferencialmente Gigabit Ethernet | Preferencialmente Gigabit Ethernet |
| Gestão térmica | Verificar refrigeração e ruído | Verificar refrigeração sob carga |
| Estado | Testar memória, SSD, portas e temperaturas | Testar memória, SSD, portas e temperaturas |

## Serviços previstos

### Servidor 1
- Proxmox VE.
- OpenMediaVault para arquivos.
- Jellyfin para mídia.
- Zabbix e/ou serviços auxiliares conforme dimensionamento.
- Serviços pessoais e rotinas de backup.

### Servidor 2
- Proxmox VE.
- Windows Server com Active Directory em ambiente independente.
- Samba Active Directory em ambiente independente.
- Laboratório de Kali Linux e Metasploitable em rede isolada.
- Estudos de SIEM/SOC e monitoramento.
- pfSense virtual para estudo, sem substituir o MikroTik principal.

## Checklist de avaliação de um Mini PC usado
- [ ] Modelo exato e geração do processador identificados.
- [ ] Virtualização habilitável na BIOS/UEFI.
- [ ] 32 GB de RAM instalados e reconhecidos.
- [ ] Tipo, quantidade e limite máximo de RAM confirmados.
- [ ] SSD testado e saúde verificada.
- [ ] Portas Ethernet, USB e vídeo testadas.
- [ ] Ventoinha, temperatura e fonte verificadas.
- [ ] BIOS sem senha desconhecida e equipamento sem bloqueios.
- [ ] Nota, procedência e garantia/condição de venda avaliadas.

## Comparativo de candidatos

| Modelo | CPU | RAM | SSD | Rede | Preço | Expansão | Resultado |
|---|---|---:|---|---|---:|---|---|
| A preencher | A preencher | 32 GB | A preencher | A preencher | R$ — | A verificar | Pendente |

## Decisão de compra
**Modelo escolhido:** A definir  
**Justificativa:** A preencher após comparação de preço, desempenho, consumo, ruído e expansão.

## Evidências
Adicionar fotos, capturas de BIOS, informações do sistema e resultados de testes em `evidence/infraestrutura/`.

## Histórico de alterações
| Data | Alteração |
|---|---|
| 2026-12-14 | Estrutura inicial criada |
