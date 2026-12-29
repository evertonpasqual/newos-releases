# NewOS 2.68.0


- **Visão geral** no lugar do Dashboard: mostra só o que pede uma ação, do mais urgente para o menos, cada linha com o botão
  que abre a tela certa. Olha serviços, discos, backups, vencimentos, Prometheus, logs, automações, vulnerabilidades,
  atualizações, certificado e contas. Ao lado, os vencimentos e agendamentos dos próximos 45 dias.
- **Ciente**: tira um assunto da lista por 7 dias (dá para voltar); se piorar ou acontecer de novo, ele volta sozinho.
- **Menu reorganizado** em Monitoramento, Backups, Operação, Rede e Sistema. Cada item abre com um clique, as telas dele
  aparecem ao lado e viram abas dentro da tela. Os nomes dizem o que a tela faz (NBackup agora é **Equipamentos de rede**,
  Bareos é **Máquinas e arquivos**). O número ao lado do item é a quantidade de assuntos pendentes. A busca aceita os nomes
  antigos, e os endereços não mudaram.
- **Avisos do OpenVAS** por e-mail e Telegram nunca saíam, por um erro no tipo do aviso. Agora existe o tipo
  **Vulnerabilidades (OpenVAS)** em Sistema › Notificações.
- Testes: a Visão geral e o menu entram no pipeline, com um serviço que falha de verdade.
