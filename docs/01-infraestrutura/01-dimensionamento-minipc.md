# Dimensionamento do Mini PC único

**Status:** Planejamento — compra pendente. **Escopo:** Fase 1.

## Objetivo
Dimensionar um único Mini PC usado para Proxmox VE e os laboratórios de infraestrutura e cibersegurança. O equipamento será ligado sob demanda, somente durante as sessões de estudo.

## Requisitos de compra

| Item | Requisito |
|---|---|
| Fabricante/família | Lenovo ThinkCentre Tiny ou Mini PC LG equivalente |
| Processador | Intel Core i5 de 10ª geração |
| Memória | 32 GB já instalados no momento da compra |
| Armazenamento | SSD NVMe; 1 TB recomendado |
| Rede | Ethernet Gigabit |
| Virtualização | Intel VT-x habilitável na BIOS/UEFI; VT-d desejável |
| Estado | Usado, testado, fonte e refrigeração em bom estado |

Confirmar SKU e modelo completo antes da compra. Verificar CPU instalada, slots e limite oficial de RAM, armazenamento, dimensões, fonte e peças. Não presumir que todos os modelos aceitam 64 GB.

## Uso previsto
O Mini PC será o único host Proxmox da primeira etapa. Hospedará VMs de Windows Server AD DS, Linux Samba AD DC, Kali Linux, alvos vulneráveis de treinamento e uma VM de monitoramento Zabbix/Grafana.

## Operação com 32 GB
Os laboratórios serão utilizados por cenários alternados. Não manter Windows AD, Samba AD, Cyber Lab e monitoramento pesado simultaneamente. Reservar memória para o Proxmox e definir RAM das VMs após escolher versões e consultar requisitos.

| Cenário | Componentes ativos | Observação |
|---|---|---|
| Windows AD | Proxmox + VM Windows Server | Samba AD e Cyber Lab desligados |
| Samba AD | Proxmox + VM Linux/Samba | Windows AD e Cyber Lab desligados |
| Cyber Lab | Proxmox + Kali + alvo(s) | Bridge interna isolada |
| Monitoramento | Proxmox + Zabbix/Grafana + alvos monitorados | Ativo durante a sessão |

Se a memória ficar limitada, reduzir serviços simultâneos ou adiar o monitoramento. Não alocar toda a memória física às VMs.

## Critérios para comparar anúncios
- Modelo completo e SKU legíveis.
- CPU de 10ª geração confirmada, não apenas título do anúncio.
- 32 GB instalados e reconhecidos na BIOS/UEFI.
- SSD reconhecido e saúde verificada.
- Testes de memória, CPU, temperatura, Ethernet e portas.
- Fonte correta e ausência de senha desconhecida na BIOS.
- Política de devolução e garantia confirmadas.

## Checklist de recebimento
- [ ] Registrar modelo/SKU no inventário privado.
- [ ] Conferir CPU, RAM e SSD na BIOS/UEFI.
- [ ] Executar teste de memória e verificar saúde do SSD.
- [ ] Testar Ethernet, portas e temperaturas sob carga.
- [ ] Habilitar virtualização na BIOS/UEFI.
- [ ] Não publicar número de série publicamente.

## Expansão futura
A possibilidade de expansão para 64 GB é desejável, mas não é requisito para iniciar. Confirmar a capacidade no manual do modelo exato. Segundo servidor físico e serviços pessoais permanentes não fazem parte da Fase 1.
