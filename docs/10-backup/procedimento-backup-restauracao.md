# Procedimento de Backup e Restauração

**Status:** procedimento de referência para a implantação futura. Os passos deverão ser adaptados à ferramenta e ao sistema de armazenamento escolhidos.  
**Objetivo:** orientar a criação, a conferência e a recuperação de cópias de segurança no Home Lab.

## 1. Antes de começar

Confirme:

- Qual dado ou serviço será protegido.
- Onde está a origem dos dados.
- Qual é o destino do backup.
- Se há espaço livre suficiente.
- Se o destino está acessível e saudável.
- Se a cópia será criptografada.
- Se existe uma cópia adicional, preferencialmente externa e desconectada após o uso.

Não execute uma restauração sobre os dados originais sem confirmar o escopo. Sempre que possível, faça o primeiro teste em uma pasta alternativa ou em uma VM isolada.

## 2. Como executar um backup de arquivos

1. Identifique as pastas importantes, por exemplo documentos e fotos.
2. Confira se os arquivos de origem estão acessíveis.
3. Conecte ou monte o destino de backup autorizado.
4. Execute a ferramenta de cópia definida para o ambiente.
5. Aguarde o término e verifique o relatório da tarefa.
6. Confirme se a quantidade e o tamanho dos arquivos são coerentes com a origem.
7. Verifique a integridade por comparação, hash ou recurso equivalente da ferramenta, quando disponível.
8. Registre data, origem, destino, resultado e eventuais erros.
9. Atualize a cópia externa conforme a frequência definida.
10. Após validar a cópia externa, desconecte a mídia e guarde-a em local seguro, se aplicável.

**Atenção:** não considere uma cópia concluída se houve erro, interrupção ou falta de espaço. Corrija a causa e execute novamente.

## 3. Como proteger configurações

Após uma alteração relevante:

1. Exporte ou salve a configuração usando o recurso oficial da plataforma.
2. Identifique o equipamento ou serviço e a data no nome do arquivo.
3. Remova ou proteja segredos antes de armazenar ou compartilhar a cópia.
4. Guarde a cópia no destino de backup protegido.
5. Registre a alteração correspondente no inventário ou diário do projeto.
6. Teste o procedimento de importação em ambiente controlado quando isso for seguro.

Exemplos de itens a proteger: exportação do MikroTik, configurações do Proxmox, parâmetros de rede, documentação de serviços e arquivos de configuração de aplicações.

## 4. Como fazer backup de máquinas virtuais no Proxmox

O procedimento exato dependerá do armazenamento e da versão/configuração do Proxmox. Como roteiro geral:

1. Identifique a VM ou o container e sua finalidade.
2. Defina se o backup será feito com a máquina ligada ou desligada, considerando a consistência exigida pelo serviço.
3. Configure o destino de backup separado do armazenamento principal sempre que possível.
4. Defina agenda, retenção e modo de compressão conforme os recursos disponíveis.
5. Execute uma primeira tarefa manual para validar a configuração.
6. Verifique o log e o resultado no Proxmox.
7. Confirme se o arquivo de backup foi gravado no destino esperado.
8. Realize um teste de restauração em uma VM com identificação diferente e rede isolada.
9. Valide inicialização, serviços e dados.
10. Registre o resultado e o tempo de recuperação.

Para serviços que mantêm bancos de dados ou arquivos em uso, avaliar mecanismos de consistência próprios da aplicação. Um snapshot ou backup de VM não substitui automaticamente um backup lógico do banco de dados.

## 5. Como atualizar a cópia externa

1. Confira se o disco externo correto está identificado.
2. Verifique sua condição e o espaço disponível.
3. Conecte o disco apenas ao equipamento autorizado.
4. Execute a cópia dos conjuntos definidos na política.
5. Confira o relatório e a integridade.
6. Atualize o registro da cópia externa.
7. Ejete o disco com segurança.
8. Desconecte-o fisicamente e guarde-o em local seguro.

Se o disco apresentar erros, ruídos anormais, desconexões ou alertas de saúde, interrompa o uso e não dependa dele como única cópia.

## 6. Procedimento de restauração de arquivos

1. Registre o que foi perdido, corrompido ou alterado.
2. Identifique a data da última versão íntegra.
3. Localize o conjunto de backup correspondente.
4. Confirme que o backup está íntegro e que há espaço para restaurar.
5. Se possível, restaure primeiro para uma pasta temporária.
6. Compare os arquivos restaurados com o esperado.
7. Verifique nomes, tamanhos, permissões e abertura dos arquivos.
8. Com a validação concluída, copie os dados para o local definitivo.
9. Confirme com o usuário ou responsável que os dados necessários estão disponíveis.
10. Registre origem, versão utilizada, horário, resultado e eventuais perdas.

## 7. Procedimento de restauração de VM ou container

1. Identifique o backup e a VM/container de destino.
2. Confirme a compatibilidade e o espaço disponível.
3. Não sobrescreva a VM original sem autorização e sem avaliar o impacto.
4. Prefira restaurar com um ID ou nome temporário.
5. Mantenha a interface de rede desconectada ou em uma rede isolada durante o primeiro teste, quando apropriado.
6. Inicie o ambiente restaurado e verifique o sistema operacional.
7. Confira os serviços, os dados e os logs.
8. Valide conectividade somente depois de confirmar que não haverá conflito de IP, nome de máquina ou identidade de domínio.
9. Se a restauração estiver correta, planeje a substituição do ambiente original.
10. Registre o procedimento e o tempo total.

Para controladores de domínio (Windows AD ou Samba AD), não improvisar a restauração de snapshots ou cópias de VM em produção. Seguir a documentação específica da plataforma e testar o método de recuperação no laboratório, considerando consistência do diretório e replicação.

## 8. Teste periódico de restauração

Executar pelo menos um teste trimestral, conforme a política inicial:

- Selecionar um conjunto de arquivos e/ou uma VM não crítica.
- Restaurar para um destino alternativo.
- Verificar integridade, permissões e funcionamento.
- Medir o tempo gasto.
- Registrar falhas e oportunidades de melhoria.
- Corrigir o procedimento quando necessário.

Modelo de registro:

| Campo | Preenchimento |
|---|---|
| Data do teste | A preencher |
| Backup utilizado | A preencher |
| Tipo de restauração | Arquivos / VM / container / configuração |
| Destino do teste | A preencher |
| Integridade validada | Sim / Não |
| Serviço ou arquivos validados | A preencher |
| Tempo de recuperação | A preencher |
| Resultado | Sucesso / Falha / Parcial |
| Ação corretiva | A preencher |

## 9. Em caso de falha no backup

1. Não apague a última cópia conhecida como íntegra.
2. Leia o log e identifique a causa.
3. Verifique espaço, conexão, permissões e saúde do disco.
4. Corrija o problema.
5. Execute novamente a tarefa.
6. Valide a nova cópia.
7. Registre a ocorrência e a solução.
8. Se houver suspeita de malware ou comprometimento, não conecte indiscriminadamente o disco de backup ao sistema afetado. Isole o equipamento e avalie a recuperação a partir de uma cópia confiável.

## 10. Registro de execução

Manter um histórico simples para cada execução:

| Data/hora | Origem | Destino | Tipo | Resultado | Observações |
|---|---|---|---|---|---|
| A preencher | A preencher | A preencher | A preencher | A preencher | A preencher |

Nunca inserir senhas, chaves, tokens, dados pessoais ou conteúdo sensível nesse registro.

## 11. Critérios para considerar a recuperação concluída

A recuperação só deverá ser considerada concluída quando:

- Os dados ou serviços necessários estiverem restaurados.
- A integridade tiver sido verificada.
- As permissões e configurações essenciais estiverem corretas.
- O serviço tiver passado pelos testes funcionais definidos.
- O responsável tiver registrado o resultado e as pendências.

---

**Documento relacionado:** [Política de Backup e Recuperação de Dados](politica-de-backup.md).
