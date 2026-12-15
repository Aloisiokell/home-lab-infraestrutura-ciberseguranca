# 02 — Roteador MikroTik

**Status:** Planejamento — modelo recomendado provisoriamente, compra não autorizada  
**Última revisão:** 2026-12-14

## 1. Objetivo

Selecionar e documentar o MikroTik que atuará como roteador e firewall principal do Home Lab. O equipamento ficará entre o modem/roteador da operadora e o switch gerenciável TP-Link de 8 portas.

## 2. Arquitetura prevista

```text
Internet
   |
Modem/ONT da operadora
   |
MikroTik — roteador, firewall, NAT e VLANs
   |
Switch gerenciável TP-Link — 8 portas
   |             |              |
Servidor 1    Servidor 2     Access Point Wi-Fi
(serviços)    (estudos)      (Wi-Fi separado)
```

O MikroTik será o gateway das redes planejadas. O switch distribuirá as VLANs aos equipamentos compatíveis. O Wi-Fi ficará em equipamento separado, conforme a decisão de arquitetura já estabelecida.

## 3. Funções previstas

- Roteamento entre redes e VLANs.
- Firewall de entrada e saída com política de bloqueio por padrão.
- NAT para acesso à Internet.
- DHCP nas redes definidas no plano de endereçamento, se escolhido centralizá-lo no MikroTik.
- Encaminhamento DNS ou integração com serviços DNS dos laboratórios, com cuidado para não misturar domínios de teste com a rede doméstica.
- Rede administrativa restrita.
- Isolamento do Cyber Lab.
- VPN para acesso remoto seguro, caso seja necessária e dimensionada.
- Registro de eventos e backup da configuração.

## 4. Critérios de escolha

- RouterOS v7 e suporte a VLAN 802.1Q.
- Desempenho de roteamento e firewall adequado ao link de Internet e ao tráfego esperado.
- Número e velocidade das portas Ethernet.
- Recursos de SFP/SFP+ como possibilidade de expansão, não como requisito imediato.
- Memória e CPU suficientes para regras, filas e VPN planejadas.
- Suporte, atualizações e procedência do equipamento.
- Preço total no Brasil, garantia e acessórios incluídos.

## 5. Modelos avaliados

Os modelos abaixo foram comparados com base nas especificações oficiais MikroTik. Preços de lojas variam e devem ser confirmados no momento da compra.

| Modelo | Características oficiais relevantes | Encaixe no projeto |
|---|---|---|
| hEX S (2025) — E60iUGS | 5 portas Gigabit, SFP com suporte a 2,5G, CPU dual-core, 512 MB RAM | Opção econômica, mas com menos portas físicas |
| L009UiGS-RM | 8 portas Gigabit, 1 SFP que suporta 2,5G, CPU dual-core 800 MHz, 512 MB RAM, RouterOS v7; acompanha acessórios de montagem em rack | Boa opção intermediária, com formato rack |
| RB5009UG+S+IN | 7 portas Gigabit, 1 porta Ethernet 2,5G, 1 SFP+ 10G, CPU ARM64 quad-core, 1 GB RAM, RouterOS v7 | Melhor margem de desempenho e expansão para o projeto |

### Recomendação provisória

**MikroTik RB5009UG+S+IN** como primeira opção técnica, caso o orçamento comporte. Oferece CPU quad-core, 1 GB de RAM, uma porta 2,5 GbE, uma porta SFP+ de 10 Gb/s e sete portas Gigabit. É uma margem confortável para roteamento, firewall, VLANs e evolução da rede do laboratório.

**Alternativa de menor custo: L009UiGS-RM.** Tem oito portas Gigabit, SFP com suporte a 2,5G e acessórios de montagem em rack incluídos. É suficiente para um laboratório pequeno, mas possui CPU dual-core de 800 MHz e 512 MB de RAM. O desempenho real dependerá das regras, tamanho dos pacotes, VPN e demais recursos ativados.

**Opção econômica: hEX S (2025) E60iUGS.** Pode atender uma rede simples, mas possui cinco portas Gigabit. Como o projeto já prevê um switch gerenciável, isso pode ser suficiente, desde que o desenho de portas seja planejado. Não confundir com versões antigas hEX S/RB760iGS, que têm especificações diferentes.

Não é necessário comprar a versão RB5009UPr+S+IN com PoE em todas as portas: a arquitetura atual prevê um switch separado e um AP Wi-Fi separado. O modelo RB5009UG+S+IN sem PoE tende a ser mais coerente, salvo se surgir uma necessidade concreta de alimentar dispositivos por PoE.

## 6. Referência de preços observados

Consulta inicial de mercado em 14/12/2026; valores são exemplos de anúncios, não cotação garantida:

- RB5009UG+S+IN: anúncios observados aproximadamente entre R$ 1.350 e R$ 1.805, dependendo da loja e condições.
- L009UiGS-RM: anúncios observados aproximadamente entre R$ 930 e R$ 1.300.
- hEX S/RB760iGS e variantes mais novas: anúncios variam bastante; conferir rigorosamente o código do produto antes de comparar.

Antes de comprar, confirmar:
- Código exato do produto.
- Se é novo, usado ou recondicionado.
- Nota fiscal, garantia e reputação do vendedor.
- Fonte original e acessórios.
- Versão RouterOS e possibilidade de atualização.
- Se o preço inclui kit de montagem, quando necessário.

## 7. Quantidade de portas e conexão ao switch

Como o switch gerenciável será o ponto de distribuição da rede interna, o MikroTik não precisa conectar diretamente todos os Mini PCs e dispositivos. A ligação principal será:

- Uma porta para WAN/modem da operadora.
- Uma porta LAN como trunk/uplink para o switch gerenciável.
- Portas adicionais podem ficar disponíveis para administração, contingência ou expansão.

No RB5009, há portas suficientes para separar conexões futuras se necessário. No L009, oito portas também oferecem flexibilidade. A configuração de trunk/access será definida junto com o modelo exato do switch e o plano de VLANs.

## 8. Plano de configuração

1. Registrar modelo, código do produto, número de série e versão do RouterOS em inventário privado.
2. Atualizar RouterOS e firmware conforme procedimento seguro.
3. Definir nome do equipamento, fuso horário e NTP.
4. Criar usuário administrativo individual e remover/invalidar credenciais padrão.
5. Identificar WAN e LAN; documentar cada porta.
6. Configurar endereço IP, rota padrão e DNS conforme plano.
7. Configurar NAT e DHCP conforme plano de endereçamento.
8. Criar regras de firewall com princípio do menor privilégio.
9. Configurar VLANs e trunk até o switch gerenciável.
10. Restringir administração à rede administrativa; não expor WinBox, SSH ou WebFig à Internet.
11. Configurar logs e monitoramento.
12. Exportar e proteger backup da configuração.
13. Testar acesso, roteamento, isolamento e recuperação antes de considerar concluído.

## 9. Plano de rede — pendente de definição

| Interface/VLAN | Rede | Gateway | DHCP | Finalidade |
|---|---|---|---|---|
| WAN | Conforme operadora | Conforme operadora | Conforme operadora | Internet |
| MGMT | A definir | A definir | Preferencialmente reserva/estático | Administração |
| HOME | A definir | A definir | A definir | Rede cotidiana |
| SERVICES | A definir | A definir | A definir | Servidor 1 e serviços pessoais |
| LAB | A definir | A definir | A definir | Servidor 2 e laboratórios |
| CYBER | A definir | A definir | Desabilitado ou controlado | Pentest isolado |

O Cyber Lab terá isolamento reforçado. A bridge interna sem uplink físico no Proxmox continua sendo uma camada de isolamento importante; não depender somente de uma regra de firewall do roteador para garantir que uma rede sem uplink permaneça isolada.

## 10. Matriz inicial de firewall

| Origem | Destino | Serviço | Ação inicial | Justificativa |
|---|---|---|---|---|
| WAN | Redes internas | Conexões não solicitadas | Bloquear | Reduzir exposição |
| Rede de administração | MikroTik | Administração | Permitir de forma restrita | Gestão |
| HOME | MGMT | Administração | Bloquear por padrão | Proteger gestão |
| CYBER | HOME/SERVICES/MGMT | Qualquer | Bloquear por padrão | Isolamento |
| CYBER | Internet | Conforme exercício | Bloquear por padrão; liberar apenas quando necessário | Evitar saída não planejada |
| Redes internas | WAN | Tráfego necessário | Permitir conforme política | Acesso externo |

As regras definitivas dependem da topologia, do tipo de conexão da operadora e do plano de VLANs. Não copiar scripts genéricos sem compreender a ordem das regras e o efeito de cada uma.

## 11. Segurança operacional

- Alterar credenciais padrão imediatamente.
- Utilizar contas individuais e senhas fortes.
- Restringir serviços administrativos às interfaces/redes autorizadas.
- Desabilitar serviços não utilizados.
- Manter RouterOS e RouterBOOT atualizados de forma controlada.
- Não publicar exportações que contenham senhas, chaves, certificados privados, endereços públicos ou dados de acesso.
- Guardar backup criptografado em local seguro e testar restauração.
- Registrar mudanças e manter procedimento de rollback.

## 12. Testes de validação

- [ ] WAN conectada e Internet disponível.
- [ ] Rede interna recebe endereçamento esperado.
- [ ] NAT funciona conforme esperado.
- [ ] Administração do MikroTik não está exposta à WAN.
- [ ] Acesso de gerenciamento limitado à rede autorizada.
- [ ] Trunk entre MikroTik e switch transporta somente VLANs previstas.
- [ ] VLANs não autorizadas não se comunicam.
- [ ] Cyber Lab não acessa redes pessoais ou de serviços.
- [ ] Logs e horário estão corretos.
- [ ] Backup de configuração exportado, protegido e identificado.
- [ ] Procedimento de restauração documentado.

## 13. Decisão de compra

| Campo | Decisão |
|---|---|
| Modelo preferencial | RB5009UG+S+IN |
| Alternativa | L009UiGS-RM |
| Opção econômica | hEX S (2025) E60iUGS |
| Modelo aprovado para compra | Pendente |
| Preço final | Pendente |
| Loja/vendedor/garantia | Pendente |
| Compatibilidade com switch escolhido | Pendente |
| Justificativa final | Pendente de comparação de preço e revisão da topologia |

**Status:** planejamento. Nenhum equipamento foi comprado ou configurado.

## 14. Fontes oficiais

- [MikroTik — RB5009UG+S+IN](https://mikrotik.com/product/rb5009ug_s_in)
- [MikroTik — L009UiGS-RM](https://mikrotik.com/product/l009uigs_rm)
- [MikroTik — linha de roteadores Ethernet](https://mikrotik.com/products/group/ethernet-routers)
- [Documentação RouterOS](https://help.mikrotik.com/docs/)
- [Manual L009UiGS-RM](https://help.mikrotik.com/docs/spaces/UM/pages/218759231/L009UiGS-RM)
- [Manual RB5009UG+S+IN](https://help.mikrotik.com/docs/spaces/UM/pages/78086262/RB5009UG%2BS%2BIN)

## 15. Evidências

Guardar em `evidence/rede/`:
- Fotos do equipamento e etiqueta, sem publicar número de série.
- Captura da versão RouterOS.
- Diagrama das portas.
- Export sanitizado da configuração.
- Resultados de testes de roteamento, firewall e VLAN.
- Registro de backup e restauração.

## 16. Histórico de alterações

| Data | Alteração |
|---|---|
| 2026-12-14 | Comparação inicial entre RB5009UG+S+IN, L009UiGS-RM e hEX S (2025); recomendação provisória RB5009. |
