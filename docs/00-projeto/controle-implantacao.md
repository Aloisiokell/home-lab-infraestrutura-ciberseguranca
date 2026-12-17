# Controle de implantação — Fase 1

**Status geral:** Planejamento  
**Última revisão:** 2026-12-16  
**Regra:** uma atividade só pode ser marcada como validada após execução, teste e evidência registrada.

## Como utilizar este controle

- **Não iniciado:** ainda não começou.
- **Em andamento:** atividade iniciada, mas ainda sem todos os testes.
- **Validado:** procedimento executado e testes registrados.
- **Bloqueado:** depende de compra, informação ou correção.

Atualize o status e registre a data, o responsável, o resultado e o caminho da evidência. Não marque uma atividade como concluída apenas porque a documentação foi escrita.

## Etapa 0 — Preparação do projeto

| Atividade | Status | Critério para avançar |
|---|---|---|
| Revisar escopo e arquitetura | Em andamento | Escopo da Fase 1 revisado e aprovado |
| Revisar documentação existente | Em andamento | Links e procedimentos coerentes com o escopo |
| Confirmar privacidade do repositório | Pendente | Visibilidade conferida nas configurações do GitHub |
| Definir padrão de nomes e evidências | Pendente | Pastas e modelo de relatório definidos |

## Etapa 1 — Aquisição e inspeção dos equipamentos

| Atividade | Status | Critério para avançar |
|---|---|---|
| Comparar pelo menos três Mini PCs | Não iniciado | Modelo completo, CPU, RAM, SSD, preço e estado registrados |
| Confirmar 32 GB de RAM já instalados | Não iniciado | Evidência do anúncio e conferência no recebimento |
| Confirmar possibilidade de expansão | Não iniciado | Manual do modelo/SKU consultado |
| Escolher MikroTik | Não iniciado | Modelo, portas e recursos RouterOS documentados |
| Escolher switch gerenciável | Não iniciado | Modelo/revisão e VLAN 802.1Q confirmados |
| Dimensionar rack, patch panel e acessórios | Não iniciado | Medidas e capacidade física conferidas |
| Dimensionar armazenamento externo e nobreak | Não iniciado | Capacidade e carga calculadas com os equipamentos reais |

## Etapa 2 — Montagem física e rede

| Atividade | Status | Critério para avançar |
|---|---|---|
| Montar e identificar o rack | Não iniciado | Fotos e inventário físico |
| Conectar modem/ONT, MikroTik e switch | Não iniciado | Diagrama atualizado e conectividade testada |
| Configurar administração segura do MikroTik | Não iniciado | Acesso administrativo restrito e export sanitizado |
| Configurar switch e VLANs necessárias | Não iniciado | Portas e VLANs documentadas e testadas |
| Validar conectividade e regras de firewall | Não iniciado | Matriz de testes preenchida |

## Etapa 3 — Proxmox

| Atividade | Status | Critério para avançar |
|---|---|---|
| Inspecionar BIOS/UEFI e virtualização | Não iniciado | VT-x habilitado e evidência registrada |
| Instalar Proxmox VE | Não iniciado | Interface administrativa acessível pela rede autorizada |
| Configurar armazenamento e bridge principal | Não iniciado | Configuração documentada e conectividade validada |
| Criar bridge interna do Cyber Lab | Não iniciado | Sem interface física associada e isolamento testado |
| Criar modelo de VM e política de recursos | Não iniciado | Limites compatíveis com 32 GB de RAM |

## Etapa 4 — Laboratórios, em sessões separadas

| Cenário | Status | Critério para avançar |
|---|---|---|
| Windows Server / Active Directory | Não iniciado | Domínio, DNS, usuários, grupos e permissões testados |
| Linux / Samba Active Directory | Não iniciado | Domínio independente, DNS, usuários e grupos testados |
| Cyber Lab (Kali + alvo) | Não iniciado | Isolamento de rede validado antes dos exercícios |
| Zabbix e Grafana | Não iniciado | Coleta e painéis validados durante o host ligado |

Não executar os dois ambientes de diretório simultaneamente. Não iniciar os alvos vulneráveis conectados à rede doméstica. A validação de políticas que dependem de uma estação cliente deverá ser identificada como limitação enquanto não houver cliente no escopo.

## Etapa 5 — Backup, restauração e encerramento

| Atividade | Status | Critério para avançar |
|---|---|---|
| Configurar backup de VMs para disco externo | Não iniciado | Backup concluído e log conferido |
| Fazer cópia das configurações de rede | Não iniciado | Arquivos sanitizados e guardados fora do host |
| Desconectar e guardar o disco externo | Não iniciado | Procedimento de guarda registrado |
| Executar restauração de teste | Não iniciado | VM restaurada e serviço validado |
| Registrar procedimento de desligamento | Não iniciado | Host desligado de forma controlada |

## Registro de execução

Copie este bloco para cada atividade executada:

- **Data/hora:**
- **Etapa / atividade:**
- **Status antes e depois:**
- **Equipamento / VM / versão:**
- **Procedimento executado:**
- **Resultado esperado:**
- **Resultado obtido:**
- **Evidência (caminho no repositório):**
- **Problemas encontrados:**
- **Correção aplicada:**
- **Próxima ação:**

## Critérios para considerar a Fase 1 concluída

- Infraestrutura física identificada e documentada.
- Rede principal e regras de administração validadas.
- Proxmox instalado e com acesso restrito.
- Bridge isolada do Cyber Lab testada.
- Windows AD e Samba AD demonstrados separadamente.
- Monitoramento funcional durante uma sessão.
- Backup externo realizado e restauração testada.
- Relatórios e evidências sanitizados publicados no portfólio.

## Segurança do repositório

Nunca publicar senhas, tokens, chaves privadas, arquivos de backup de VMs, exports integrais com segredos, dados pessoais ou endereços públicos. Use exemplos fictícios e arquivos sanitizados. O repositório deve ser revisado antes de qualquer mudança de visibilidade.
