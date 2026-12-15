# 00 — Política geral de arquitetura e segmentação de rede

**Status:** Planejamento  
**Versão:** 1.0  
**Escopo:** Home Lab — infraestrutura física, serviços pessoais e ambientes de estudo

## 1. Objetivo

Definir os princípios que orientarão o desenho, a implantação, a operação e a evolução da rede do Home Lab. Esta política é independente de fabricante: os requisitos serão definidos primeiro e depois traduzidos para MikroTik, switch gerenciável, ponto de acesso, Proxmox e demais equipamentos.

## 2. Princípios

1. **Segmentação:** separar dispositivos e serviços conforme finalidade e nível de confiança.
2. **Menor privilégio:** permitir somente os acessos necessários, a partir das origens necessárias.
3. **Negação por padrão:** tráfego entre segmentos será bloqueado por padrão, com exceções documentadas.
4. **Administração protegida:** interfaces de gerenciamento não devem ficar disponíveis à rede de usuários ou à Internet.
5. **Isolamento de laboratório:** ambientes vulneráveis e exercícios de pentest não devem alcançar a rede doméstica ou os serviços pessoais.
6. **Rastreabilidade:** mudanças, exceções e testes devem ser registrados.
7. **Continuidade:** configurações e inventário devem ter cópias de segurança protegidas.
8. **Evolução gradual:** implementar e validar por etapas, sem adquirir recursos apenas por possibilidade futura não justificada.

## 3. Arquitetura física de referência

Fluxo previsto:

`Internet/ONT ou modem da operadora → MikroTik → switch gerenciável → servidores e ponto de acesso Wi-Fi`

- O MikroTik será o roteador/firewall principal da rede local.
- O switch gerenciável distribuirá as conexões cabeadas e transportará as VLANs necessárias.
- O ponto de acesso/roteador Wi-Fi será um equipamento separado, conectado conforme o desenho final.
- Servidor 1 hospedará serviços pessoais, arquivos, mídia e rotinas de backup planejadas.
- Servidor 2 hospedará ambientes de estudo de infraestrutura e cibersegurança.
- O Proxmox fornecerá redes virtuais para as VMs e containers, respeitando a segmentação definida.
- O equipamento da operadora permanecerá como acesso à Internet; modo bridge, DMZ ou outra integração será decidido após verificar as possibilidades e restrições do provedor.

A topologia é uma referência de planejamento, não uma configuração já implantada.

## 4. Segmentos lógicos previstos

| Segmento | Finalidade | Diretriz de acesso |
|---|---|---|
| Administração (MGMT) | Gerenciar MikroTik, switch, Proxmox e equipamentos | Somente dispositivos administrativos autorizados |
| Usuários / HOME | Computadores, celulares e dispositivos cotidianos | Acesso à Internet; acesso interno limitado |
| Serviços pessoais (SERVICES) | Arquivos, fotos, documentos e mídia | Somente portas e origens necessárias |
| Laboratórios (LAB) | Windows AD, Samba AD, monitoramento e estudos | Acesso controlado; sem confiança automática na rede pessoal |
| Cyber Lab (CYBER) | Kali, alvos vulneráveis e exercícios de segurança | Isolamento obrigatório; sem rota para HOME ou SERVICES |
| Wi-Fi de convidados (GUEST), se adotado | Dispositivos de visitantes | Internet apenas, sem acesso às redes internas |

Os nomes são rótulos conceituais. VLAN IDs, sub-redes, gateways, DHCP, DNS e endereços de gerenciamento serão definidos no plano de endereçamento. A criação de uma VLAN de convidados dependerá da necessidade e dos recursos do AP.

## 5. Política de comunicação entre segmentos

- Bloquear por padrão a comunicação iniciada entre VLANs.
- Criar regras explícitas somente quando houver necessidade funcional documentada.
- Permitir administração dos equipamentos somente a partir do segmento ou dispositivo administrativo autorizado.
- Não publicar painéis de Proxmox, MikroTik, switch, Zabbix, Grafana ou serviços administrativos diretamente na Internet.
- Acesso remoto, se necessário, deverá usar mecanismo seguro, preferencialmente VPN, com autenticação forte e regras restritas.
- Serviços pessoais deverão aceitar conexões apenas dos segmentos e dispositivos que realmente precisem utilizá-los.
- DNS, DHCP, NTP, monitoramento e backup deverão ter fluxos definidos e documentados; não liberar acesso amplo apenas para facilitar testes.
- Regras temporárias de laboratório deverão ter justificativa, responsável, data de criação e prazo de remoção/revisão.

## 6. Requisito especial — Cyber Lab

O Cyber Lab deverá ser isolado da rede doméstica e dos serviços pessoais.

Na primeira fase, a rede virtual do Cyber Lab no Proxmox deverá usar uma bridge sem conexão física/uplink para a rede local. Máquinas vulneráveis, como alvos de treinamento, não poderão receber encaminhamento de portas do roteador nem ficar expostas à Internet.

Qualquer necessidade futura de atualização de sistemas ou acesso controlado externo deverá ser avaliada separadamente, com método temporário e seguro. A simples criação de uma VLAN não substitui a validação do isolamento no hipervisor, no roteador e no switch.

## 7. Responsabilidades por camada

| Camada/equipamento | Responsabilidade prevista |
|---|---|
| MikroTik | Roteamento entre redes, firewall, NAT, DHCP/DNS conforme desenho, VPN e registros |
| Switch gerenciável | VLANs, portas access/trunk, isolamento de camada 2 quando suportado e gestão protegida |
| Access Point | SSIDs associados aos segmentos autorizados, segurança Wi-Fi e isolamento de convidados quando aplicável |
| Proxmox | Bridges, interfaces virtuais e associação correta das VMs/containers às redes |
| Servidores/VMs | Firewall local quando aplicável, serviços mínimos e autenticação adequada |
| Monitoramento | Verificar disponibilidade e registrar eventos sem expor credenciais ou dados sensíveis |

As capacidades reais serão confirmadas pelo modelo e revisão de hardware/firmware escolhidos. Não presumir que todos os equipamentos suportam os mesmos recursos.

## 8. Padrões de segurança operacional

- Alterações devem ser planejadas, registradas e, quando possível, realizadas com acesso local disponível para recuperação.
- Antes de mudanças relevantes, exportar/guardar a configuração atual de forma segura.
- Não armazenar senhas, chaves privadas, tokens, arquivos de backup ou dados pessoais no repositório GitHub.
- Exemplos de configuração publicados deverão ser sanitizados, com credenciais, endereços públicos, MACs e identificadores sensíveis removidos.
- Utilizar senhas únicas e fortes e MFA sempre que suportado.
- Manter firmware e sistemas atualizados em janela planejada, após avaliar compatibilidade e impacto.
- Documentar exceções e revisar periodicamente regras que deixaram de ser necessárias.

## 9. Etapas de implantação e validação

1. Inventariar o modem/ONT, equipamentos existentes, interfaces e limitações do provedor.
2. Aprovar o plano de segmentos, VLAN IDs e endereçamento IP.
3. Definir quais portas físicas serão access ou trunk e quais VLANs serão permitidas em cada trunk.
4. Configurar primeiro o gerenciamento protegido e validar acesso administrativo.
5. Implantar uma VLAN por vez, validando DHCP, DNS, gateway e acesso à Internet.
6. Implementar regras de firewall entre segmentos e testar permissões e bloqueios.
7. Configurar SSIDs e associação às VLANs, se o AP suportar.
8. Criar e testar a bridge isolada do Cyber Lab no Proxmox.
9. Validar monitoramento, registros e cópia de segurança das configurações.
10. Atualizar diagramas, inventário, evidências e status dos documentos.

### Matriz mínima de testes

| Teste | Resultado esperado |
|---|---|
| Dispositivo autorizado acessa interface de gerenciamento | Permitido |
| Dispositivo comum tenta acessar interface de gerenciamento | Bloqueado |
| HOME tenta iniciar conexão para MGMT | Bloqueado, salvo exceção aprovada |
| HOME acessa serviço pessoal autorizado | Permitido somente nas portas necessárias |
| CYBER tenta acessar HOME ou SERVICES | Bloqueado |
| Alvo vulnerável do CYBER recebe conexão iniciada da Internet | Não permitido |
| Segmento com acesso à Internet consulta DNS e alcança gateway | Conforme serviço definido |
| Dispositivo de convidado tenta acessar redes internas | Bloqueado, se GUEST for implantada |

Registrar origem, destino, protocolo/porta, data, resultado e evidência sanitizada de cada teste.

## 10. Relação com os demais documentos

- `01-infraestrutura/06-topologia-fisica-logica.md`: desenho físico e lógico.
- `02-rede/01-plano-enderecamento-vlans.md`: VLAN IDs, sub-redes, gateways, DHCP e reservas.
- `01-infraestrutura/02-roteador-mikrotik.md`: adequação e configuração do roteador.
- `01-infraestrutura/03-switch-gerenciavel.md`: requisitos e configuração do switch.
- `03-virtualizacao/01-proxmox-instalacao-baseline.md`: redes virtuais do Proxmox.
- `06-ciberseguranca/01-cyber-lab-isolamento.md`: implementação e validação do laboratório isolado.

## 11. Pendências e critérios para aprovação

- [ ] Confirmar equipamentos existentes e modo de operação do modem/ONT.
- [ ] Aprovar segmentos necessários e eventual rede de convidados.
- [ ] Definir VLAN IDs, sub-redes, gateways e DHCP.
- [ ] Definir matriz de fluxos permitidos entre segmentos.
- [ ] Confirmar recursos de VLAN/trunk do switch e do ponto de acesso.
- [ ] Definir portas físicas e trunks.
- [ ] Validar isolamento do Cyber Lab.
- [ ] Executar e registrar a matriz de testes.

**Critério de conclusão:** política revisada, plano de endereçamento aprovado, equipamentos compatíveis identificados e testes documentados. Até lá, manter o status como Planejamento.
