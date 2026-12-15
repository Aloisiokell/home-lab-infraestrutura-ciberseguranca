# 01 — Dimensionamento dos Mini PCs

**Status:** Planejamento — não comprar antes da validação final  
**Última revisão:** 2026-12-14

## 1. Objetivo

Definir os requisitos técnicos dos dois Mini PCs usados que formarão a base física do Home Lab. O dimensionamento considera virtualização com Proxmox VE, serviços pessoais, laboratórios de identidade, cibersegurança, monitoramento e cópias de segurança.

## 2. Premissas aprovadas

- Comprar somente Mini PCs usados que já tenham **32 GB de RAM instalados** no momento da compra.
- Servidor 1 será destinado aos serviços pessoais.
- Servidor 2 será destinado aos laboratórios técnicos e de cibersegurança.
- O Servidor 2 deverá permitir expansão para **64 GB de RAM ou mais**, conforme especificação confirmada do modelo exato.
- Os laboratórios Windows Active Directory e Samba Active Directory serão executados em momentos diferentes na fase inicial, nunca simultaneamente.
- Não comprar somente com base no nome da família do equipamento: confirmar modelo completo, processador, placa-mãe/revisão, slots e limite de memória.
- Priorizar equipamentos corporativos de fabricantes conhecidos, com peças e fontes disponíveis.

## 3. Recomendação técnica resumida

| Característica | Servidor 1 — serviços pessoais | Servidor 2 — estudos |
|---|---|---|
| Formato | Mini/Micro/Tiny corporativo | Mini/Micro/Tiny corporativo |
| RAM na compra | 32 GB instalados | 32 GB instalados |
| Capacidade máxima | 32 GB pode ser suficiente; 64 GB é preferível | 64 GB no mínimo; maior capacidade somente se confirmada no modelo exato |
| CPU recomendada | Intel Core i5 de 8ª geração ou superior | Intel Core i5 de 10ª geração ou superior; i7 é desejável |
| Núcleos/threads desejáveis | 6 núcleos ou mais | 6 núcleos/12 threads no mínimo desejável; 8 núcleos/16 threads preferível |
| Armazenamento interno | SSD NVMe de 1 TB recomendado | SSD NVMe de 1 TB recomendado |
| Rede | 1 GbE | 1 GbE; 2,5 GbE é diferencial, não requisito |
| Virtualização | Intel VT-x; VT-d quando disponível | Intel VT-x e VT-d, quando disponíveis |
| Prioridade | Confiabilidade e armazenamento | CPU, memória expansível e refrigeração |

**Diretriz:** se o orçamento permitir, procurar os dois equipamentos na mesma geração/família corporativa. Isso simplifica fontes, manutenção, memória e documentação. Não é obrigatório que sejam idênticos.

## 4. Servidor 1 — serviços pessoais

### Finalidade

Executar os serviços que poderão permanecer disponíveis no dia a dia:

- Proxmox VE como hipervisor.
- OpenMediaVault para arquivos, fotos e documentos.
- Jellyfin para biblioteca de mídia.
- Rotinas de backup e serviços auxiliares planejados.
- Zabbix/Grafana, caso o dimensionamento final permita manter o monitoramento neste servidor.

### Requisitos recomendados

| Componente | Mínimo aceitável | Preferencial |
|---|---|---|
| CPU | Intel Core i5 8ª geração, 6 núcleos | Core i5 10ª geração ou superior |
| RAM | 32 GB já instalados | 32 GB em dois módulos compatíveis, com possibilidade de 64 GB |
| SSD | 512 GB NVMe | 1 TB NVMe |
| Armazenamento adicional | Suporte a unidade SATA 2,5", se disponível | NVMe + baia SATA 2,5" ou solução DAS/NAS externa planejada |
| Rede | 1 porta Gigabit Ethernet | 1 GbE estável; 2,5 GbE como diferencial |
| Vídeo | Gráfico integrado | Gráfico integrado Intel com suporte a aceleração de vídeo, se útil ao Jellyfin |

O Jellyfin pode utilizar transcodificação por software ou aceleração por hardware. A capacidade depende da geração do processador, do suporte de drivers e dos formatos de mídia. Não escolher CPU apenas pela frequência anunciada.

### Observação sobre armazenamento

O Mini PC não deve ser considerado o único local de armazenamento dos arquivos. Planejar os discos de dados e o backup externo como componentes separados. Antes da compra, confirmar se o equipamento inclui suporte/caddy, cabo SATA e espaço físico para unidade de 2,5". Alguns anúncios mostram o equipamento sem esses acessórios.

## 5. Servidor 2 — estudos e cibersegurança

### Finalidade

Executar os ambientes de estudo em Proxmox:

- Windows Server com Active Directory.
- Ubuntu Server com Samba Active Directory independente.
- Kali Linux e Metasploitable em rede virtual isolada.
- Wazuh ou outra solução SIEM/SOC em etapa planejada.
- pfSense virtual para estudo.
- Laboratórios e ferramentas auxiliares de monitoramento.

### Requisitos recomendados

| Componente | Mínimo para iniciar | Preferencial |
|---|---|---|
| CPU | Core i5 10ª geração, 6 núcleos/12 threads | Core i7 10ª/11ª geração ou superior, 8 núcleos/16 threads ou mais |
| RAM na compra | 32 GB instalados | 32 GB instalados, expansível a 64 GB ou mais |
| RAM futura | 64 GB | 64 GB ou mais, conforme modelo e custo |
| SSD | 512 GB NVMe | 1 TB NVMe; considerar segundo disco se suportado |
| Rede | 1 GbE | 1 GbE ou 2,5 GbE |
| Virtualização | VT-x | VT-x e VT-d, se disponíveis |
| Refrigeração | Sem falhas, temperaturas estáveis | Refrigeração comprovada em carga prolongada |

### Estratégia de uso com 32 GB

Com 32 GB, o servidor deverá operar por cenários, e não manter todos os laboratórios ligados ao mesmo tempo.

| Cenário de estudo | VMs previstas | Orientação inicial |
|---|---|---|
| Windows AD | Windows Server AD DS | Ligar somente o controlador Windows e ferramentas necessárias |
| Samba AD | Ubuntu Server/Samba AD DC | Desligar Windows AD antes de ligar o Samba |
| Pentest isolado | Kali + Metasploitable | Executar somente as VMs necessárias ao exercício |
| pfSense | pfSense virtual | Utilizar em prática própria, evitando concorrência desnecessária |
| SIEM/SOC | Wazuh ou solução escolhida | Planejar para uma sessão dedicada; monitorar RAM e armazenamento |
| Security Onion | Ambiente futuro | Adiar até confirmar capacidade de CPU, RAM e disco |

Os valores de memória das VMs serão definidos no documento específico de cada laboratório. O Proxmox também precisa de memória para o próprio host. Não somar 32 GB inteiros às VMs nem alocar toda a memória física.

**Limite importante:** com 32 GB, não planejar Windows AD, Samba AD, Kali, Metasploitable, pfSense e SIEM todos ligados simultaneamente. A expansão para 64 GB melhora a margem, mas ainda exige dimensionamento por cenário.

## 6. Famílias de equipamentos para pesquisar

Os modelos abaixo são referências de busca, não uma aprovação automática de compra. A capacidade de memória pode variar por geração, placa, revisão e documentação do fabricante.

| Família para pesquisa | Configuração de CPU a procurar | Observação |
|---|---|---|
| Dell OptiPlex 7080 Micro | Core i5-10500T / i7-10700T | Kingston lista até 64 GB e dois slots SODIMM; confirmar configuração exata |
| Dell OptiPlex 7090 Micro | Core i5 de 10ª/11ª geração ou i7 | Manual Dell informa até 64 GB; confirmar processador, memória e revisão |
| HP EliteDesk 800 G6 Desktop Mini | Core i5-10500T / i7-10700T | Ficha técnica HP indica até 64 GB em 2 SODIMM; confirmar SKU e suporte |
| Dell OptiPlex 3060/3070 Micro | Core i5 de 8ª/9ª geração | Alternativa de menor custo para Servidor 1; não presumir expansão acima de 32 GB |
| HP EliteDesk 800 G4/G5 Mini | Core i5 de 8ª/9ª geração | Pode servir ao Servidor 1; confirmar limite de RAM na documentação exata antes de considerar para Servidor 2 |

### Modelos que exigem atenção

- Não assumir que todo Dell OptiPlex Micro suporta 64 GB. Por exemplo, a documentação do OptiPlex 7070 Micro consultada indica módulos de até 16 GB por slot e 32 GB no total.
- Não assumir que todo Lenovo ThinkCentre M920q suporta 64 GB: as referências consultadas apresentam limites diferentes conforme variante e configuração.
- Não aceitar a capacidade de RAM informada apenas pelo vendedor. Solicitar modelo completo e validar em manual/ficha técnica do fabricante.

## 7. Referências de mercado consultadas

A pesquisa inicial encontrou anúncios de equipamentos usados com configurações e preços bastante variados. Exemplos observados na consulta de 14/12/2026:

- HP EliteDesk 800 G4 Mini, Core i5 de 8ª geração, 32 GB e SSD de 512 GB anunciado por aproximadamente R$ 2.700.
- Dell OptiPlex Micro 7010, Core i5 de 13ª geração, 32 GB e SSD NVMe de 512 GB anunciado por aproximadamente R$ 4.088.
- Dell OptiPlex 7070, Core i7 de 9ª geração, 32 GB e SSD de 512 GB anunciado por aproximadamente R$ 3.300.

Esses valores são exemplos pontuais de anúncios encontrados, não média de mercado, cotação garantida ou indicação de que os anúncios continuam disponíveis. Não comprar com base nesses valores sem verificar o anúncio, vendedor, garantia, estado e especificação completa.

Links de pesquisa para acompanhamento:
- [Mini PCs usados no Mercado Livre](https://lista.mercadolivre.com.br/mini-pc-usados)
- [Mini PCs usados com Windows](https://lista.mercadolivre.com.br/informatica/pc-mesa/mini-pcs/usado/windows/)
- [Mini PCs usados com Intel Core i5](https://lista.mercadolivre.com.br/informatica/pc-mesa/mini-pcs/intel-core-i5/usado/usados/)

## 8. Estimativa preliminar de orçamento

Como os anúncios variam muito e a exigência é receber 32 GB já instalados, reservar inicialmente as seguintes faixas para planejamento, não como cotação:

| Categoria | Faixa preliminar por unidade |
|---|---:|
| Mini PC corporativo 8ª/9ª geração, 32 GB | R$ 2.000–2.800 |
| Mini PC corporativo 10ª/11ª geração, 32 GB e expansão a 64 GB | R$ 2.700–3.800 |
| Mini PC corporativo 12ª/13ª geração, 32 GB | R$ 3.500–4.500 ou mais |

O preço deve ser avaliado junto com CPU, memória máxima, SSD, estado de conservação, fonte original, garantia e possibilidade de expansão. Um modelo mais antigo e caro não é automaticamente melhor que um modelo mais novo.

## 9. Checklist obrigatório antes da compra

### Identificação e memória
- [ ] Modelo completo, geração e número de produto/SKU confirmados.
- [ ] Equipamento já vem com 32 GB instalados, conforme exigência do projeto.
- [ ] Capacidade total máxima de RAM confirmada em manual ou ficha técnica do modelo exato.
- [ ] Quantidade de slots e tipo de memória (DDR4/DDR5, SODIMM) confirmados.
- [ ] Configuração dos módulos identificada (preferencialmente dual-channel).
- [ ] Para Servidor 2, expansão para pelo menos 64 GB confirmada.

### Processador e virtualização
- [ ] Modelo exato do processador identificado.
- [ ] Número de núcleos e threads conferido.
- [ ] Intel VT-x disponível e habilitável na BIOS/UEFI.
- [ ] VT-d/IOMMU verificado quando necessário.
- [ ] BIOS/UEFI acessível e sem senha desconhecida.

### Armazenamento e rede
- [ ] SSD NVMe/SATA identificado e saúde verificada.
- [ ] Capacidade e quantidade de slots M.2/SATA confirmadas.
- [ ] Caddy, cabo SATA e parafusos presentes quando necessários.
- [ ] Porta Ethernet testada.
- [ ] Portas USB testadas.
- [ ] Fonte original ou compatível, com potência correta.

### Estado físico e vendedor
- [ ] Temperaturas e ventilação verificadas sob carga.
- [ ] Sem ruídos anormais, oxidação ou danos.
- [ ] Número de série conferido com o equipamento (não publicar no repositório).
- [ ] Procedência, prazo de devolução e garantia registrados.
- [ ] Anúncio e condições de envio verificados no momento da compra.

## 10. Testes de recebimento

Ao receber cada Mini PC, antes de instalar o Proxmox:

1. Fotografar o estado externo e registrar acessórios recebidos.
2. Entrar na BIOS/UEFI e confirmar modelo, CPU, RAM e opções de virtualização.
3. Inicializar uma ferramenta de diagnóstico de memória e executar teste completo.
4. Verificar a saúde do SSD com ferramenta apropriada.
5. Testar rede Ethernet e portas USB.
6. Monitorar temperaturas em repouso e sob carga.
7. Registrar resultados e eventuais problemas.
8. Só depois aprovar o equipamento para instalação do Proxmox.

## 11. Decisão de compra

| Campo | Servidor 1 | Servidor 2 |
|---|---|---|
| Modelo escolhido | A definir | A definir |
| Processador | A definir | A definir |
| RAM instalada | 32 GB obrigatórios | 32 GB obrigatórios |
| RAM máxima validada | A definir | Mínimo 64 GB |
| SSD | A definir | A definir |
| Preço final | A definir | A definir |
| Vendedor/garantia | A definir | A definir |
| Resultado da avaliação | Pendente | Pendente |

**Decisão atual:** não selecionar anúncio nem autorizar compra nesta etapa. Primeiro validar as especificações e comparar pelo menos três candidatos para cada servidor.

## 12. Fontes técnicas para validação

- [Dell OptiPlex 7090 Micro — manual e especificações](https://www.dell.com/support/home/pt-br/product-support/product/optiplex-7090-micro/docs)
- [HP EliteDesk 800 G6 Desktop Mini — ficha técnica](https://support.hp.com/)
- [Kingston — compatibilidade de memória Dell OptiPlex 7080 Micro](https://www.kingston.com/br/memory/search/model/101434/dell-alienware-optiplex-7080-micro)
- [Kingston — compatibilidade de memória HP EliteDesk 800 G6 Desktop Mini](https://www.kingston.com/br/memory/search/model/101758/hp-hpe-elitedesk-800-g6-desktop-mini)

A ficha técnica e o manual do fabricante do SKU exato prevalecem sobre anúncios e listas genéricas de compatibilidade.

## 13. Evidências

Guardar em `evidence/infraestrutura/`:
- Fotos do equipamento e etiqueta do modelo, mantendo números de série fora de repositórios públicos.
- Capturas da BIOS com CPU, RAM e virtualização.
- Resultado de teste de memória.
- Resultado de saúde do SSD.
- Testes de temperatura e rede.
- Registro da avaliação do vendedor e garantia.

## 14. Histórico de alterações

| Data | Alteração |
|---|---|
| 2026-12-14 | Revisão do dimensionamento para dois servidores, com requisito de 32 GB já instalados e expansão mínima de 64 GB no Servidor 2. |
