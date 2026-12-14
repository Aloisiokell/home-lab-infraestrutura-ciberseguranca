# Configurações

Armazenar exemplos e configurações sanitizadas utilizadas no laboratório.

- `mikrotik/`: exemplos de configuração do roteador.
- `proxmox/`: exemplos de bridges, armazenamento e recursos do host.
- `templates/`: modelos reutilizáveis.

**Segurança:** revisar cada arquivo antes do commit. Remover senhas, hashes sensíveis, tokens, chaves privadas, IPs públicos, dados pessoais e segredos. Nunca versionar backups integrais de configuração sem sanitização.