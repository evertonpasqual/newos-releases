# NewSRV 1.1.0


- **Zabbix Agent** (Sistema › Zabbix Agent): um NewOS com o Zabbix Proxy passa a monitorar este
  servidor. Escolha a versão 7.0, 7.4 ou 8.0, informe o IP do NewOS e pronto. A porta do agente
  abre no firewall só para ele. A versão também troca pelo Manager.
- **Manager › News › NewSRV**: o Manager vê a versão, o disco e quem envia, e cria sozinho o acesso
  de cada NewOS, com uma senha para cada um. Um acesso criado pela tela daqui nunca é trocado por ele.
- **Histórico do servidor antigo**: roteiro para copiar os últimos meses sem parar o recebimento, com
  limite de velocidade, pausa e volta (`scripts/migracao`).
- A previsão do disco não conta mais como crescimento um histórico que acabou de entrar.
- Firewall: a tela diz com clareza quem pode usar o SSH e onde mudar.
- Celular e telas estreitas: o menu não cobre mais a página.
