# 02 — Jellyfin: servidor de mídia

**Status:** Planejamento

## Objetivo
Documentar instalação, organização e acesso ao serviço de mídia pessoal.

## Planejamento
- Localização da biblioteca de mídia.
- Permissões de leitura para o serviço Jellyfin.
- Recursos de CPU/GPU para transcodificação, se suportados.
- Armazenamento e capacidade.
- Acesso apenas por redes e usuários autorizados.

## Procedimento
1. Definir VM ou container e recursos.
2. Instalar versão suportada conforme documentação oficial.
3. Montar diretórios de mídia com permissões mínimas.
4. Criar bibliotecas e classificar conteúdo.
5. Criar usuários e revisar acesso.
6. Configurar rede e firewall.
7. Validar reprodução direta e transcodificação, quando aplicável.
8. Configurar atualizações e backup da configuração.

## Validação
- [ ] Interface acessível na rede autorizada.
- [ ] Biblioteca indexada.
- [ ] Usuários com permissões corretas.
- [ ] Reprodução validada em dispositivo de teste.
- [ ] Consumo de CPU/RAM observado.
- [ ] Acesso externo desabilitado até existir desenho seguro e necessidade explícita.
