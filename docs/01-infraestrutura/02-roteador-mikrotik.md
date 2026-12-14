# 02 — Roteador MikroTik

**Status:** Planejamento

## Objetivo
Documentar a escolha, instalação e configuração do MikroTik como roteador e firewall principal do Home Lab.

## Funções previstas
- Roteamento entre redes e VLANs.
- Firewall de entrada e saída.
- NAT para acesso à Internet.
- DHCP, quando definido no desenho lógico.
- DNS encaminhado ou serviço DNS definido no projeto.
- Regras de acesso administrativo.
- VPN para acesso remoto seguro, se necessário.
- Registro de eventos e backup da configuração.

## Critérios para escolha
- Quantidade e velocidade das portas Ethernet.
- Suporte a VLAN 802.1Q.
- Capacidade de roteamento e firewall com os recursos desejados.
- Desempenho com regras, VPN e tráfego esperado.
- Atualizações e suporte do RouterOS.
- Custo e disponibilidade no mercado brasileiro.

**Modelo selecionado:** A definir após comparação.

## Plano de configuração
1. Registrar modelo, número de série e versão do RouterOS (sem publicar dados sensíveis).
2. Atualizar RouterOS e firmware conforme procedimento seguro.
3. Definir nome do equipamento e fuso horário.
4. Criar usuário administrativo individual e desabilitar credenciais padrão.
5. Definir interfaces WAN e LAN.
6. Configurar endereço IP e rota padrão.
7. Configurar NAT e DHCP conforme plano de endereçamento.
8. Criar regras de firewall com princípio do menor privilégio.
9. Configurar VLANs e interfaces de gerenciamento.
10. Restringir administração à rede autorizada.
11. Configurar NTP, DNS e logs.
12. Exportar e proteger backup da configuração.

## Plano de endereçamento
| Interface/VLAN | Rede | Gateway | DHCP | Finalidade |
|---|---|---|---|---|
| Gerência | A definir | A definir | A definir | Administração |
| Usuários/serviços | A definir | A definir | A definir | Rede doméstica/lab |
| Cyber Lab | A definir | A definir | A definir | Ambiente isolado |

## Matriz inicial de firewall
| Origem | Destino | Serviço | Ação | Justificativa |
|---|---|---|---|---|
| WAN | Redes internas | Qualquer | Bloquear por padrão | Reduzir exposição |
| Rede de administração | MikroTik | Administração | Permitir de forma restrita | Gestão |
| Cyber Lab | Rede doméstica | Qualquer | Bloquear por padrão | Isolamento |

As regras definitivas dependerão da topologia e dos testes. Não copiar regras genéricas sem compreender a ordem e o efeito.

## Testes de validação
- [ ] Clientes autorizados recebem configuração de rede.
- [ ] Acesso à Internet funciona.
- [ ] NAT funciona conforme esperado.
- [ ] Administração não está exposta à WAN.
- [ ] Regras de bloqueio e permissão foram testadas.
- [ ] VLANs não autorizadas não se comunicam.
- [ ] Backup de configuração foi exportado e protegido.

## Evidências e rollback
Guardar diagrama, export sanitizado, capturas e resultados em `evidence/rede/`. Nunca versionar senhas, chaves, certificados privados ou export contendo segredos. Registrar como restaurar a configuração anterior antes de mudanças relevantes.
