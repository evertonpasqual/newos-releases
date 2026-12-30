# NewSRV 1.2.0


- **HTTPS no painel** (Métricas › Ajustes): o painel usa o mesmo certificado das métricas, na mesma porta. Quem abre em http é levado
  para https, e quem abre pelo IP vai para o nome do certificado. Trocar o certificado vale para os dois na hora.
- Se o nginx recusar o certificado, o painel continua como estava. A atualização mantém a escolha.
- O login em https usa um cookie que nunca viaja sem criptografia.
