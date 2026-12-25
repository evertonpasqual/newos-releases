# NewSRV 1.0.0


- **Central de métricas** com VictoriaMetrics 1.159.0, já incluído na ISO: recebe de todos os NewOS
  e entrega ao Grafana.
- **Disco só das métricas**, escolhido pela web. O sistema fica em outro disco, e o instalador nunca
  apaga um disco que já tenha métricas. Dá para aumentar ou somar discos com a central no ar.
- **Retenção de 1 a 12 meses**, ajustada pela web, com a previsão de quanto disco ela pede.
- **HTTPS com usuário e senha** para cada NewOS e para cada Grafana. Quem envia só grava, quem lê só
  consulta. Bloquear ou trocar a senha vale na hora.
- **O que ocupa espaço**: métricas com mais séries, se alguém as consulta, e regras para não gravar
  ou para tirar rótulos.
- **Avisos** por e-mail e Telegram: banco parado, disco das métricas fora do ar ou enchendo, porta 443
  sem resposta e certificado vencendo.
- **Rede, discos, firewall, processos, tráfego, diagnóstico, backup do sistema e atualizações** iguais
  aos do NewOS 2.61.0.
