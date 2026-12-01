# NewOS 2.33.0


### Acesso remoto: a NewFront acessa os equipamentos do cliente sem VPN
- Módulo novo **Acesso remoto**. A equipe da NewFront entra nos equipamentos do cliente (Proxmox, switches, firewalls, storage, servidores) só pelo **NewOS Manager**, com o próprio usuário e MFA. A VPN por cliente e o usuário por analista deixam de ser necessários.
- **Túnel só de saída:** o NewOS abre um túnel cifrado (HTTPS 443) até o Manager. Nenhuma porta de entrada é aberta e nenhuma rota é criada. Pelo túnel passa só o pedido "abra uma sessão no equipamento N", e quem conecta no equipamento é o próprio NewOS. Clientes com redes iguais nunca se misturam.
- **Lista fechada:** só os equipamentos cadastrados em **Acesso remoto › Equipamentos** podem ser acessados. Fora dela, o NewOS recusa mesmo que o pedido venha do Manager.
    - O guacd (Apache Guacamole 1.6.0, compilado da fonte oficial com assinatura conferida) roda sem root e escuta só em 127.0.0.1.
    - O firewall só deixa o guacd sair para os IPs e portas cadastrados.
- **Pedidos assinados:** cada sessão vem assinada pelo Manager (ed25519), vale uma vez e por 60 segundos. A chave do Manager é fixada no primeiro contato: se ela mudar, o NewOS recusa tudo.
- **SSH:** a chave do equipamento é fixada no cadastro. Se ela mudar, a sessão é recusada.
- **Nesta versão:** SSH, RDP (Windows), VNC e Telnet. Copiar e colar é controlado por equipamento (padrão: só colar no equipamento). Arquivos, impressora e áudio ficam desligados. Telas web (Proxmox, iLO, iDRAC) vêm na próxima etapa.
- **Interruptor do cliente:** **Pausar** derruba as sessões abertas na hora e impede novas. Desligar o módulo ou tirar o NewOS da rede encerra o acesso.
- **Histórico no painel:** o cliente vê quem da NewFront acessou cada equipamento, quando, por quanto tempo e com qual motivo.
