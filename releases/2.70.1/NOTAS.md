# NewOS 2.70.1


- **Login que voltava sozinho, sem mensagem:** quando a atualização do NewOS e a do Debian rodavam juntas, o banco de dados
  estava reiniciando e a mudança da versão era pulada sem aviso. Agora a atualização espera o banco e confere se a mudança entrou.
  Quem ficou assim volta ao normal só com esta atualização.
- Se o banco não responder ou recusar a mudança, a atualização para, mantém a versão anterior e diz o motivo, também no Manager.
- A tela de login mostra quando o erro é do servidor, em vez de recarregar em branco.
