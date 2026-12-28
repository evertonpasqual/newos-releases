# NewOS 2.63.1


- **Correção: a porta 9100 parava de responder ao pôr senha em host com ZFS**. Acontecia quando o node_exporter e o
  zfs_exporter rodam com usuários diferentes (instalações antigas): a chave do certificado é uma só e ficava com o
  grupo do último serviço configurado, então o outro não conseguia mais abri-la. Agora a chave é de um grupo próprio
  (`newos-tls`), somado aos dois serviços. **Host que ficou assim na 2.63.0**: baixe o script de novo e rode
  `proteger` outra vez; ele conserta, mesmo se o host reiniciou e o serviço não subiu mais, e mantém o certificado e a
  senha.
- O script confere as duas portas no fim, e avisa se alguma parou de responder (também no `status`).
- **Prometheus › Alvos**: quando um host pede senha e a troca não dá certo, a tela mostra o motivo, em vez de só
  pedir para aguardar, com o botão **Tentar agora**. E um host já resolvido, se pedir senha de novo, volta a ser tentado
  logo, sem herdar a espera anterior.
