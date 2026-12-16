# NewOS 2.52.1


- **/etc/hosts: o IP de uma linha não volta mais para o de outra.** Em
  Sistema › Servidor › Identidade e /etc/hosts, todas as linhas tinham o
  mesmo nome de campo (`ip`), e o preenchimento automático do navegador
  repunha ou espalhava um IP já digitado por várias linhas (e às vezes na
  linha vazia do fim, que virava "Informe ao menos um nome"). Os campos não
  têm mais nome reconhecível pelo navegador, e a tabela vai inteira, na
  ordem da tela, num envio só. O erro agora diz a linha
  ("Linha 2: Informe ao menos um nome para…"). Publicada antes do pipeline
  completo, a pedido.
