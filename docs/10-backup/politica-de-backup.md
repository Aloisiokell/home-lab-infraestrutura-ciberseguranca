# Política de Backup e Recuperação de Dados

**Status:** proposta inicial — deverá ser revisada após a implantação dos servidores e a definição dos discos disponíveis.  
**Escopo:** dados pessoais armazenados no Home Lab, arquivos de configuração, documentação, máquinas virtuais e serviços considerados importantes.

## 1. Objetivo

Estabelecer regras para proteger os dados contra exclusão acidental, falha de hardware, corrupção, erro de configuração, malware e incidentes físicos. A política também define como acompanhar os backups e como comprovar que os dados podem ser restaurados.

Backup não é considerado válido apenas porque uma tarefa terminou sem erro. A integridade e a possibilidade de restauração precisam ser verificadas periodicamente.

## 2. Princípios

O projeto adotará como referência a estratégia **3-2-1**:

- **3 cópias:** manter os dados originais e pelo menos duas cópias de segurança.
- **2 tipos de mídia ou destinos:** evitar que todas as cópias dependam do mesmo equipamento ou tipo de armazenamento.
- **1 cópia externa:** manter uma cópia em local físico diferente ou em serviço externo confiável, conforme viabilidade e orçamento.

Sempre que possível, uma das cópias deverá ficar desconectada ou protegida contra alteração quando não estiver sendo utilizada (cópia offline ou imutável). Um disco USB permanentemente conectado não oferece a mesma proteção contra ransomware ou exclusão acidental.

## 3. Abrangência e prioridade

| Categoria | Exemplos | Prioridade |
|---|---|---|
| Arquivos pessoais | Documentos, fotos e arquivos importantes | Alta |
| Configurações | Exportações do MikroTik, configurações do Proxmox, rede e serviços | Alta |
| Máquinas virtuais importantes | Serviços de arquivos, diretório e aplicações essenciais | Alta |
| Documentação do projeto | Procedimentos, diagramas e inventário | Alta |
| Biblioteca de mídia | Filmes e séries obtidos legalmente e organizados no servidor | A definir |
| Laboratórios descartáveis | VMs de testes que podem ser recriadas | Baixa |

A prioridade da biblioteca de mídia deverá ser definida conforme o valor do conteúdo e o tempo necessário para recuperá-lo. Não é obrigatório fazer backup de conteúdo que possa ser obtido novamente de forma legítima, desde que essa decisão seja consciente e documentada.

## 4. Frequência inicial proposta

Os intervalos abaixo são uma referência inicial, não uma configuração já implantada.

| Item | Frequência proposta | Observação |
|---|---|---|
| Arquivos pessoais importantes | Diária | Priorizar arquivos novos ou alterados |
| Configurações de rede e servidores | Após cada alteração relevante e revisão mensal | Guardar cópias datadas |
| Documentação do Home Lab | A cada alteração | O GitHub pode manter o histórico da documentação; não substitui backup de dados pessoais |
| VMs e serviços prioritários | Diária ou semanal, conforme criticidade e capacidade | Definir janela para reduzir impacto |
| Cópia externa | Semanal, como ponto de partida | Desconectar e guardar em local seguro após validar |
| Teste de restauração | Trimestral | Registrar resultado e tempo gasto |

A frequência definitiva deverá considerar a quantidade de dados alterados, o espaço disponível e o tempo máximo de perda de dados aceitável.

## 5. Retenção inicial proposta

Como ponto de partida, avaliar a seguinte retenção:

- 7 cópias diárias.
- 4 cópias semanais.
- 3 cópias mensais.

Essa retenção é uma proposta e só deverá ser aplicada depois de calcular o espaço necessário. Se o armazenamento não comportar esse histórico, ajustar os períodos sem eliminar a cópia externa e sem comprometer os dados prioritários.

Manter versões diferentes ajuda a recuperar arquivos que foram alterados ou corrompidos e cujo problema só foi percebido dias depois.

## 6. Destinos das cópias

A arquitetura poderá evoluir para:

1. **Destino primário:** armazenamento dos dados nos serviços do Home Lab.
2. **Destino de backup local:** disco ou equipamento separado do armazenamento principal.
3. **Destino externo:** disco externo mantido desconectado quando não estiver em uso, ou outro destino externo confiável.

O futuro servidor dedicado a filmes, séries, arquivos e backup poderá participar dessa arquitetura. Entretanto, se os arquivos originais e o backup estiverem no mesmo servidor ou no mesmo conjunto de discos, uma falha ou incidente que atinja o equipamento poderá comprometer ambos. Por isso, ele não deverá ser considerado a única cópia de segurança.

## 7. Segurança das cópias

- Restringir o acesso às pastas e ferramentas de backup.
- Utilizar contas próprias para tarefas automatizadas, com privilégios mínimos.
- Proteger discos externos contra acesso não autorizado; avaliar criptografia e guardar a chave de recuperação separadamente.
- Desconectar a mídia externa após a cópia e a validação, quando o processo permitir.
- Não armazenar senhas, tokens ou chaves privadas nos arquivos de backup sem proteção adequada.
- Não publicar no GitHub arquivos de backup, credenciais, chaves, dados pessoais ou configurações sensíveis.
- Manter o laboratório de pentest isolado e impedir que máquinas vulneráveis acessem os destinos de backup.

## 8. Monitoramento e validação

Cada execução deverá registrar, no mínimo:

- Data e horário.
- Origem e destino.
- Dados ou serviços incluídos.
- Resultado (sucesso, falha ou parcial).
- Volume copiado, quando disponível.
- Mensagem de erro e ação corretiva.
- Responsável pela verificação.

Além de conferir o resultado da tarefa, realizar verificações de integridade e testes de restauração. Um backup sem teste de recuperação não comprova que os dados podem ser recuperados.

## 9. Indicadores e metas a definir

- **RPO (Recovery Point Objective):** quanto tempo de alterações o projeto aceita perder. Definir por categoria de dado.
- **RTO (Recovery Time Objective):** quanto tempo o projeto aceita levar para restaurar cada serviço.
- Percentual de tarefas concluídas sem erro.
- Data do último teste de restauração bem-sucedido.
- Capacidade utilizada e espaço livre nos destinos.

Os valores de RPO e RTO ainda não estão fixados. Serão definidos depois de medir a rotina de uso e a capacidade do ambiente.

## 10. Responsabilidades e revisão

O responsável pelo Home Lab deverá acompanhar os registros, corrigir falhas, testar restaurações e atualizar esta política quando houver mudança de arquitetura, novos servidores, novos serviços ou alteração relevante no volume de dados.

Revisar esta política pelo menos a cada seis meses e sempre que ocorrer uma falha importante ou uma mudança significativa.

## 11. Situação de implantação

Neste momento, esta política é uma **proposta documental**. Frequências, retenção, destinos, criptografia, RPO e RTO deverão ser confirmados na implantação. Não registrar uma rotina como ativa antes de configurá-la e validar sua execução.

---

**Documento relacionado:** [Procedimento de Backup e Restauração](procedimento-backup-restauracao.md).
