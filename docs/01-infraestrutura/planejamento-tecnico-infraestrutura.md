# Planejamento Técnico da Infraestrutura Física

**Status:** planejamento inicial — nenhum equipamento desta lista deve ser considerado adquirido ou instalado até que o inventário seja atualizado.  
**Escopo:** primeira fase do Home Lab e expansão física prevista.  
**Data de referência dos preços consultados:** 14/12/2026. Valores são estimativas de pesquisa, sujeitos a alteração, frete, disponibilidade, impostos e variação entre vendedores.

## 1. Visão geral da arquitetura

O laboratório será montado em etapas para controlar o investimento e permitir que cada componente seja aprendido e validado antes da próxima aquisição.

### Fase 1 — infraestrutura inicial

- 1 Mini PC com Intel Processor N100, 16 GB de RAM e SSD NVMe de aproximadamente 500/512 GB.
- 1 MikroTik hEX (RB750Gr3) para roteamento e firewall.
- 1 switch gerenciável TP-Link TL-SG108E, 8 portas Gigabit.
- 1 mini rack padrão 19 polegadas, 8U, com profundidade adequada aos acessórios.
- Bandeja para acomodar Mini PC e equipamentos que não tenham fixação padrão 19".
- Cabos Ethernet Cat5e ou Cat6, patch cords, organizadores e acessórios de fixação.
- Proxmox VE no Mini PC para iniciar os laboratórios.
- Sem nobreak nesta primeira fase, conforme decisão de implantação. A proteção elétrica com nobreak fica planejada para a fase 2.

### Fase 2 — expansão prevista

Adicionar um segundo Mini PC, dedicado aos serviços pessoais de armazenamento e mídia:

- servidor de arquivos para documentos, fotos e outros dados;
- biblioteca de filmes e séries, com possibilidade de utilizar Jellyfin;
- destino de backup local, conforme o desenho final de armazenamento;
- discos e capacidade dimensionados conforme o volume real dos dados;
- nobreak e proteção elétrica dimensionados para os equipamentos da infraestrutura.

O segundo servidor não deve ser considerado automaticamente uma cópia de segurança independente se os dados originais e os backups estiverem no mesmo equipamento. A política 3-2-1 continuará exigindo cópia em destino separado e uma cópia externa/offline.

## 2. Dimensionamento dos Mini PCs

### 2.1 Servidor inicial — fase 1

| Item | Requisito inicial |
|---|---|
| Processador | Intel Processor N100 |
| Memória | 16 GB |
| Armazenamento | SSD NVMe 500 GB ou 512 GB |
| Rede | Pelo menos 1 porta Ethernet Gigabit |
| Vídeo | HDMI ou DisplayPort para instalação e manutenção |
| Virtualização | Intel VT-x e VT-d, habilitados no firmware quando disponíveis |
| Sistema | Proxmox VE |
| Uso | Laboratórios iniciais de rede, Windows AD e Samba AD separados, e Cyber Lab isolado em escala reduzida |

O Intel N100 possui 4 núcleos, 4 threads e suporte a VT-x/VT-d. A Intel informa suporte máximo de memória de 16 GB para o processador. Portanto, não planejar upgrade para 32 GB nesse processador: se houver necessidade de mais memória no futuro, será necessário trocar o equipamento ou utilizar outro Mini PC/servidor.

**Limitação importante:** 16 GB e N100 são adequados para começar com poucas VMs e laboratórios leves, mas não para manter simultaneamente vários Windows Server, SIEM/SOC pesado, Security Onion, monitoramento e máquinas de teste. Os ambientes deverão ser ligados por etapas e as VMs que não estiverem em uso deverão permanecer desligadas. Security Onion e cargas pesadas ficam fora do escopo inicial.

Antes da compra, conferir o modelo exato do Mini PC, se a memória é substituível ou soldada, o número de slots M.2, a capacidade máxima de SSD suportada, a refrigeração, a garantia e a existência de VT-x/VT-d no firmware. O limite oficial do processador não garante que todos os modelos de Mini PC implementem as mesmas opções.

### 2.2 Servidor adicional — fase 2

O segundo equipamento deverá ser escolhido quando o volume de arquivos e mídia estiver mais claro. Priorizar:

- processador com desempenho suficiente para serviços de arquivos e transcodificação desejada;
- memória dimensionada para o sistema de arquivos e serviços escolhidos;
- possibilidade de expansão de RAM;
- suporte a SSD NVMe para sistema e a discos adicionais para dados;
- quantidade de portas SATA ou suporte a gabinete/baia externa, quando necessário;
- rede Gigabit no mínimo;
- refrigeração adequada para funcionamento prolongado.

A capacidade dos discos não será fixada antes de levantar o tamanho atual dos arquivos, crescimento esperado e retenção de backup. Para esse servidor, a capacidade de armazenamento e a possibilidade de expansão são mais importantes do que escolher apenas o menor Mini PC disponível.

## 3. Roteador MikroTik

### Modelo de referência: MikroTik hEX RB750Gr3

Características relevantes publicadas pelo fabricante:

- 5 portas Ethernet Gigabit;
- CPU dual-core MT7621A de 880 MHz;
- 256 MB de RAM;
- RouterOS com licença nível 4;
- consumo máximo informado de 10 W;
- sem Wi-Fi integrado, adequado à proposta de manter o Wi-Fi em um equipamento separado.

**Função no projeto:** roteador principal do laboratório, responsável por roteamento, firewall, NAT, DHCP e regras de acesso entre redes, conforme a topologia final.

O equipamento possui cinco portas Gigabit. Uma será utilizada para a conexão com o equipamento da operadora e outra para o switch gerenciável; as demais poderão ser utilizadas em configurações futuras, conforme necessidade.

**Ponto de atenção:** o hEX é um roteador compacto e econômico para estudo e uma rede doméstica/laboratorial pequena. O desempenho real depende das regras, VPN, filas, tamanho dos pacotes e velocidade contratada. Validar o throughput com as regras que serão utilizadas antes de exigir dele recursos avançados em alta velocidade.

Referência oficial: https://mikrotik.com/product/RB750Gr3

## 4. Switch gerenciável

### Modelo de referência: TP-Link TL-SG108E

Requisitos e recursos:

- 8 portas RJ45 Gigabit (10/100/1000 Mbps);
- VLAN 802.1Q;
- QoS;
- IGMP Snooping;
- espelhamento de portas;
- diagnóstico de cabos;
- prevenção de loop;
- formato compacto, sem ventoinha.

**Função no projeto:** conectar os Mini PCs e demais equipamentos cabeados, permitindo estudar segmentação de rede por VLAN. O switch deverá ser configurado em conjunto com o MikroTik, incluindo VLANs, portas de acesso e porta trunk conforme a topologia aprovada.

**Atenção:** o TL-SG108E é um switch Easy Smart. Antes da compra, verificar a revisão de hardware e os recursos disponíveis no firmware correspondente. Ele atende ao estudo inicial de VLAN e recursos básicos de camada 2, mas não deve ser confundido com um switch gerenciável Layer 3.

Referência oficial: https://www.tp-link.com/br/business-networking/soho-switch-easy-smart/tl-sg108e/

## 5. Dimensionamento do mini rack

### Modelo de referência: mini rack de parede 8U, padrão 19"

A pesquisa encontrou como referência o Intelbras MRD 857, 8U, 19", profundidade externa de 570 mm e dimensões aproximadas de 550 × 422 × 570 mm. Também há opções equivalentes de outros fabricantes. A escolha final deverá considerar custo, profundidade interna útil, ventilação, capacidade de carga e acessórios.

Itens previstos no rack:

- bandeja 19" para Mini PC e equipamentos de mesa;
- MikroTik e switch, em bandeja ou suporte adequado;
- régua de tomadas compatível com o rack, se adotada;
- organizadores de cabos;
- espaço livre para ventilação e manutenção;
- passagem superior/inferior para cabos.

O rack 8U é uma referência inicial compacta. Antes da compra, desenhar a ocupação real em U e verificar a profundidade útil da bandeja. Não instalar Mini PC, nobreak ou disco externo em posição que bloqueie entradas e saídas de ar.

A fixação na parede deverá ser feita em estrutura capaz de suportar o peso do rack e dos equipamentos, com buchas e parafusos adequados ao tipo de parede. Conferir a carga máxima indicada pelo fabricante e manter o peso dentro do limite.

Referência de produto: https://www.kabum.com.br/produto/303758/mini-rack-desmontavel-de-parede-8u-19-x-570mm-intelbras-mrd-857

## 6. Organização elétrica e cabeamento

### 6.1 Energia — fase 1

O nobreak foi adiado para a fase 2, pois os laboratórios serão ligados apenas quando necessário. Mesmo assim, a instalação inicial deverá observar:

- utilizar tomada aterrada e em boas condições;
- verificar tensão e corrente exigidas pelas fontes dos equipamentos;
- evitar adaptadores improvisados e extensões em cascata;
- organizar fontes e cabos para não obstruir ventilação;
- identificar os cabos de energia;
- avaliar proteção contra surtos e a condição do aterramento da instalação;
- solicitar avaliação de eletricista qualificado quando houver dúvida sobre circuito, aterramento, disjuntores ou capacidade elétrica.

Na fase 2, dimensionar o nobreak pela potência real medida ou informada dos equipamentos, autonomia desejada e possibilidade de desligamento seguro. Não escolher nobreak apenas pela indicação em VA.

### 6.2 Cabeamento

- Utilizar cabos Cat5e ou Cat6 de boa procedência para conexões Gigabit.
- Preferir patch cords curtos dentro do rack, mantendo organização e identificação nas duas pontas.
- Evitar dobras acentuadas, esmagamento e passagem paralela junto a cabos de energia por longas distâncias.
- Identificar cada conexão por origem e destino.
- Reservar cabos para operadora → MikroTik, MikroTik → switch, switch → Mini PC e ponto de acesso Wi-Fi.
- Não utilizar a porta WAN/LAN do roteador Wi-Fi de forma aleatória: definir o modo AP/bridge e a conexão correta durante a implantação.

## 7. Topologia física prevista

~~~text
INTERNET
   |
MODEM/ROTEADOR DA OPERADORA
   |
   | Ethernet
   v
MIKROTIK hEX RB750Gr3
   |
   | Ethernet (uplink)
   v
TP-LINK TL-SG108E (8 PORTAS)
   |             |              |
   |             |              +---- Roteador Wi-Fi em modo AP
   |             |
   |             +------------------- Equipamentos cabeados futuros
   |
   +--------------------------------- Mini PC / Proxmox (fase 1)

FASE 2:
   +--------------------------------- Segundo Mini PC
                                      Arquivos / Jellyfin / Backup
~~~

O desenho representa a conexão física planejada. As VLANs, sub-redes, endereços IP e regras de firewall serão documentados em uma etapa própria.

**Atenção à operadora:** se o modem/roteador continuar roteando e fazendo NAT, poderá ocorrer duplo NAT. Durante a implantação será necessário verificar se o equipamento da operadora pode operar em bridge ou se o MikroTik ficará atrás dele. A decisão depende do serviço contratado e dos recursos liberados pela operadora.

O Wi-Fi ficará em equipamento separado, utilizado como ponto de acesso. O MikroTik será o roteador/firewall principal do laboratório.

## 8. Estimativa de custos — fase 1

Valores de referência encontrados na pesquisa de 14/12/2026. Não são cotação fechada nem garantia de estoque.

| Item | Modelo de referência | Estimativa |
|---|---|---:|
| Mini PC | Intel N100, 16 GB, SSD 512 GB | R$ 2.219 a R$ 2.758 |
| Roteador | MikroTik hEX RB750Gr3 | R$ 437 |
| Switch | TP-Link TL-SG108E | R$ 249 |
| Mini rack | Intelbras MRD 857 8U | R$ 552 |
| Bandeja, cabos, organizadores e fixação | Conforme medidas e necessidade | R$ 150 a R$ 350 |
| **Total estimado da fase 1** | | **R$ 3.607 a R$ 4.346** |

O preço do Mini PC varia conforme marca, vendedor, condição (novo/usado), garantia e configuração. A referência de N100 16 GB/512 GB pesquisada é de produto anunciado novo; se a prioridade for equipamento usado, pesquisar modelos empresariais equivalentes e comparar desempenho, consumo, memória, armazenamento e estado de conservação antes de substituir a especificação.

Não incluídos: frete, ferramentas, eventuais serviços de instalação elétrica, ponto de rede adicional, nobreak, segundo servidor, discos de dados e discos externos para cópias.

### Referências de preço consultadas

- Mini PC Beelink S12 Pro N100, 16 GB/512 GB: https://playmart.com.br/produto/mini-pc-beelink-s12-pro-intel-n100-16gb-512gb-ssd-wifi-6
- MikroTik hEX RB750Gr3: https://tatuazul.com.br/marcas/mikrotik
- TP-Link TL-SG108E: https://www.amazon.com.br/s?k=TP-Link+TL-SG108E
- Intelbras MRD 857 8U: https://www.kabum.com.br/produto/303758/mini-rack-desmontavel-de-parede-8u-19-x-570mm-intelbras-mrd-857

## 9. Critérios antes de comprar

- [ ] Confirmar que o Mini PC possui Intel N100, 16 GB de RAM e SSD de 500/512 GB.
- [ ] Confirmar suporte a VT-x/VT-d no firmware.
- [ ] Confirmar a revisão do switch TL-SG108E e suporte aos recursos de VLAN necessários.
- [ ] Confirmar que o roteador é o RB750Gr3 original e possui fonte adequada.
- [ ] Conferir profundidade interna do rack e da bandeja.
- [ ] Conferir ventilação, capacidade de carga e fixação do rack.
- [ ] Levantar a quantidade e os comprimentos dos cabos.
- [ ] Verificar aterramento e tomadas.
- [ ] Comparar preço final com frete, garantia e reputação do vendedor.
- [ ] Atualizar o inventário para marcar cada item como planejado, comprado, instalado ou testado.

## 10. Decisões e limitações registradas

1. A fase 1 começa com um Mini PC N100 de 16 GB e SSD de aproximadamente 500/512 GB.
2. O processador N100 tem limite oficial de 16 GB de memória; não planejar expansão para 32 GB nessa plataforma.
3. O segundo Mini PC fica para a fase 2, com foco em arquivos, backup e mídia.
4. O nobreak foi adiado para a fase 2.
5. O MikroTik hEX será o roteador/firewall principal; o equipamento Wi-Fi ficará separado.
6. O switch gerenciável será utilizado para o estudo de VLANs.
7. A topologia e os endereços lógicos serão detalhados em documentos específicos.
8. O ambiente de pentest deverá continuar isolado da rede doméstica e dos dados pessoais.
9. Preços são estimativas consultadas, não autorização para compra automática.
10. Antes da compra, revisar as especificações e a compatibilidade do conjunto.

---

## Fontes técnicas

- Intel — especificações do Processor N100: https://www.intel.com/content/www/us/en/products/sku/231803/intel-processor-n100-6m-cache-up-to-3-40-ghz/specifications.html
- MikroTik — hEX RB750Gr3: https://mikrotik.com/product/RB750Gr3
- TP-Link Brasil — TL-SG108E: https://www.tp-link.com/br/business-networking/soho-switch-easy-smart/tl-sg108e/
- Intelbras — mini rack MRD 857: https://www.kabum.com.br/produto/303758/mini-rack-desmontavel-de-parede-8u-19-x-570mm-intelbras-mrd-857

**Próxima etapa após validar este planejamento:** fechar o modelo e a condição do Mini PC, confirmar a revisão do switch e montar uma lista de compra com links, frete e valores finais antes de adquirir os equipamentos.
