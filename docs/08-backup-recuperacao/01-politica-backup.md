# 01 — Política de backup

**Status:** Planejamento

## 1. Objetivo
Definir diretrizes para proteger configurações, máquinas virtuais, containers e arquivos pessoais contra falha, exclusão acidental, corrupção, ransomware e perda física.

## 2. Escopo
- Configuração do Proxmox.
- VMs e containers.
- Dados do OpenMediaVault.
- Configuração do Jellyfin e demais serviços.
- Configurações do MikroTik e switch.
- Documentação e arquivos do projeto.

## 3. Princípios
- Aplicar estratégia 3-2-1 quando viável: três cópias, dois tipos/meios de armazenamento e uma cópia fora do equipamento principal.
- Manter cópia externa desconectada quando não estiver em uso, sempre que possível.
- Criptografar backups que contenham dados pessoais.
- Restringir acesso às cópias.
- Monitorar execução e capacidade.
- Testar restaurações periodicamente.
- Snapshots não substituem backup.

## 4. Matriz de backup
| Ativo/dado | Método | Frequência inicial | Destino | Retenção |
|---|---|---|---|---|
| VMs/CTs | Backup do Proxmox | A definir | Armazenamento de backup | A definir |
| Arquivos pessoais | Cópia versionada/sincronizada | A definir | HDD externo | A definir |
| Configuração MikroTik | Export/backup protegido | Após mudanças | Cópia protegida | A definir |
| Switch | Export/configuração, se suportado | Após mudanças | Cópia protegida | A definir |
| Documentação | Git + cópia adicional | A cada alteração | Repositório e cópia | A definir |

## 5. Responsabilidades e monitoramento
O responsável pelo laboratório deverá verificar logs, falhas, espaço disponível e integridade. Falha de backup deve gerar registro e correção.

## 6. Retenção e RPO/RTO
| Serviço/dado | RPO desejado | RTO desejado | Retenção | Aprovação |
|---|---|---|---|---|
| Arquivos pessoais | A definir | A definir | A definir | Pendente |
| VMs de serviços | A definir | A definir | A definir | Pendente |
| Laboratórios | A definir | A definir | A definir | Pendente |

RPO é a perda máxima de dados aceitável medida em tempo. RTO é o tempo desejado para recuperar o serviço. Definir valores realistas conforme uso e capacidade.

## 7. Segurança
- Não manter a única cópia conectada permanentemente ao host.
- Proteger credenciais e chaves de criptografia separadamente.
- Não enviar arquivos de backup com dados pessoais ao GitHub.
- Registrar falhas, alterações e testes.

## 8. Revisão
Revisar a política após mudanças de arquitetura e, no mínimo, conforme periodicidade definida pelo responsável.
