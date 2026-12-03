# NewOS 2.37.0


### Acesso remoto
- **Um equipamento, vários acessos:** no cadastro você marca Web, SSH, RDP, VNC e/ou Telnet, cada um com a sua porta (ex.: Proxmox com Web na 8006 e SSH na 22). Não precisa mais cadastrar o mesmo equipamento duas vezes. Cada acesso continua com a sua conferência própria: chave SSH fixada, certificado web fixado e senha própria no cofre.
- **SSH com servidores que têm várias chaves (ex.: Proxmox):**
    - O NewOS fixava a chave `ed25519`, mas o guacd negocia a `ecdsa`, e a sessão abortava ("Aborted. See logs.").
    - Agora a chave fixada é a do tipo que o guacd usa.
    - Os cadastros antigos são corrigidos sozinhos na atualização, só se o servidor ainda apresentar a mesma chave fixada.
