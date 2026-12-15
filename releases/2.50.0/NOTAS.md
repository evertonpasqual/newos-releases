# NewOS 2.50.0


- **Logs: evento do Windows com várias linhas vira uma mensagem só.** Pelo
  TCP, cada quebra de linha de um evento (NXLog) chegava como mensagem nova
  e cada linha aparecia como uma fonte ("Current", "Total", "NtpServer",
  "VMICTimeProvider"…). A recepção TCP passou para o `imptcp` com
  `multiLine`: mensagem nova só começa numa linha com a prioridade do
  syslog (`<14>…`); as outras linhas juntam na anterior, separadas por
  ` | `. A atualização já reaplica a recepção. A configuração do NXLog
  sugerida na tela ganhou uma garantia extra na saída.
- **Logs: marcar várias fontes** em "Quem está mandando": caixa em cada
  fonte, "marcar todas" (as visíveis), filtro por IP, nome ou tag, e as
  ações **Remover marcadas** e **Aplicar tag** (pelo nome de cada uma ou
  pelo IP; vazio tira a tag) de uma vez, com o rsyslog aplicado uma vez só.
- **Logs: rsyslog não trava com mudanças seguidas.** Várias tags aplicadas
  em poucos segundos reiniciavam o rsyslog mais de 5 vezes em 10 s e o
  systemd travava o serviço (o NewOS parava de receber logs). Agora o
  contador é zerado antes de cada reinício.
