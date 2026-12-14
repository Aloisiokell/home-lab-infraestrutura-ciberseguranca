# 06 — Topologia física e lógica

**Status:** Planejamento

## Objetivo
Manter diagramas atualizados da infraestrutura e dos fluxos entre segmentos.

## Topologia física prevista
Internet/ONT ou modem da operadora → MikroTik (firewall/roteamento) → switch gerenciável → Servidor 1, Servidor 2 e demais dispositivos. O AP/roteador Wi-Fi será separado e conectado conforme o desenho final.

## Segmentos lógicos propostos
| Segmento | Finalidade | Rede CIDR | Gateway | Observações |
|---|---|---|---|---|
| Administração | Gestão de rede e hipervisores | A definir | A definir | Acesso restrito |
| Serviços pessoais | Arquivos e mídia | A definir | A definir | A definir |
| Laboratórios | VMs de estudo | A definir | A definir | A definir |
| Cyber Lab | Kali e alvos vulneráveis | A definir | A definir | Isolamento obrigatório |
| Wi-Fi/usuários | Dispositivos cotidianos | A definir | A definir | Conforme política |

## Regras de comunicação
- Negar por padrão comunicação entre segmentos quando não necessária.
- Permitir somente fluxos justificados.
- Cyber Lab sem acesso à rede doméstica e sem exposição de alvos vulneráveis à Internet.
- Administração disponível somente a partir de dispositivo/rede autorizada.
- Registrar exceções e prazo de revisão.

## Diagramas a produzir
- Topologia física.
- Topologia lógica/VLANs.
- Conexões do mini rack.
- Redes virtuais do Proxmox e bridges.

## Validação
Registrar testes de conectividade permitida e bloqueada, rota, DNS, DHCP e isolamento. Anexar evidências sanitizadas.
