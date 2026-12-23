# NewOS 2.59.0


- **Snapshots pelo NewOS Manager (1.78).** A equipe agenda, faz na hora ou cancela pelo
  Manager; este NewOS executa com as mesmas regras da tela Snapshots agendados e devolve
  o resultado. O endereço, o usuário e o token do Proxmox continuam só aqui.
- **Telegram das Automações (Sistema › Notificações).** Um bot conta em um grupo o que as
  Automações fazem: snapshot agendado, iniciado, concluído, com erro ou cancelado, e a
  coleta do Proxmox. Dá para achar o grupo por um botão, escolher o que avisar e mandar um
  teste. Funciona com o e-mail desligado e tem fila própria.
- **Mensagem do Telegram editável pela tela**, uma para cada aviso, com variáveis (VM,
  cluster, cliente, quem pediu e outras), prévia e volta ao padrão.
- **Suspender ou desativar pelo Manager** agora também para os snapshots agendados, e a
  desativação por completo apaga os tokens do Proxmox guardados pelo módulo Automações.
- Snapshots agendados: campos de data e de busca com o mesmo tamanho dos outros.
