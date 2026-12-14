# 01 — Cyber Lab: isolamento e segurança

**Status:** Planejamento  
**Criticidade:** Alta — ambiente intencionalmente vulnerável

## Objetivo
Criar ambiente fechado para exercícios autorizados com Kali Linux e alvos de laboratório, sem alcançar a rede doméstica ou a Internet inadvertidamente.

## Arquitetura prevista
- VMs no Proxmox.
- Bridge interna dedicada (ex.: `vmbr1`) sem interface física/uplink.
- Kali Linux como estação de análise.
- Metasploitable como alvo vulnerável.
- Sem bridge com a rede doméstica.
- Sem port forwarding para alvos vulneráveis.

## Regras obrigatórias
1. Não conectar o alvo vulnerável à rede doméstica ou à WAN.
2. Não habilitar bridge física para a rede CYBER.
3. Não usar modo bridge em interfaces das VMs do laboratório.
4. Desabilitar compartilhamentos e integrações desnecessárias com o host.
5. Usar snapshots antes dos exercícios, sem tratá-los como backup.
6. Desligar o ambiente quando não estiver em uso.
7. Confirmar isolamento antes de cada exercício.

## Checklist de isolamento
- [ ] Bridge interna sem porta física.
- [ ] Interfaces das VMs ligadas somente à rede isolada.
- [ ] Ausência de rota para rede doméstica.
- [ ] Ausência de rota para Internet, salvo desenho temporário documentado e controlado.
- [ ] Testes de conectividade entre Kali e alvo concluídos.
- [ ] Testes de ausência de conectividade externa concluídos.
- [ ] Capturas e configuração sanitizadas armazenadas.

## Registro de exercício
| Campo | Registro |
|---|---|
| Data | A preencher |
| Objetivo | A preencher |
| Ativos e IPs de laboratório | A preencher |
| Autorização/escopo | Ambiente próprio |
| Ferramentas | A preencher |
| Procedimento | A preencher |
| Resultado | A preencher |
| Mitigação/aprendizado | A preencher |

## Resposta a incidente no laboratório
Interromper VMs, desconectar interfaces virtuais, preservar logs relevantes, identificar a causa, restaurar snapshot/backup confiável e repetir os testes de isolamento antes de reativar.
