# NewOS 2.39.0


- Prometheus › Alvos › **FreeSWITCH** (novo, nativo): cadastre cada
  FreeSWITCH com o IP do event socket (ESL, porta 8021), a senha e o
  cluster. O NewOS baixa o freeswitch_exporter 1.0.2 (sha256 conferido) no
  primeiro cadastro e sobe um serviço por servidor
  (`freeswitch_exporter@<id>`, só em 127.0.0.1, usuário próprio, senha num
  arquivo que só ele lê). Botão Testar mostra se o ESL respondeu e quantas
  chamadas há agora; job `freeswitch-<id>` com instance = nome e os rótulos
  do cluster. Métricas: chamadas e sessões atuais, picos, sessões por
  segundo, uptime, limite de sessões, hora sincronizada e `freeswitch_up`.
- Publicada sem o pipeline completo, a pedido (urgência de cliente):
  conferidos o cadastro, a validação, o YAML gerado, o binário real com as
  opções usadas e a unit do systemd.
