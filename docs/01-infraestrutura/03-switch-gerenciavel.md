# Switch gerenciável — Fase 1

**Status:** Planejamento — modelo pendente.

## Objetivo
Selecionar um switch gerenciável, preferencialmente TP-Link, para conectar o MikroTik, o Mini PC e os pontos de rede do rack.

## Requisitos
- 8 portas Gigabit Ethernet como referência inicial.
- Suporte a VLAN 802.1Q.
- Gerenciamento protegido.
- Configuração de portas tagged/untagged ou trunk/access conforme nomenclatura do fabricante.
- Tabela MAC e estatísticas.
- Espelhamento de porta é diferencial, não requisito obrigatório.
- Firmware e recursos compatíveis com o modelo exato.

Confirmar se é Easy Smart, Smart ou L2 gerenciável e consultar o manual/revisão. Não presumir suporte a ACL, LACP, STP avançado ou port mirroring sem validação.

## Conexões previstas
| Porta | Ligação | Configuração |
|---|---|---|
| 1 | Uplink para MikroTik | Trunk/tagged se VLANs forem implementadas |
| 2 | Mini PC Proxmox | Acesso ou trunk conforme desenho final |
| 3 | Patch panel — ponto 01 | Conforme finalidade |
| 4–8 | Reserva/pontos adicionais | Identificar após montagem |

O patch panel é passivo. O Mini PC conecta-se ao switch; cada porta do switch pode ser ligada por patch cord à porta correspondente do patch panel.

## Implantação
1. Registrar modelo, revisão e firmware.
2. Atualizar firmware conforme fabricante.
3. Alterar credenciais padrão.
4. Definir endereço de gerenciamento.
5. Criar VLANs somente após aprovação do plano de endereçamento.
6. Configurar uplink e portas de acesso.
7. Restringir gerenciamento à rede administrativa.
8. Salvar/exportar configuração, se suportado.

## Testes
- [ ] Acesso administrativo protegido.
- [ ] Uplink MikroTik-switch validado.
- [ ] Mini PC alcança rede autorizada.
- [ ] VLANs e portas testadas, se implantadas.
- [ ] Isolamento entre segmentos validado.
- [ ] Configuração salva e cópia protegida.
