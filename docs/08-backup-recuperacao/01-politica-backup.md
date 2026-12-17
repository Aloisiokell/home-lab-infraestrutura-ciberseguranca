# Política de backup e recuperação — Fase 1

**Status:** Planejamento — um único Mini PC.

## 1. Objetivo
Definir como proteger e recuperar máquinas virtuais, configurações de rede e documentação do Home Lab, usando cópia externa independente.

## 2. Escopo da Fase 1
- Configuração do Proxmox.
- VMs Windows AD, Samba AD, Kali e alvos de laboratório.
- VM Zabbix/Grafana, quando criada.
- Configurações do MikroTik.
- Configuração do switch, se o modelo permitir exportação.
- Documentação, diagramas e evidências sanitizadas.

OpenMediaVault, Jellyfin e arquivos pessoais pertencem à expansão futura e não integram a primeira etapa.

## 3. Princípios
- Manter pelo menos uma cópia independente do SSD interno do Mini PC.
- Utilizar HDD externo como destino inicial, dimensionado conforme volume real das VMs.
- Conectar o HDD para executar e verificar o backup; desconectar após concluir.
- Proteger backups com criptografia quando contiverem dados sensíveis.
- Guardar credenciais e chaves separadamente do backup.
- Testar restauração; snapshots não substituem backup.
- Não enviar imagens de VM, credenciais ou exports sensíveis ao GitHub.

## 4. Matriz inicial
| Ativo | Método | Momento | Destino |
|---|---|---|---|
| VMs Proxmox | Backup nativo do Proxmox | Após mudanças relevantes e ao concluir módulos | HDD externo |
| MikroTik | Backup/export protegido após mudanças | Após cada alteração validada | HDD externo |
| Switch | Export/cópia, se suportado | Após alterações | HDD externo |
| Documentação | Git e cópia adicional | A cada sessão de documentação | GitHub + cópia externa |
| Evidências | Arquivos sanitizados | Ao concluir cada laboratório | Repositório |

Frequência, retenção e capacidade serão fechadas depois de medir o tamanho das VMs e escolher o HDD.

## 5. Procedimento operacional
1. Encerrar ou desligar corretamente as VMs.
2. Conectar o HDD externo.
3. Confirmar identificação do disco e espaço livre.
4. Executar backup das VMs selecionadas.
5. Copiar configurações do MikroTik e switch.
6. Verificar logs e conclusão sem erros.
7. Conferir existência e tamanho dos arquivos.
8. Desconectar o HDD com segurança e guardá-lo separado do Mini PC.
9. Registrar data, itens, resultado e falhas.

## 6. Teste de restauração
Restaurar uma VM de teste em rede isolada, validar inicialização e serviços, registrar tempo e resultado. Não sobrescrever a VM original durante o primeiro teste.

## 7. RPO, RTO e retenção
Definir metas realistas após medir tamanho das VMs e tempo de backup/restauração. RPO representa a perda de dados tolerada; RTO representa o tempo desejado para recuperar.

## 8. Segurança
- HDD desconectado quando não estiver em uso.
- Acesso físico controlado.
- Criptografia e recuperação de chaves planejadas.
- Nenhum segredo ou backup integral publicado no GitHub.
- Falhas de backup e testes de restauração registrados.
