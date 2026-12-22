# NewOS 2.56.1


- **Ceph S3: script do usuário sem login.** O `criar-usuario-rgw.sh` agora sai
  em `http://<NewOS>/dl/criar-usuario-rgw.sh`, como os outros instaladores, e
  pode ser baixado direto no nó do cluster. Antes, o `wget` ou o `curl`
  recebiam a página de login no lugar do script. O cartão mostra o comando
  completo com o botão Copiar: ele baixa o script e o roda dentro do
  `cephadm shell`.
- **Ceph S3: formulário igual aos outros cartões.** O botão Adicionar volta a
  ficar à direita, o formulário passa a ter uma coluna só e o passo a passo fica
  abaixo da tabela.
