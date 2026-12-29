# NewOS 2.66.0


- **Sistema › Servidor › HTTPS do painel**: o painel passa a abrir em `https://` no **mesmo endereço e na mesma porta**, com
  um certificado assinado pelo NewOS Manager para os IPs do servidor. Quem abrir com `http://` vai para `https://` sozinho.
  Vem **desligado**: antes de ligar, instale o certificado da NewFront nos computadores (página `/certificado` do Manager,
  uma vez por computador, vale para todos os NewOS). Também dá para ligar em lote pelo Manager.
- A chave nasce no NewOS e nunca sai dele. O certificado vale 180 dias e **renova sozinho**, também quando um IP muda.
  Para um IP que não está no servidor (um firewall na frente, por exemplo), use **Outros endereços**.
- Se o servidor web recusar a mudança ou o painel não responder, o NewOS **volta para http sozinho**. Em emergência, no
  console: `newos-https off`.
- Os instaladores que os servidores dos clientes baixam (`/dl/`) continuam em http, para não depender do certificado.
- Precisa do NewOS Manager 1.86 ou mais novo. Com um Manager anterior, nada muda.
