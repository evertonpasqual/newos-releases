# NewOS 2.52.2


- **/etc/hosts: o gerenciador de senhas não reescreve mais os IPs.** Mesmo
  sem o nome `ip` nos campos (2.52.1), um gerenciador de senhas ou o
  preenchimento automático do navegador ainda escrevia o "usuário" salvo do
  site (um IP) em todos os campos de IP assim que se clicava na tabela. Agora
  os campos são marcados para os gerenciadores conhecidos ignorarem, e só
  vale o que a pessoa digita, cola, dita ou apaga no próprio campo; qualquer
  outra mudança volta ao valor anterior na hora, e de novo ao salvar.
  Publicada antes do pipeline completo, a pedido.
