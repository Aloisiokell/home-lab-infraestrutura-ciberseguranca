# 03 — Procedimento de restauração

**Status:** Planejamento

## Objetivo
Recuperar VMs, containers, arquivos e configurações a partir de cópias válidas, minimizando perda de dados e tempo de indisponibilidade.

## Antes de restaurar
1. Identificar o incidente e o ativo afetado.
2. Evitar sobrescrever dados que ainda possam ser recuperados.
3. Selecionar backup conhecido e verificar data, integridade e origem.
4. Definir destino de restauração e evitar conflito de ID/nome/IP.
5. Registrar autorização, impacto e plano de retorno.

## Restauração de VM/CT no Proxmox
1. Acessar o Proxmox pela rede administrativa.
2. Confirmar disponibilidade do armazenamento de backup.
3. Localizar o backup correto e conferir o workload.
4. Selecionar restauração para novo ID quando apropriado, preservando o original.
5. Definir armazenamento de destino.
6. Executar a restauração e acompanhar logs.
7. Manter interfaces de rede desconectadas inicialmente se houver risco de conflito ou propagação.
8. Iniciar o workload em ambiente controlado.
9. Validar sistema operacional, serviços, dados e logs.
10. Reconectar à rede autorizada após validação.
11. Registrar resultado, tempo de recuperação e pendências.

## Restauração de arquivos
1. Identificar caminho e versão desejada.
2. Copiar para pasta temporária, sem sobrescrever o original.
3. Verificar conteúdo, tamanho e permissões.
4. Validar com o solicitante/responsável.
5. Substituir ou devolver ao local correto após aprovação.
6. Registrar o procedimento.

## Teste periódico de recuperação
| Data | Item restaurado | Backup utilizado | Tempo | Resultado | Evidência |
|---|---|---|---|---|---|
| A preencher | A preencher | A preencher | A preencher | Pendente | A anexar |

## Critérios de sucesso
- Dados e serviços essenciais acessíveis.
- Permissões preservadas ou corrigidas.
- Integridade verificada.
- RPO/RTO observados ou desvios registrados.
- Evidências sanitizadas anexadas.
