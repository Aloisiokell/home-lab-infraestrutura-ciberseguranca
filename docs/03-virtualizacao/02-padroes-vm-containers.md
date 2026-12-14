# 02 — Padrões de máquinas virtuais e containers

**Status:** Planejamento

## Objetivo
Padronizar criação, identificação, recursos, rede e ciclo de vida de VMs e containers.

## Convenção de nomes
Formato sugerido: `<ambiente>-<serviço>-<número>`. Exemplos: `SRV1-OMV-01`, `SRV2-WINAD-01`, `LAB-KALI-01`.

## Inventário de workloads
| ID | Nome | Tipo | SO | vCPU | RAM | Disco | Rede | Estado |
|---:|---|---|---|---:|---:|---:|---|---|
| A definir | OMV | VM | A definir | A definir | A definir | A definir | SERVICES | Planejado |
| A definir | Jellyfin | VM/CT | A definir | A definir | A definir | A definir | SERVICES | Planejado |
| A definir | Windows AD | VM | Windows Server | A definir | A definir | A definir | LAB | Planejado |
| A definir | Samba AD | VM | Linux suportado | A definir | A definir | A definir | LAB | Planejado |
| A definir | Kali | VM | Kali Linux | A definir | A definir | A definir | CYBER | Planejado |
| A definir | Metasploitable | VM | Conforme imagem | A definir | A definir | A definir | CYBER | Planejado |

## Padrões
- Alocar recursos conforme requisitos oficiais e medições, evitando overcommit sem controle.
- Usar discos e controladores compatíveis com o sistema convidado.
- Definir rede explicitamente por ambiente.
- Manter snapshots como recurso temporário, não como substituto de backup.
- Registrar versão de ISO, checksum, template e atualizações.
- Aplicar nomes, tags, descrição, responsável e finalidade.
- Não armazenar credenciais em notas ou arquivos versionados.

## Registro de alteração
Documentar motivo, recursos antes/depois, janela, impacto, teste e plano de reversão.
