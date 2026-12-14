# 01 — OpenMediaVault: servidor de arquivos

**Status:** Planejamento

## Objetivo
Documentar implantação do OpenMediaVault para armazenamento e compartilhamento de arquivos pessoais.

## Escopo
- Discos e sistemas de arquivos.
- Compartilhamentos SMB.
- Usuários, grupos e permissões.
- Acesso administrativo restrito.
- Monitoramento de capacidade.
- Backup independente dos dados.

## Planejamento de armazenamento
| Disco/volume | Capacidade | Finalidade | Sistema de arquivos | Estado |
|---|---:|---|---|---|
| SSD do sistema | A definir | Sistema | Conforme suporte | Pendente |
| Dados | A definir | Arquivos pessoais | A definir | Pendente |
| Backup externo | A definir | Cópia independente | A definir | Pendente |

## Procedimento de implantação
1. Definir se OMV será VM ou instalação física/virtual conforme desenho.
2. Identificar discos por modelo e capacidade.
3. Confirmar o mapeamento de discos e evitar formatar o disco errado.
4. Instalar versão suportada e atualizar.
5. Criar sistemas de arquivos e pontos de montagem.
6. Criar usuários e grupos.
7. Criar compartilhamentos SMB.
8. Configurar permissões mínimas necessárias.
9. Testar acesso autorizado e negado.
10. Configurar monitoramento e backup.

## Matriz de permissões
| Compartilhamento | Grupo/usuário | Leitura | Escrita | Observação |
|---|---|---|---|---|
| Documentos | A definir | A definir | A definir | A definir |
| Fotos | A definir | A definir | A definir | A definir |
| Mídia | A definir | A definir | A definir | A definir |
| Backup | Conta de serviço | Restrito | Restrito | Não compartilhar publicamente |

## Testes
- [ ] Acesso SMB a partir de cliente autorizado.
- [ ] Usuário sem permissão não acessa conteúdo.
- [ ] Permissões persistem após reinício.
- [ ] Alertas de espaço e integridade configurados.
- [ ] Restauração de arquivo testada.
