# NewOS 2.65.0


- **NBackup › Vencimentos**: o NewOS lê as licenças da FortiGate (FortiGuard, FortiCare, suporte de hardware) pela mesma API
  do backup e avisa **60, 30 e 7 dias antes, e no dia**, por e-mail e Telegram. O que vence na mesma data vira um aviso só, e
  a renovação é percebida sozinha. Para o que o equipamento não informa (Cisco, Huawei, VMware, assinatura do Proxmox), a
  data é cadastrada na mesma tela. Se a leitura das licenças falhar, o backup da configuração não é afetado.
- **Automações › Conexões: um comando só para liberar o Proxmox**. Cria o grupo `GRUPO_NEWOS`, o papel `ROLE_NEWOS` em `/`,
  o usuário `newos@pve`, o token `automacoes` e o pool `newos-teste`. Pode rodar de novo quando uma versão pedir mais uma
  permissão: o segredo do token não muda, e saem as permissões antigas dadas direto ao usuário.
- **Teste de restauração**: com mais de um storage de backup, a tela não escolhe mais sozinha e avisa quando os backups são de
  outro cluster (mesmos números, outras VMs). Um PBS com muitos backups, que demora a listar, não vira mais "parou de responder".
- Corrigido: o aviso do Telegram ou do e-mail que chegava bem no fim do envio anterior esperava até 5 minutos.
