# NewOS 2.30.0


### SSH desligado por padrão, ligado pelo painel
- **Sistema › Servidor › Segurança › Acesso SSH**: liga e desliga o SSH.
- **Desligado**: o serviço SSH fica parado e a porta 22 **descarta** os pacotes. Quem tenta não recebe resposta nenhuma, como se não houvesse nada ali. O acesso do dia a dia é pelo painel (porta 81) e pelo Terminal do painel.
- **Ligar** pede a senha do painel. Só administradores mudam. A mudança fica na auditoria, com quem mudou e quando.
- **Instalação nova** (ISO 2.30) nasce com o SSH **desligado** (`SSH_DEFAULT="off"` no newos.conf).
- **Servidor atualizado** mantém o SSH como estava (ligado). Para desligar, use o botão na tela.
- O estado vale depois de reiniciar (unidade `newos-ssh-guard`, que roda depois do nftables).
- Se o módulo Firewall também bloqueia o SSH, a tela avisa onde liberar.

### Conta somente leitura
- Em **Usuários › Nova conta**, o perfil agora é **Administrador** ou **Somente leitura**. Basta usuário, nome e e-mail; bom para entregar um acesso ao cliente.
- **Somente leitura** só olha as telas:
  - O servidor recusa qualquer alteração (formulários e API), inclusive de telas novas.
  - Não abre Usuários, Terminal, cofre, Adminer nem downloads de backup e de configuração.
  - Pode trocar a própria senha e ligar o MFA em Minha conta.
  - Aparece a etiqueta "Somente leitura" no alto da tela.
- **Acessos**: na conta de cada usuário, a lista das entradas e saídas (data, hora e IP).
- Antes, conta sem administrador já aparecia como "leitura", mas ainda conseguia mudar várias coisas. Agora é leitura de verdade.
