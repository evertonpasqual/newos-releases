# NewOS 2.38.0


Correções de segurança vindas da avaliação de 03/12/2026.

### Painel
- **Bloqueio de senha errada não se burla mais:** o painel confiava no `X-Forwarded-For`, que o navegador escreve; trocando o IP falso a cada tentativa dava para tentar senhas sem limite. Agora vale só o endereço real da conexão, e o bloqueio conta também por usuário (15 tentativas em 5 minutos).
- **Pedido de outro site recusado:** qualquer ação (POST) vinda de outra página, inclusive de outra porta do mesmo IP (um container, o Grafana), recebe 403.
- **Sessão derrubada na hora:** conta desativada ou removida sai na hora; trocar a senha derruba as outras sessões abertas dela (um cookie copiado deixa de valer). Quem trocou a própria senha continua logado.
- nginx do painel não mostra mais a versão.

### Prometheus
- Não aceita mais ser desligado ou recarregado pela rede (`--web.enable-lifecycle` saiu; recarrega por sinal). Na atualização ele reinicia sozinho com os argumentos novos. O padrão continua "só este servidor".

### Zabbix
- **Instalador do Agent 2 nos hosts:** desliga o comando remoto mesmo que o host já viesse com ele ligado (comenta `AllowKey=system.run…` e `EnableRemoteCommands=1`, guarda cópia `.newos-rc` e grava `DenyKey=system.run[*]`). `status` avisa quando está ligado. Para manter de propósito: `--manter-comandos-remotos`.
- O editor de arquivo inteiro do painel recusa `AllowKey=system.run`, `EnableRemoteCommands`, `UnsafeUserParameters=1` e `LoadModule`.
- O NewOS informa ao Manager se o agente ou o proxy dele aceita comando remoto.

### Rede
- LLMNR e mDNS desligados (avahi mascarado): o servidor não se anuncia mais na rede do cliente.
