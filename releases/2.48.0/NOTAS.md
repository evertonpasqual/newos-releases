# NewOS 2.48.0


- **Servidor NTP para a rede** (Sistema › Servidor › Hora certa): o NewOS pode virar a fonte de hora da rede, usando as mesmas fontes que ele já usa (NTP.br/USP). Só pegam hora as redes e hosts que você cadastrar (um por linha, com comentário opcional: `10.0.0.0/24  # servidores`). Serve para os hosts sem internet. O firewall do NewOS abre o UDP 123 só para os cadastrados (grupo **NTP**). A tela mostra quem pegou hora. Rede inteira (`0.0.0.0/0`) é recusada. Se a internet cair, o NewOS continua respondendo com a última hora boa (estrato 10).
- **Imagens nos alertas do Telegram** (Monitoramento › Prometheus › Alertas › Imagens das mensagens): você envia uma imagem para cada tipo (Crítico, Atenção, Informativo, Resolvido) pela tela. Com **Mandar as mensagens com imagem** ligado, o NewOS liga um relay local (`newos-tg-relay`, só em 127.0.0.1:9188) entre o Alertmanager e o Telegram e escreve o `api_url` no `alertmanager.yml` sozinho.
  - **Imagem de cada mensagem:** sai a imagem do tipo que aparece na mensagem, com o texto como legenda. As **marcas** são as palavras que dizem o tipo (padrão: CRÍTICO, ATENÇÃO, INFORMATIVO, RESOLVIDO). Se você mudar o padrão da mensagem, troque as marcas na mesma tela.
  - **Quando não dá para usar a imagem:** um tipo sem imagem vai só com texto. Se o Telegram recusar a foto, a mensagem também vai como texto, então o alerta nunca se perde. Um texto acima de 1024 letras vai logo depois da imagem.
  - **Testar:** o botão **Mandar as imagens ao grupo** testa cada imagem.
  - **Desligar:** desligar para o relay e tira o `api_url`.
