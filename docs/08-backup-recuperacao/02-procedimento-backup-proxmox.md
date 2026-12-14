# 02 — Procedimento de backup do Proxmox

**Status:** Planejamento

## Objetivo
Padronizar a criação, acompanhamento e verificação de backups de VMs e containers.

## Pré-requisitos
- Destino de backup configurado e com espaço.
- VMs/CTs identificados e classificados.
- Janela de execução definida.
- Retenção planejada.
- Credenciais e permissões revisadas.

## Procedimento
1. Acessar a interface administrativa do Proxmox pela rede autorizada.
2. Conferir se o destino de backup está disponível.
3. Revisar quais VMs/CTs serão incluídos.
4. Configurar agendamento, modo de backup e retenção de acordo com os requisitos da versão.
5. Executar um backup inicial manual de teste.
6. Acompanhar a tarefa até a conclusão.
7. Conferir log, tamanho, data e destino do arquivo.
8. Registrar sucesso ou falha.
9. Repetir para workloads críticos.
10. Verificar cópia externa conforme política.

## Registro de execução
| Data/hora | VM/CT | Destino | Resultado | Tamanho | Observação |
|---|---|---|---|---:|---|
| A preencher | A preencher | A preencher | Pendente | — | — |

## Checklist
- [ ] Destino acessível.
- [ ] Backup finalizado sem erro.
- [ ] Log revisado.
- [ ] Arquivo presente e tamanho plausível.
- [ ] Retenção aplicada.
- [ ] Cópia externa atualizada, quando prevista.
- [ ] Teste de restauração realizado conforme calendário.

## Atenção
Um job concluído não comprova sozinho que o backup é restaurável. A validação exige restauração de teste em local controlado.
