# Operação alternada dos laboratórios de identidade

**Status:** Planejamento  
**Escopo:** Proxmox VE, Windows Active Directory e Samba Active Directory  
**Objetivo:** executar os dois ambientes em momentos diferentes para economizar memória RAM no servidor de estudos.

> Este procedimento descreve a operação planejada. Não representa instalação ou configuração já realizada. Ajustar nomes de armazenamento, bridges, IPs e recursos após a conclusão do inventário e do plano de rede.

## 1. Decisão de arquitetura

Serão mantidos dois controladores de domínio independentes:

| Ambiente | Sistema | Domínio proposto | Hostname proposto |
|---|---|---|---|
| Windows AD | Windows Server com AD DS | `adwin.lab.test` | `SRV-AD-WIN` |
| Samba AD | Ubuntu Server LTS com Samba AD DC | `sambalab.test` | `SRV-AD-SAMBA` |

Os ambientes não terão relação de confiança e não serão executados simultaneamente na fase inicial. A alternância reduz o consumo de memória, mas exige cuidado com DNS, endereçamento e estado das VMs.

Os domínios acima são nomes reservados para laboratório e ainda são propostas. Não utilizar nomes de domínio reais de terceiros.

## 2. Regras obrigatórias

1. Manter as duas VMs desligadas por padrão, iniciando somente a VM do laboratório em uso.
2. Nunca iniciar a segunda VM antes de confirmar que a primeira foi desligada corretamente.
3. Não usar suspensão ou pausa como substituto do desligamento.
4. Não atribuir o mesmo endereço IP a dois equipamentos ativos.
5. Cada controlador deve manter sua própria configuração de domínio, DNS e identidade.
6. Fazer backup independente de cada VM antes de mudanças relevantes.
7. Snapshot não substitui backup; manter cópia de recuperação fora do armazenamento principal.
8. Não armazenar senhas, tickets Kerberos, chaves privadas ou dados pessoais nas evidências do GitHub.

## 3. Planejamento de recursos

Os valores definitivos dependem do Mini PC adquirido e da versão dos sistemas. Como ponto inicial de dimensionamento, reservar recursos modestos e ajustar conforme o consumo observado:

| Recurso | Windows AD | Samba AD |
|---|---:|---:|
| vCPU inicial | 2 | 2 |
| RAM inicial sugerida | 4–6 GB | 2–4 GB |
| Disco inicial sugerido | 60–80 GB | 30–50 GB |
| Estado esperado | Desligada quando Samba estiver ativo | Desligada quando Windows estiver ativo |

Esses números são estimativas para laboratório pequeno, não requisitos oficiais nem garantia de desempenho. O host Proxmox também precisa de memória para o próprio sistema e demais serviços. Evitar alocar toda a RAM física às VMs.

Na primeira etapa, priorizar somente o controlador de domínio em uso. Não criar máquinas clientes nesta fase. Para validar a aplicação real de GPOs a usuários e computadores, planejar uma estação cliente ou administrativa ingressada no domínio em uma etapa futura.

## 4. Rede e DNS

- Reservar uma rede lógica para os laboratórios de identidade, separada dos serviços pessoais conforme o plano de endereçamento.
- A bridge virtual e a VLAN definitivas serão documentadas no plano de rede antes da implantação.
- Não presumir que os dois controladores podem compartilhar o mesmo IP sem risco: isso só será permitido como estratégia deliberada de reutilização sequencial, depois de confirmar desligamento, limpeza de cache e ausência de reservas conflitantes.
- A opção mais simples e segura é reservar um IP fixo distinto para cada VM.
- Quando um controlador estiver ativo, os testes de resolução de nomes devem consultar o DNS correspondente àquele domínio.
- Não apontar dispositivos da rede doméstica para o DNS do laboratório.

### Verificações de rede antes de iniciar

1. Confirmar qual laboratório será utilizado.
2. Confirmar que a VM do outro laboratório está desligada.
3. Conferir o endereço IP planejado no inventário.
4. Confirmar a bridge/VLAN à qual a interface virtual está conectada.
5. Confirmar que o DHCP da rede não entregará o mesmo endereço reservado.
6. Registrar alterações realizadas no plano de rede.

## 5. Procedimento A — iniciar o Windows Active Directory

1. Acessar a interface web do Proxmox.
2. Localizar a VM identificada como `SRV-AD-WIN` (o nome no Proxmox pode ser diferente).
3. Confirmar que a VM `SRV-AD-SAMBA` está desligada.
4. Conferir CPU, memória, disco e interface de rede atribuídos à VM Windows.
5. Iniciar a VM Windows.
6. Abrir o console e aguardar a inicialização completa do Windows Server.
7. Entrar com a conta administrativa do laboratório.
8. Validar o domínio e o serviço DNS com os comandos documentados em [Windows Active Directory](01-windows-active-directory.md).
9. Registrar data, hora, finalidade do exercício e resultado das verificações.

Não realizar testes de alteração de DNS ou objetos no domínio Samba durante esta sessão.

## 6. Procedimento A — desligar o Windows Active Directory

1. Encerrar consoles e ferramentas administrativas.
2. Finalizar operações de criação ou alteração de usuários, grupos, OUs e GPOs.
3. Registrar o que foi alterado e o que ficou pendente.
4. Fazer backup conforme a política do laboratório quando houver alterações relevantes.
5. Pelo Windows, utilizar **Iniciar > Energia > Desligar**.
6. Aguardar o Proxmox indicar que a VM está desligada.
7. Não iniciar a VM Samba enquanto o Windows estiver em processo de desligamento.
8. Confirmar que não existe outra VM Windows AD ativa com o mesmo papel/IP.

## 7. Procedimento B — iniciar o Samba Active Directory

1. Acessar a interface web do Proxmox.
2. Localizar a VM identificada como `SRV-AD-SAMBA`.
3. Confirmar que a VM `SRV-AD-WIN` está desligada.
4. Conferir CPU, memória, disco e interface de rede atribuídos à VM Samba.
5. Iniciar a VM Samba.
6. Acessar o console e aguardar a inicialização do Ubuntu Server.
7. Entrar com a conta administrativa local apropriada.
8. Validar o serviço Samba AD, DNS e Kerberos com os comandos documentados em [Samba Active Directory](02-samba-active-directory.md).
9. Registrar data, hora, finalidade do exercício e resultado das verificações.

Não realizar testes de alteração de DNS ou objetos no domínio Windows durante esta sessão.

## 8. Procedimento B — desligar o Samba Active Directory

1. Encerrar ferramentas e sessões administrativas.
2. Finalizar operações de criação ou alteração de usuários, grupos e OUs.
3. Registrar alterações e pendências.
4. Fazer backup conforme a política do laboratório quando houver alterações relevantes.
5. Executar o desligamento normal do Ubuntu Server pelo console ou por comando administrativo `sudo poweroff`.
6. Aguardar o Proxmox indicar que a VM está desligada.
7. Não iniciar a VM Windows AD enquanto o Samba estiver em processo de desligamento.
8. Confirmar que não existe outra VM Samba AD ativa com o mesmo papel/IP.

## 9. Checklist de alternância

### Antes de ligar um laboratório

- [ ] Identifiquei qual domínio será estudado.
- [ ] A VM do outro laboratório está desligada.
- [ ] O IP e a rede virtual estão conferidos.
- [ ] O armazenamento tem espaço disponível.
- [ ] A memória disponível no host é suficiente.
- [ ] Existe backup recente ou foi avaliada a necessidade de backup.

### Antes de encerrar uma sessão

- [ ] Registrei as atividades realizadas.
- [ ] Registrei erros e pendências.
- [ ] Finalizei alterações administrativas.
- [ ] Executei o desligamento normal do sistema operacional.
- [ ] Confirmei no Proxmox que a VM está desligada.

## 10. Snapshots e backups

- Criar snapshot antes de atualizações ou mudanças de configuração de maior impacto, quando apropriado.
- Não manter snapshots indefinidamente; eles consomem espaço e não substituem cópia de segurança.
- Realizar backup da VM conforme a política geral do Home Lab.
- Manter cópia externa ou em armazenamento independente, quando disponível.
- Documentar data, nome do backup, VM, tamanho, destino e resultado da verificação.
- Testar restauração em procedimento controlado antes de considerar o backup confiável.
- Nunca armazenar credenciais em texto puro no repositório.

## 11. Limites desta fase

Nesta etapa, o foco é estudar administração dos controladores, usuários, grupos, OUs, DNS, Kerberos, permissões e configuração de políticas. Sem uma máquina cliente ingressada no domínio, não será possível comprovar integralmente a aplicação de GPOs em estações e usuários. Esse teste deverá ser incluído em uma fase futura, quando houver memória e recursos disponíveis.

A compatibilidade de políticas do Samba com o ecossistema Windows deve ser avaliada caso a caso; não presumir que todas as funcionalidades de GPO do Windows tenham equivalência completa.

## 12. Registro de sessão

Copiar este modelo para cada prática realizada:

| Campo | Registro |
|---|---|
| Data e horário | Pendente |
| Laboratório utilizado | Windows AD / Samba AD |
| VM | Pendente |
| Objetivo da sessão | Pendente |
| Alterações realizadas | Pendente |
| Testes executados | Pendente |
| Resultado | Pendente |
| Backup/snapshot relacionado | Pendente |
| Pendências | Pendente |

## 13. Critérios para considerar a operação validada

- [ ] Cada domínio inicia e funciona isoladamente.
- [ ] A alternância não deixa os dois controladores ativos ao mesmo tempo.
- [ ] DNS e serviços essenciais respondem no domínio em uso.
- [ ] Os endereços IP não apresentam conflito.
- [ ] O desligamento normal é confirmado no Proxmox.
- [ ] Backups independentes foram realizados e uma restauração foi testada.
- [ ] As evidências foram registradas sem expor segredos.

**Status final:** Planejamento. Atualizar para “validado” somente após executar e registrar os testes.
