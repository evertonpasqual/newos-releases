# NewOS 2.34.0


### Acesso remoto: telas web (Proxmox, iLO, iDRAC, switches, firewalls)
- Componente novo **Telas web (navegador isolado)** no módulo Acesso remoto, em Sistema › Módulos.
    - Cadastre o equipamento com o acesso **Web**.
    - A sessão abre num **Chromium isolado aqui dentro do NewOS**, em modo quiosque: sem barra de endereço, sem abas, sem downloads, sem impressão e sem ferramentas de desenvolvedor.
    - O analista vê a tela pelo Manager, com gravação, como no SSH.
- **Só o endereço cadastrado:**
    - as regras do Chromium bloqueiam qualquer outro site;
    - o firewall só deixa o navegador sair para o IP e a porta do equipamento.
- **Certificado fixado no cadastro:** o certificado autoassinado do iLO, do iDRAC ou do Proxmox é aceito só se for o mesmo do cadastro. Se trocar, o navegador recusa. Para aceitar um certificado novo de propósito, use **Ler o certificado de novo**.
- **Um navegador por sessão:** cada sessão tem o próprio navegador, com usuário próprio sem root, tela virtual só no 127.0.0.1 com senha de uso único, memória limitada e `/tmp` próprio. Ele fecha e é apagado no fim da sessão.
- **Digitar usuário / Digitar senha** (com o NewOS Manager 1.30): o Manager digita a senha guardada direto no equipamento, e ela nunca passa pelo navegador do analista. Vale para as telas web e também para SSH e RDP, por exemplo no `sudo` ou no `enable` do switch.
- **Correção:** cadastrar ou remover um equipamento pelo painel agora sempre aplica as regras. Antes, o painel não conseguia gravar fora de `/etc/newos`.
